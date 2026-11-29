---
title: HTTP y fetch
summary: Métodos, códigos de estado, cabeceras y JSON; consumir una API con
  fetch, manejar errores, estados de carga, cancelar peticiones y CORS a nivel
  básico.
order: 13
section: javascript
status: done
requires:
  - asincronia-y-event-loop
---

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
