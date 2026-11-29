---
title: System design de frontend
summary: "Cómo abordar el diseño de un sistema frontend (feed, autocompletar,
  editor): requisitos, modelo de datos, API, estado, rendimiento, accesibilidad
  y fallos."
order: 14
section: liderazgo
status: done
requires: []
---

## System design de frontend

En entrevistas de senior y en el trabajo real te piden diseñar un sistema frontend: un **feed infinito**, un **autocompletar**, un **editor colaborativo**, un **chat**, un **panel de analítica**. Lo que se evalúa es el **razonamiento estructurado** y los compromisos, no una respuesta única. Este subtema es el marco; el siguiente aplica el marco a tres casos completos.

### Un marco para cualquier problema (método RADIO ampliado)
1. **Requisitos**
   - Funcionales: qué hace el usuario (publicar, leer, buscar, reaccionar).
   - No funcionales: rendimiento (¿en qué dispositivos?), **offline**, **accesibilidad**, **i18n**, SEO, seguridad, escala (¿cuántos elementos? ¿cuántos usuarios simultáneos?).
   - Fuera de alcance: dilo explícitamente.
   **Pregunta antes de diseñar**: es lo que más distingue a un buen candidato.
2. **Arquitectura de alto nivel**
   - Componentes principales y responsabilidades (dibuja cajas).
   - Dónde se renderiza (CSR, SSR, SSG, streaming) y por qué.
   - Qué vive en el cliente, qué en el servidor, qué en la CDN.
3. **Modelo de datos**
   - Entidades y su forma en el cliente, **normalizadas por id** cuando se comparten entre vistas (el mismo autor en diez publicaciones).
   - Qué se cachea, cuánto tiempo y cómo se invalida.
   - Estado de UI frente a datos del servidor frente a URL.
4. **Interfaz con el servidor (API)**
   - Endpoints o consultas con sus parámetros y respuestas.
   - **Paginación** (por cursor en feeds), tamaño de página.
   - **Tiempo real** si hace falta (polling, SSE, WebSocket) y por qué.
   - Errores, reintentos, idempotencia de las mutaciones.
5. **Optimizaciones y profundización**
   - **Rendimiento**: virtualización, imágenes adaptables y diferidas, code splitting, precarga, **debounce** y cancelación, caché.
   - **Accesibilidad**: patrón APG del componente, gestión del foco al cargar más, anuncios con regiones live.
   - **Fallos y bordes**: red lenta o caída, datos vacíos, conflictos, contenido malicioso (**XSS**), límites de tasa.
   - **Observabilidad**: qué métricas y eventos medirías.

### Normalizar el estado
```ts
// Respuesta anidada de la API
{ posts: [{ id: 'p1', autor: { id: 'u1', nombre: 'Ana' }, comentarios: [...] }] }
// En el cliente, normalizado
{ posts: { p1: { id: 'p1', autorId: 'u1', comentarioIds: ['c1'] } },
  usuarios: { u1: { id: 'u1', nombre: 'Ana' } },
  comentarios: { c1: { … } } }
```
Si Ana cambia su foto, se actualiza **un** registro y se ve en todas partes. Clientes como Apollo o Relay normalizan solos; con REST puedes hacerlo con una caché por entidad o apoyarte en las claves de TanStack Query para lo que no se comparte.

### Cómo comunicarlo
- **Piensa en voz alta**, dibuja y declara supuestos ("supongo que el 70 % del tráfico es móvil").
- Empieza por algo **simple que funcione** de punta a punta y luego profundiza donde el entrevistador muestre interés.
- Ofrece **alternativas con sus compromisos** ("SSE es más simple que WebSocket porque solo empujamos del servidor; si el usuario también enviara mucho, cambiaría").
- Gestiona el tiempo: unos minutos de requisitos, un tercio en arquitectura y datos, el resto en profundizar.
- Cierra con lo que **mejorarías** con más tiempo y cómo **medirías** que funciona.

### Lo que suele faltar (y se nota)
- Accesibilidad e i18n.
- Estados de error y vacío.
- Rendimiento en dispositivos de gama media.
- Seguridad del contenido de usuarios.
- Cómo se observa en producción.

### Errores comunes
- Empezar a dibujar componentes sin preguntar requisitos.
- Hablar solo de la librería ("usaría Redux") sin el porqué.
- Perderse en un detalle y no cubrir el sistema completo.
- No mencionar ningún compromiso: toda decisión tiene coste.

### En resumen
**Requisitos (con no funcionales) → arquitectura → modelo de datos normalizado → API con paginación y tiempo real → optimizaciones, accesibilidad, fallos y observabilidad.** Pregunta primero, empieza simple, explica compromisos y cierra con cómo lo medirías.
