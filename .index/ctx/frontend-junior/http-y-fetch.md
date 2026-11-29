# Subtema: HTTP y fetch [frontend-junior/http-y-fetch]
Métodos, códigos de estado, cabeceras y JSON; consumir una API con fetch, manejar errores, estados de carga, cancelar peticiones y CORS a nivel básico.

## HTTP y fetch

Casi todo frontend habla con una **API**. Para depurarla y diseñar bien la interfaz hay que entender **HTTP**: qué se pide, qué responde el servidor y qué significan sus códigos.

### HTTP en cinco ideas
1. **Método**: qué quieres hacer.
   - `GET`: leer. Sin efectos secundarios; se puede cachear y repetir.
   - `POST`: crear o ejecutar una acción.
   - `PUT`: reemplazar un recurso completo. `PATCH`: modificar parte.
   - `DELETE`: borrar.
   - `GET`, `PUT` y `DELETE` son **idempotentes**: repetirlos deja el mismo resultado. `POST` no: reintentarlo puede crear dos pedidos.
2. **URL**: el recurso (`/api/pedidos/42`) y los parámetros (`?page=2&orden=fecha`).
3. **Cabeceras**: metadatos. `Content-Type` (qué formato va en el cuerpo), `Accept`, `Authorization`, `Cache-Control`, `Cookie`.
4. **Cuerpo**: normalmente **JSON** en APIs; `FormData` para formularios y archivos.
5. **Sin estado**: cada petición lleva todo lo necesario (cookie de sesión o token); el servidor no "recuerda" la anterior.

### Códigos de estado
| Rango | Significa | Ejemplos |
|---|---|---|
| **2xx** | Éxito | 200 OK, 201 Created, 204 No Content |
| **3xx** | Redirección / caché | 301 Moved Permanently, 304 Not Modified |
| **4xx** | Error **del cliente** | 400 datos inválidos, 401 sin autenticar, 403 sin permiso, 404 no existe, 409 conflicto, 422 validación, 429 demasiadas peticiones |
| **5xx** | Error **del servidor** | 500 error interno, 502/503 servidor caído o saturado, 504 timeout |

Útil para la interfaz: un **4xx** casi siempre significa "corrige algo" (muestra el error); un **5xx** o un fallo de red, "inténtalo más tarde" (ofrece reintentar). **401** → llevar al login; **403** → "no tienes permiso".

### fetch
```js
async function crearPedido(pedido, { signal } = {}) {
  const r = await fetch('/api/pedidos', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(pedido),
    signal,
  });
  if (!r.ok) {
    const detalle = await r.json().catch(() => ({}));
    throw new ErrorHttp(r.status, detalle.message ?? 'Error inesperado');
  }
  return r.status === 204 ? null : r.json();
}
```
**`fetch` no lanza error con un 404 ni un 500**: solo si falla la red o se cancela. Comprueba siempre **`r.ok`** (true en 200–299) o `r.status`.
- `r.json()`, `r.text()`, `r.blob()` leen el cuerpo (una sola vez, y devuelven promesas).
- `credentials: 'include'` envía cookies a otro origen (y el servidor tiene que permitirlo).
- Parámetros de búsqueda sin errores de escape: `new URL('/api/buscar', location.origin)` y `url.searchParams.set('q', texto)`.

### Los cuatro estados de la interfaz
Toda petición tiene al menos **cargando, éxito, vacío y error**:
- **Cargando**: skeleton o spinner, y botón deshabilitado ("Guardando…") para no duplicar.
- **Éxito**: los datos.
- **Vacío**: "Todavía no tienes pedidos" con una acción, no una tabla en blanco.
- **Error**: qué pasó, en lenguaje humano, y **cómo seguir** (Reintentar).
Un spinner eterno o una pantalla en blanco ante un error son **bugs**.

### Cancelar, limitar y reintentar
```js
let controlador;
input.addEventListener('input', debounce(async (e) => {
  controlador?.abort();                 // cancela la búsqueda anterior
  controlador = new AbortController();
  try {
    const r = await fetch(`/api/buscar?q=${encodeURIComponent(e.target.value)}`, { signal: controlador.signal });
    pintar(await r.json());
  } catch (err) {
    if (err.name !== 'AbortError') mostrarError(err);
  }
}, 300));
```
- **`AbortController`** cancela lo que ya no interesa (el usuario siguió escribiendo o salió de la página). `AbortSignal.timeout(8000)` pone un límite de tiempo.
- **Debounce**: espera a que el usuario deje de escribir ~300 ms antes de lanzar la petición.
- **Reintentos**: solo en errores transitorios (red, 503, 429) y con espera creciente (*backoff*); nunca reintentes un `POST` sin que el servidor soporte idempotencia.

### Autenticación, a nivel básico
- **Cookie de sesión** `HttpOnly`: el navegador la envía sola; JavaScript no puede leerla (bien contra XSS).
- **Token** en la cabecera `Authorization: Bearer …`: lo envías tú en cada petición.
Lo más seguro para la mayoría de webs es la cookie `HttpOnly` + `Secure` + `SameSite`. Nunca guardes contraseñas en el cliente.

### CORS y mismo origen
Un **origen** es esquema + host + puerto (`https://app.com:443`). Por la **política del mismo origen**, el navegador no deja que una página lea respuestas de otro origen salvo que el **servidor** lo permita con cabeceras **CORS** (`Access-Control-Allow-Origin`). Para peticiones "no simples" (JSON, cabeceras propias) el navegador hace antes una petición **preflight** `OPTIONS`.
- El error de CORS **se arregla en el servidor** (o con un proxy del mismo origen en desarrollo), no "desactivando" nada en el cliente.
- CORS protege al **usuario**, no a tu API: `curl` lo ignora.

### Depurar con Network
En DevTools → Network ves cada petición: método, URL, estado, cabeceras, cuerpo enviado, respuesta y tiempos. Antes de decir "el backend falla", mira ahí: ¿la URL es correcta? ¿se envió el `Content-Type`? ¿qué dice el cuerpo del 400?

### Errores comunes
- No comprobar `r.ok`.
- Olvidar `JSON.stringify` o la cabecera `Content-Type`.
- Construir URLs concatenando texto del usuario sin `encodeURIComponent`.
- Ignorar los estados vacío y error.
- Intentar arreglar CORS desde el frontend.

### En resumen
**Método + URL + cabeceras + cuerpo → código de estado + respuesta.** Con `fetch`, comprueba `r.ok`, diseña los cuatro estados, cancela con `AbortController` y recuerda que CORS se configura en el servidor.

## Subtemas relacionados (solo resumen; el cuerpo con leer_subtema)
- asincronia-y-event-loop: Asincronía: event loop, promesas y async/await — Cómo JavaScript hace varias cosas con un solo hilo: pila, cola de tareas y microtareas; promesas, async/await, paralelismo y manejo de errores. [secciones: Asincronía: event loop, promesas y async/await · El modelo · Callbacks: de dónde venimos · Promesas · Combinadores · async/await · Secuencial frente a paralelo · Condiciones de carrera · Errores no manejados · Errores comunes · En resumen]

## Glosario usado
- API: Application Programming Interface. Contrato por el cual un programa expone funciones a otro.
- JSON: Formato de texto para datos estructurados (objetos, listas, números, cadenas) que entienden casi todos los lenguajes.
- HTTP: Protocolo de petición-respuesta de la web: el cliente envía un método (GET, POST…) a una URL y el servidor responde con un código de estado y un cuerpo.
- Promesa: Objeto que representa un valor futuro: pendiente, cumplida con un valor o rechazada con un error.
- XSS: Ataque que inyecta código en una página (p. ej. vía innerHTML con datos del usuario) para ejecutarlo en el navegador de otros.
- fetch: API del navegador para hacer peticiones HTTP que devuelve una promesa con la respuesta.
- Código de estado: Número de tres cifras de una respuesta HTTP: 2xx éxito, 3xx redirección, 4xx error del cliente, 5xx error del servidor.
- CORS: Mecanismo por el que un servidor permite, con cabeceras, que páginas de otro origen lean sus respuestas.
- Mismo origen: Combinación de esquema, dominio y puerto de una URL; la base de las reglas de seguridad del navegador.
- Debounce: Esperar a que pare una ráfaga de eventos (p. ej. teclear) antes de ejecutar la acción.
- Conflicto: Situación en la que dos ramas cambian las mismas líneas y Git necesita que una persona decida el resultado.
- Idempotente: Operación que, repetida, deja el mismo resultado que hecha una vez (GET, PUT, DELETE); POST normalmente no lo es.
- Preflight: Petición OPTIONS que el navegador envía antes de una petición CORS no simple para preguntar si está permitida.
- Backoff: Esperar cada vez más entre reintentos (1 s, 2 s, 4 s…) para no saturar un servicio que está fallando.
- Cookie: Dato pequeño que el navegador guarda por dominio y envía en cada petición a ese dominio; se usa sobre todo para la sesión.
- DevTools: Herramientas del navegador (F12) para inspeccionar el DOM y el CSS, la consola, la red, depurar y medir rendimiento.
- useEffect: Hook de React para sincronizar un componente con un sistema externo, con dependencias y función de limpieza.

## Preguntas sugeridas al alumno
- (por-que) ¿Por qué fetch no lanza error con un 404?
- (comparar) Compara 401 y 403.
- (aplicar) Diseña los estados de una lista que carga datos de una API.
- (que-pasa-si) ¿Qué pasa si un buscador hace una petición por cada tecla sin cancelar las anteriores?
- (por-que) Te sale un error de CORS. ¿Dónde se arregla?
- (error-comun) Error común: usar GET para una acción que modifica datos.
- (por-que) ¿Por qué es peligroso reintentar automáticamente un POST que falló por timeout?
- (aplicar) ¿Qué debe hacer la interfaz ante un 401, un 403, un 422 y un 503?

## Simulaciones del subtema
- clasificar: ¿Qué código de estado devolverías?
