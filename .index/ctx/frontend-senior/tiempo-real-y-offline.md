# Subtema: Tiempo real, offline y sincronización [frontend-senior/tiempo-real-y-offline]
Polling, SSE y WebSocket; service workers y PWA; offline first con cola de cambios, conflictos y cuándo pensar en CRDT.

## Tiempo real, offline y sincronización

Chats, notificaciones, paneles en vivo, documentos compartidos, apps de campo sin cobertura: cada vez más productos necesitan que los datos **lleguen solos** o que la app **funcione sin conexión**. Ambas cosas convierten el frontend en un sistema distribuido, con sus problemas: orden, duplicados, conflictos y reconexiones.

### Recibir cambios del servidor
| Técnica | Cómo | Bien para | Cuidado |
|---|---|---|---|
| **Revalidar al enfocar** | volver a pedir al volver a la pestaña o reconectar | casi todo, gratis con TanStack Query | no es tiempo real |
| **Polling** | pedir cada N segundos | cambios poco frecuentes, simple | carga inútil; latencia = intervalo |
| **Long polling** | la petición queda abierta hasta que hay novedad | entornos que no permiten otra cosa | complejo en servidor |
| **SSE** (Server-Sent Events) | conexión HTTP abierta, el servidor **empuja** eventos de texto | notificaciones, feeds, progreso, respuestas de IA en streaming | solo servidor → cliente |
| **WebSocket** | canal **bidireccional** persistente | chat, juegos, colaboración, presencia | infraestructura propia (escalar conexiones, balanceadores) |
| WebTransport | sobre HTTP/3, flujos y datagramas | latencia muy baja | soporte y ecosistema aún limitados |

Regla práctica: empieza por **revalidar + polling**; pasa a **SSE** si solo necesitas empujar del servidor; usa **WebSocket** cuando el cliente también envía mucho y con baja latencia.

### SSE en lo esencial
```ts
const fuente = new EventSource('/api/notificaciones');   // reconecta solo
fuente.addEventListener('pedido-actualizado', (e) => {
  const { id } = JSON.parse(e.data);
  queryClient.invalidateQueries({ queryKey: ['pedidos', id] });
});
```
El navegador **reconecta automáticamente** y envía `Last-Event-ID` para retomar donde se quedó. Un patrón muy sano: el evento solo dice **qué cambió** y la app **invalida** su caché, en vez de mantener dos fuentes de datos.

### WebSocket bien hecho
- **Reconexión** con backoff exponencial y *jitter* (aleatoriedad) para no tumbar el servidor cuando miles de clientes reconectan a la vez.
- **Latidos** (*heartbeat*): ping periódico para detectar conexiones muertas.
- **Resincronizar** tras reconectar: pide lo que te perdiste (desde un número de secuencia) o recarga el estado.
- **Mensajes con id** para ignorar duplicados y detectar huecos.
- Autenticación al conectar y **re-autorización** de cada suscripción (no aceptar "suscríbeme al canal del pedido 42" sin comprobar permiso).
- Indicador visible del estado de conexión ("Reconectando…").

### Service workers y PWA
Un **service worker** es un script que el navegador ejecuta aparte de la página e **intercepta las peticiones** de tu origen. Permite:
- **Caché offline** de la app (HTML, JS, CSS) y de datos.
- Estrategias por tipo de recurso:
  - **Cache first**: estáticos con hash (rápido, nunca cambian).
  - **Network first**: HTML y datos (fresco si hay red, caché si no).
  - **Stale-while-revalidate**: muestra lo cacheado y actualiza en segundo plano.
- **Notificaciones push** y sincronización en segundo plano (con soporte desigual entre navegadores, sobre todo en iOS).
Con un **manifest** y un service worker, la web es instalable como **PWA**. Herramientas como Workbox simplifican las estrategias.
Riesgos: un service worker mal versionado sirve **una versión vieja** de la app durante días. Planifica la **actualización** (detectar la versión nueva, avisar "Hay una nueva versión, recargar") y ten un mecanismo para desactivarlo.

### Offline first
"Offline first" significa que la app lee y escribe **en local** y sincroniza cuando puede:
1. Los datos viven en **IndexedDB** (con una capa como Dexie o una base de datos local con sincronización).
2. Las escrituras se aplican en local al instante y se guardan en una **cola de cambios** (*outbox*).
3. Al recuperar la red, la cola se envía **en orden**, con ids de idempotencia para que un reintento no duplique.
4. Se reciben los cambios de otros y se **fusionan**.
5. La interfaz muestra qué está **pendiente de sincronizar**.

### Conflictos
Dos personas (o la misma en dos dispositivos) editan lo mismo sin conexión. Opciones, de más simple a más sofisticada:
- **Último en escribir gana** (*last write wins*): simple, pierde datos en silencio. Aceptable para preferencias.
- **Detección + decisión del usuario**: el servidor rechaza si la versión cambió (con `ETag`/versión, respuesta 409) y la app muestra ambas versiones.
- **Fusión por campo**: si cambiaron campos distintos, combinar.
- **CRDT** (*Conflict-free Replicated Data Types*): estructuras de datos (texto, listas, mapas) que se fusionan **siempre** sin conflictos y llegan al mismo resultado en todas las réplicas, sin servidor central que decida. Librerías como Yjs o Automerge. Base de editores colaborativos.
- **Transformación operacional** (OT): la alternativa clásica de los editores colaborativos, con servidor central.
Elige según el **coste de perder un cambio**: no es lo mismo una preferencia que el informe de una inspección.

### Presencia y colaboración
Cursores de otros, "Ana está escribiendo…", quién está viendo el documento: datos **efímeros** que no se guardan, se envían con baja latencia y se descartan si llegan tarde. Sepáralos de los datos persistentes.

### Experiencia de usuario
- Distingue **sin conexión**, **reconectando** y **sincronizando**; no muestres errores genéricos.
- No pierdas nunca una escritura del usuario; si algo no se pudo sincronizar, dilo y ofrece qué hacer.
- `navigator.onLine` solo indica si hay **interfaz de red**, no si llega a tu servidor: confirma con peticiones reales.
- Cuida la **accesibilidad**: los cambios que llegan solos (mensajes nuevos) se anuncian con regiones live sin robar el foco.

### Errores comunes
- WebSocket para todo, cuando bastaba revalidar o SSE.
- Reconexión sin backoff ni jitter.
- No resincronizar tras reconectar y perder eventos.
- Service worker sin estrategia de actualización.
- "Último gana" en datos que importan, perdiendo trabajo sin avisar.

### En resumen
**Revalidar y polling primero; SSE para empujar; WebSocket para bidireccional con reconexión, latidos y resincronización.** Para offline: datos en IndexedDB, cola de cambios idempotente, estrategia de conflictos según el coste de perder un cambio (CRDT para colaboración), y un service worker con plan de actualización.

## Glosario usado
- Latencia: Tiempo que tarda una petición en recibir respuesta.
- HTTP: Protocolo de petición-respuesta de la web: el cliente envía un método (GET, POST…) a una URL y el servidor responde con un código de estado y un cuerpo.
- Conflicto: Situación en la que dos ramas cambian las mismas líneas y Git necesita que una persona decida el resultado.
- Foco: Indicador del elemento que recibe la entrada del teclado; debe verse siempre.
- Idempotente: Operación que, repetida, deja el mismo resultado que hecha una vez (GET, PUT, DELETE); POST normalmente no lo es.
- Backoff: Esperar cada vez más entre reintentos (1 s, 2 s, 4 s…) para no saturar un servicio que está fallando.
- IndexedDB: Base de datos asíncrona del navegador, con índices y transacciones, para mucho volumen o uso sin conexión.
- Región live: Zona cuyo cambio de contenido anuncia el lector de pantalla sin mover el foco.
- Genérico: Tipo o función con parámetros de tipo (T) que permite reutilizarla sin perder información de tipos.
- Revalidación: Volver a pedir datos cacheados para comprobar si cambiaron, mostrando mientras tanto los anteriores.
- SSE: Canal HTTP en el que el servidor envía eventos al cliente de forma continua (una sola dirección).
- WebSocket: Conexión persistente y bidireccional entre navegador y servidor para tiempo real.
- stale-while-revalidate: Estrategia de caché: servir la versión guardada mientras se pide una nueva en segundo plano.
- TanStack Query: Librería de caché de datos del servidor con claves de consulta, revalidación, reintentos, mutaciones e invalidación.
- Polling: Volver a pedir datos cada cierto tiempo para detectar cambios; simple, pero gasta peticiones.
- Long polling: Petición que el servidor mantiene abierta hasta tener novedades; luego el cliente abre otra.
- Service worker: Script que el navegador ejecuta aparte de la página, intercepta peticiones y permite caché offline y notificaciones push.
- PWA: Web instalable con manifest y service worker, que puede funcionar sin conexión.
- Offline first: Diseño en el que la app lee y escribe en local y sincroniza con el servidor cuando hay conexión.
- Cola de cambios: Lista local de escrituras pendientes que se envían en orden, con ids de idempotencia, al recuperar la conexión.
- Last write wins: Resolver conflictos quedándose con la última escritura; simple pero pierde cambios en silencio.
- CRDT: Estructuras de datos replicadas que se fusionan siempre sin conflictos y convergen en todas las réplicas (Yjs, Automerge).
- Transformación operacional: Técnica de edición colaborativa en la que un servidor central ordena y transforma operaciones concurrentes.
- Presencia: Datos efímeros de colaboración (cursores, quién está, quién escribe) que no se guardan.
- Jitter: Componente aleatorio en la espera entre reintentos para que muchos clientes no reconecten a la vez.
- Heartbeat: Mensaje periódico para detectar conexiones muertas en un canal persistente.
- Estrategia de caché: Regla del service worker por tipo de recurso: caché primero, red primero o stale-while-revalidate.

## Preguntas sugeridas al alumno
- (comparar) Compara SSE y WebSocket para notificaciones de pedidos.
- (que-pasa-si) ¿Qué pasa si diez mil clientes reconectan su WebSocket a la vez tras una caída sin backoff ni jitter?
- (por-que) ¿Por qué es buena idea que el evento SSE diga qué cambió y la app invalide su caché, en lugar de enviar el objeto completo?
- (error-comun) ¿Qué riesgo tiene un service worker sin estrategia de actualización?
- (aplicar) Una app de inspecciones guarda informes sin conexión. ¿Usarías 'último en escribir gana'?
- (por-que) ¿Por qué navigator.onLine no basta para saber si la app puede sincronizar?

## Simulaciones del subtema
- clasificar: ¿Qué técnica de tiempo real?

## Herramientas del curso en este subtema
- decision: ¿Qué técnica de tiempo real necesito? — Asistente para elegir la opción más simple entre revalidar, polling, SSE, WebSocket y CRDT.
