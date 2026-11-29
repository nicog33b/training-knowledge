# Subtema: Consumir APIs: REST, GraphQL y contratos [frontend-semi-senior/apis-rest-y-graphql]
Diseño REST desde el cliente, paginación, errores, caché HTTP (Cache-Control, ETag), GraphQL, tipos generados desde OpenAPI y tRPC.

## Consumir APIs: REST, GraphQL y contratos

Un semi senior no solo "hace fetch": entiende el **contrato** con el backend, propone mejoras cuando la API dificulta el frontend y evita que un cambio en el servidor rompa la interfaz en silencio.

### REST desde el cliente
REST organiza la API en **recursos** con URLs y usa los métodos HTTP:
| Acción | Petición | Respuesta típica |
|---|---|---|
| Listar | `GET /pedidos?estado=pendiente&limit=20` | 200 + lista paginada |
| Ver uno | `GET /pedidos/42` | 200, o 404 |
| Crear | `POST /pedidos` | 201 + el recurso creado (y `Location`) |
| Actualizar parcial | `PATCH /pedidos/42` | 200 + recurso, o 204 |
| Borrar | `DELETE /pedidos/42` | 204 |

Pide al backend que **devuelva el recurso actualizado** tras crear o editar: así actualizas la caché sin otra petición.

### Paginación
- **Por offset** (`?page=3&limit=20`): sencilla y permite saltar a una página, pero con datos que cambian puedes **repetir o saltarte** elementos, y es lenta en tablas enormes.
- **Por cursor** (`?after=eyJpZCI6NDJ9&limit=20`): el servidor devuelve un cursor opaco al siguiente bloque. Estable con datos que cambian y eficiente; ideal para **scroll infinito** y feeds. No permite "ir a la página 7".
```ts
useInfiniteQuery({
  queryKey: ['actividad'],
  queryFn: ({ pageParam, signal }) => api.actividad({ after: pageParam, signal }),
  initialPageParam: null,
  getNextPageParam: (ultima) => ultima.siguienteCursor ?? undefined,
});
```

### Errores con forma
Acuerda un formato de error común. El estándar **Problem Details** (RFC 9457) es una buena base:
```json
{ "type": "https://api.tienda.com/errores/validacion", "title": "Datos inválidos", "status": 422,
  "errors": { "email": "Ya existe una cuenta con ese correo" } }
```
Con un formato fijo, un solo helper del cliente traduce cualquier error a mensajes de formulario o avisos generales.

### Caché HTTP: que el navegador trabaje
- **`Cache-Control: max-age=60`**: el navegador reutiliza la respuesta 60 s sin preguntar.
- **`ETag`**: el servidor manda una huella del contenido; el cliente revalida con `If-None-Match` y, si no cambió, recibe **`304 Not Modified`** sin cuerpo.
- **`stale-while-revalidate`**: sirve lo cacheado mientras revalida en segundo plano.
- **`Vary`**: la respuesta cambia según una cabecera (idioma, codificación).
- Respuestas privadas del usuario: `Cache-Control: private` (nunca en una CDN compartida). Datos sensibles: `no-store`.
La caché de TanStack Query y la caché HTTP se complementan: una evita peticiones dentro de la app, la otra abarata las que se hacen.

### GraphQL
El cliente pide **exactamente los campos** que necesita a un único endpoint:
```graphql
query DetallePedido($id: ID!) {
  pedido(id: $id) { id total estado cliente { nombre } lineas { producto { nombre } cantidad } }
}
```
| | REST | GraphQL |
|---|---|---|
| Forma de la respuesta | la decide el servidor | la decide el cliente |
| Over/under-fetching | frecuente | se evita |
| Caché HTTP | natural (GET por URL) | más difícil (POST a un endpoint); se cachea en el cliente por id |
| Errores | códigos HTTP | casi siempre 200 con un array `errors` |
| Tipos | con OpenAPI | esquema tipado de serie |
| Riesgos | muchos endpoints | consultas carísimas si el servidor no las limita |

Clientes como Apollo, urql o Relay normalizan la caché por `id` y `__typename`. Con GraphQL, comprueba **siempre** `errors` aunque el estado sea 200.

### Contratos tipados de punta a punta
El mayor riesgo de una API es que **cambie y el frontend no se entere** hasta que falla en producción:
- **OpenAPI**: el backend publica la especificación y generas tipos y cliente (`openapi-typescript`, Orval). Si el backend cambia un campo, tu build falla.
- **GraphQL Codegen**: tipos de cada query a partir del esquema.
- **tRPC** (o similares): si frontend y backend son TypeScript en el mismo monorepo, los tipos del servidor se usan directamente en el cliente sin generar nada.
- Y en ejecución, **valida** lo que llega (zod) en las fronteras críticas: los tipos generados describen lo que **debería** llegar.

### Una capa de API en el cliente
No repartas `fetch` por los componentes. Una capa pequeña centraliza:
- URL base y cabeceras (idioma, versión).
- Autenticación (cookies o token) y reintentos.
- Traducción de errores a un tipo común.
- Validación de respuestas.
- Cancelación con `signal`.
Los componentes llaman a `api.pedidos.listar(filtro)` y no saben de HTTP. Cambiar de REST a GraphQL, o mockear en tests, toca un solo sitio.

### Tiempo real, en una línea
Si los datos cambian a menudo: revalidar al enfocar la pestaña, **polling** cada N segundos, o **SSE/WebSocket** para empujar cambios (lo verás en el curso senior).

### Colaborar con backend
- Pide que la API esté pensada para **las pantallas** (si cada vista necesita 6 peticiones encadenadas, propón un endpoint agregado o un BFF).
- Acordad paginación, formato de errores y fechas (**ISO 8601 en UTC**).
- Mock del contrato desde el día uno (MSW) para avanzar en paralelo.

### Errores comunes
- Asumir que la respuesta tiene la forma esperada sin validar.
- Tratar un 200 de GraphQL como éxito sin mirar `errors`.
- Paginación por offset en un feed que cambia constantemente.
- `fetch` repartido por cien componentes.
- Cachear en una CDN respuestas privadas del usuario.

### En resumen
**Recursos y métodos claros en REST, paginación por cursor para listas vivas, errores con forma común, caché HTTP con ETag, GraphQL cuando el cliente necesita elegir campos, y tipos generados del contrato más validación en ejecución.** Todo detrás de una capa de API.

## Subtemas relacionados (solo resumen; el cuerpo con leer_subtema)
- estado-y-datos-del-servidor: Estado de la UI y datos del servidor — Distinguir estado local, compartido y datos del servidor; caché, claves de consulta, revalidación, mutaciones e invalidación con TanStack Query. [secciones: Estado de la UI y datos del servidor · Cinco tipos de estado · Los datos del servidor no son tuyos · TanStack Query en lo esencial · Mutaciones e invalidación · Actualización optimista · Estados de carga sin parpadeos · Estado global de cliente: menos de lo que crees · Errores comunes · En resumen]

## Glosario usado
- API: Application Programming Interface. Contrato por el cual un programa expone funciones a otro.
- HTTP: Protocolo de petición-respuesta de la web: el cliente envía un método (GET, POST…) a una URL y el servidor responde con un código de estado y un cuerpo.
- fetch: API del navegador para hacer peticiones HTTP que devuelve una promesa con la respuesta.
- Cache-Control: Cabecera HTTP con la que el servidor dice cuánto tiempo y cómo puede reutilizarse una respuesta (max-age, no-cache, immutable).
- Cookie: Dato pequeño que el navegador guarda por dominio y envía en cada petición a ese dominio; se usa sobre todo para la sesión.
- Componente: Pieza reutilizable de interfaz; en React, una función que recibe props y devuelve lo que se pinta.
- TypeScript: Superconjunto de JavaScript con tipos estáticos que se comprueban al compilar y desaparecen en ejecución.
- zod: Librería para declarar esquemas que validan datos en ejecución y de los que se deriva el tipo de TypeScript.
- Revalidación: Volver a pedir datos cacheados para comprobar si cambiaron, mostrando mientras tanto los anteriores.
- MSW: Herramienta que intercepta peticiones de red para simular la API en tests y desarrollo.
- Paginación por cursor: Paginar con un marcador del último elemento visto en lugar de un número de página; estable ante inserciones.
- SSE: Canal HTTP en el que el servidor envía eventos al cliente de forma continua (una sola dirección).
- WebSocket: Conexión persistente y bidireccional entre navegador y servidor para tiempo real.
- CDN: Red de servidores repartidos geográficamente que sirve contenido desde el punto más cercano al usuario.
- TanStack Query: Librería de caché de datos del servidor con claves de consulta, revalidación, reintentos, mutaciones e invalidación.
- REST: Estilo de API organizado en recursos con URLs y métodos HTTP (GET, POST, PATCH, DELETE).
- GraphQL: Lenguaje de consultas en el que el cliente pide exactamente los campos que necesita a un endpoint con esquema tipado.
- Paginación por offset: Paginar con número de página o desplazamiento; permite saltar de página pero repite o salta elementos si los datos cambian.
- ETag: Huella del contenido que permite revalidar una respuesta; si no cambió, el servidor contesta 304 sin cuerpo.
- Problem Details: Formato estándar de errores HTTP en JSON (type, title, status, detail) que puede ampliarse con errores por campo.
- OpenAPI: Especificación que describe una API REST; de ella se generan tipos y clientes para el frontend.
- tRPC: Forma de llamar al backend TypeScript desde el cliente usando directamente sus tipos, sin generar código.
- BFF: Backend propio del frontend que agrega APIs, gestiona la sesión y entrega datos con la forma que necesitan las pantallas.
- Polling: Volver a pedir datos cada cierto tiempo para detectar cambios; simple, pero gasta peticiones.
- ISO 8601: Formato estándar de fechas (2026-11-29T09:30:00Z); conviene guardar y transmitir en UTC.

## Preguntas sugeridas al alumno
- (comparar) Compara paginación por offset y por cursor para un feed de actividad.
- (que-pasa-si) ¿Qué pasa si tratas una respuesta 200 de GraphQL como éxito sin mirar errors?
- (por-que) ¿Para qué sirven ETag y la respuesta 304?
- (aplicar) ¿Cómo evitas que un cambio en el backend rompa el frontend en silencio?
- (por-que) ¿Por qué conviene una capa de API en lugar de fetch repartido por los componentes?
- (error-comun) Error común: cachear en la CDN la respuesta de /api/mi-perfil.
