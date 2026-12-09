---
type: architecture
title: Análisis de Concurrencia y Plan de Mejoras (Edge API + Redis)
description: Evaluación de cuellos de botella frente a picos de demanda en San Pedro 2026 y hoja de ruta en 3 fases.
tags: [architecture, concurrency, redis, pwa]
timestamp: 2026-12-09T16:36:00Z
topic: architecture
---

# Análisis de Concurrencia y Plan de Mejoras — Pa-Kua San Pedro 2026

## 1. Diagnóstico de la arquitectura actual

### Lo que escala bien (100% estático + PWA)
- Las páginas (`index.html`, `portugues.html`, `ingles.html`, `aleman.html`, `evento-san-pedro-2026.html`), `js/app.js`, los diccionarios (`data/phrases_*.json|js`), las imágenes y el audio nativo (`window.speechSynthesis`) se sirven desde hosting estático (GitHub Pages) y quedan cacheados en cada teléfono vía `sw.js` (`CACHE_NAME = 'pakua-frases-v2'`, estrategia *cache-first + stale-while-revalidate*).
- Ante miles de participantes simultáneos leyendo guías o cronogramas, **el frontend offline-first soporta la demanda sin degradación**.

### Cuellos de botella críticos ante un pico concurrente

1. **JSONBin.io como almacenamiento compartido con patrón Read-Modify-Write (`GET` + `PUT` completo)**
   - **`stats.js`**: `initSession()` consulta `fetchRemoteStats()` (`GET` al bin `6a7c90c5da38895dfedb3b89`), ejecuta `mergeStats()` en el cliente y a los `1500 ms` sobrescribe todo el JSON mediante `pushRemoteStats()` (`PUT`). `beforeunload` vuelve a disparar `PUT`.
   - **`index.html` (Sugerencias)**: `checkAndUpdateBadge()` hace `GET` al cargar la página y `btnAdd` hace `GET` → `unshift` → `PUT` completo (`saveSugerencias()`).
   - **Impacto bajo concurrencia**:
     - **Lost Updates (condiciones de carrera)**: múltiples usuarios leyendo la misma versión y haciendo `PUT` en paralelo se pisan entre sí, perdiendo visitas y sugerencias.
     - **Rate limits (`429`)**: ráfagas de cientos de `GET`/`PUT` por minuto agotan la cuota de JSONBin.io.
     - **Seguridad**: `masterKeyEnc` / `MASTER_KEY_ENC` está en el código cliente (Base64), exponiendo la `X-Master-Key` de escritura.

2. **APIs de terceros sin caché compartida ni local**
   - **`fetchGeoLocation()` (`stats.js`)**: llama a `api.country.is` (fallback `ipapi.co/json/`) con `cache: 'no-store'` en **cada carga de página**. En un predio donde cientos de celulares comparten IP/Wi-Fi o red móvil, se disparan bloqueos por límite de peticiones.
   - **`translateText()` (`index.html`)**: hasta 4 llamadas por sugerencia directa desde el cliente a `translate.googleapis.com`, vulnerables a throttling por IP compartida.
   - **`FLAG_SVG_MAP` (`js/app.js`)**: apunta a `flagcdn.com` fuera de `ASSETS_TO_CACHE` en `sw.js`.

---

## 2. Plan de mejoras en 3 fases

> **Principio clave:** El navegador nunca debe conectarse directo a Redis (expondría credenciales). Se mantiene el frontend estático y se interpone una **capa Edge/Serverless ligera** (Cloudflare Workers o Vercel Functions) conectada a **Redis** (ej. Upstash Redis).

### Fase 1 — Quick Wins en Frontend (0 infraestructura nueva)
1. **Cachear geolocalización en `localStorage` / `sessionStorage`** (TTL 24 h) dentro de `stats.js` para reducir >90% de llamadas a `api.country.is` / `ipapi.co`.
2. **Alojar las 4 banderas localmente** en `assets/` e incluirlas en `ASSETS_TO_CACHE` de `sw.js`.
3. **Batching y `navigator.sendBeacon`** para enviar métricas de cierre de sesión sin múltiples `PUT`.

### Fase 2 — Edge API + Redis (Elimina race conditions y cuellos de JSONBin)
1. **Estadísticas con contadores atómicos en Redis (`POST /api/track`)**:
   - `INCR pakua:stats:visits`
   - `PFADD pakua:stats:unique <anon_id>` (HyperLogLog para visitantes únicos en memoria constante)
   - `HINCRBY` para `pakua:stats:langs`, `pakua:stats:devices`, `pakua:stats:countries`, `pakua:stats:hourly`
   - `ZINCRBY pakua:stats:top_phrases 1 "<phrase>"` (ranking nativo)
   - Cero *Lost Updates*: soporta miles de incrementos por segundo.
2. **Sugerencias atómicas (`POST /api/suggestions` y `GET /api/suggestions/count`)**:
   - Moderación de palabras y traducción ejecutadas del lado servidor (con caché de traducciones en Redis).
   - `LPUSH pakua:suggestions <json>` para insertar sin sobrescribir y `LLEN` (`O(1)`) para el contador del badge.
3. **Caché de lectura en CDN Edge (`GET /api/stats`)**:
   - Respuesta con `Cache-Control: public, max-age=10, stale-while-revalidate=30` para absorber cientos de consultas simultáneas al dashboard con 1 lectura a Redis cada 10 s.
4. **Seguridad y Rate Limiting**:
   - Eliminar `masterKeyEnc` / `MASTER_KEY_ENC` del frontend.
   - Rate limiting por IP en el Edge con Redis (`INCR` + `EXPIRE 60`).

### Fase 3 — Resiliencia offline en el predio
- Cola de sincronización local (`localStorage` / `IndexedDB`) en `stats.js` y sugerencias para reintentar envíos fallidos automáticamente al detectar el evento `online`.
