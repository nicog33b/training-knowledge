# Subtema: Almacenamiento en el navegador [frontend-junior/almacenamiento-del-navegador]
Cookies, localStorage, sessionStorage, IndexedDB y la URL como estado: qué va en cada sitio, límites y qué no guardar nunca.

## Almacenamiento en el navegador

A veces hay que **recordar algo en el cliente**: el tema elegido, un carrito sin cuenta, un borrador, datos para funcionar sin conexión. El navegador ofrece varios almacenes con reglas muy distintas. Elegir mal causa bugs, lentitud o agujeros de seguridad.

### Las opciones
| Almacén | Capacidad | Vive | Se envía al servidor | Uso típico |
|---|---|---|---|---|
| **Cookies** | ~4 KB cada una | hasta su expiración | **sí, en cada petición** al dominio | sesión, preferencias que el servidor necesita |
| **localStorage** | ~5 MB por origen | hasta que se borre | no | preferencias, tema, idioma |
| **sessionStorage** | ~5 MB | hasta cerrar la pestaña | no | estado temporal de un flujo en esa pestaña |
| **IndexedDB** | grande (depende del disco) | hasta que se borre | no | muchos datos, offline, archivos |
| **URL** | la longitud de la URL | lo que dure el enlace | sí (salvo el `#`) | filtros, búsqueda, página actual |
| **Cache API** | grande | hasta que se borre | no | respuestas HTTP para offline (service workers) |

Todo está aislado **por origen**: `app.com` no puede leer el `localStorage` de `otra.com`.

### localStorage y sessionStorage
```js
localStorage.setItem('tema', 'oscuro');
const tema = localStorage.getItem('tema') ?? 'claro';

// Solo guarda strings: serializa objetos
localStorage.setItem('carrito', JSON.stringify(carrito));
const guardado = JSON.parse(localStorage.getItem('carrito') ?? '[]');
```
- Es **síncrono**: leer o escribir mucho bloquea el hilo principal. Guarda poco.
- Puede **fallar**: modo privado, cuota llena, el usuario lo bloqueó. Envuélvelo en `try/catch` y que la app funcione sin él.
- Puede contener datos **viejos o corruptos** de una versión anterior de tu app: valida al leer y versiona la clave (`carrito:v2`).
- El evento `storage` avisa a **otras pestañas** del mismo origen cuando cambia: útil para sincronizar el cierre de sesión.

### Cookies
```
Set-Cookie: sesion=abc123; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=86400
```
- **`HttpOnly`**: JavaScript no puede leerla. Protege la sesión si hay un XSS.
- **`Secure`**: solo por HTTPS.
- **`SameSite=Lax`** (o `Strict`): no se envía en la mayoría de peticiones desde otros sitios; ayuda contra CSRF.
- Se envían **en cada petición** al dominio: cookies grandes hacen más lenta cada petición, incluidas imágenes.
Las cookies de sesión las crea el **servidor**; desde el cliente raramente necesitas escribir cookies.

### IndexedDB
Base de datos del navegador, **asíncrona**, con índices y transacciones. Para guardar cientos de registros, archivos o una copia de datos para trabajar sin conexión. Su API es incómoda; se usa con una librería pequeña (por ejemplo `idb`) o a través de herramientas de caché.

### La URL también es almacenamiento
Filtros, orden, búsqueda, página y pestaña activa deben ir en la **URL**:
```js
const params = new URLSearchParams(location.search);
params.set('orden', 'precio');
history.replaceState(null, '', `?${params}`);
```
Así el usuario puede **compartir el enlace**, recargar sin perder nada y usar el botón atrás. Es estado que la gente espera que se conserve.

### Qué NO guardar nunca en el cliente
- **Contraseñas** ni datos de tarjetas.
- **Secretos** (claves de API privadas): todo lo del cliente es legible.
- **Tokens de sesión en `localStorage`** si puedes evitarlo: cualquier script inyectado (XSS) los lee. Prefiere cookie `HttpOnly`.
- Datos personales sensibles sin necesidad: en un ordenador compartido los verá el siguiente.
Y al **cerrar sesión**, borra lo que guardaste del usuario.

### Privacidad y consentimiento
Las cookies y almacenamientos que **rastrean** al usuario (analítica de terceros, publicidad) suelen necesitar **consentimiento** según la ley de cada país (por ejemplo, el RGPD en Europa). Las estrictamente necesarias (sesión, carrito) normalmente no. Consulta con tu equipo qué aplica.

### Ejemplo resuelto: recordar el tema
```js
function leerTema() {
  try { return localStorage.getItem('tema'); } catch { return null; }
}
function guardarTema(t) {
  try { localStorage.setItem('tema', t); } catch { /* sin almacenamiento: no pasa nada */ }
  document.documentElement.dataset.tema = t;
}
guardarTema(leerTema() ?? (matchMedia('(prefers-color-scheme: dark)').matches ? 'oscuro' : 'claro'));
```
Respeta la preferencia del sistema si el usuario no eligió, no rompe si el almacenamiento falla y aplica el tema antes de pintar para evitar un destello.

### Errores comunes
- Guardar el token de sesión en `localStorage`.
- No manejar que `localStorage` lance error o devuelva `null`.
- `JSON.parse` sin `try/catch` sobre datos que pudieron corromperse.
- Guardar filtros en memoria en lugar de en la URL.
- Usar `localStorage` como base de datos de miles de registros.

### En resumen
**Preferencias pequeñas → localStorage; temporal de pestaña → sessionStorage; mucho o offline → IndexedDB; sesión → cookie HttpOnly del servidor; estado compartible → URL.** Y nada secreto en el cliente.

## Subtemas relacionados (solo resumen; el cuerpo con leer_subtema)
- http-y-fetch: HTTP y fetch — Métodos, códigos de estado, cabeceras y JSON; consumir una API con fetch, manejar errores, estados de carga, cancelar peticiones y CORS a nivel básico. [secciones: HTTP y fetch · HTTP en cinco ideas · Códigos de estado · fetch · Los cuatro estados de la interfaz · Cancelar, limitar y reintentar · Autenticación, a nivel básico · CORS y mismo origen · Depurar con Network · Errores comunes · En resumen]

## Glosario usado
- API: Application Programming Interface. Contrato por el cual un programa expone funciones a otro.
- HTTP: Protocolo de petición-respuesta de la web: el cliente envía un método (GET, POST…) a una URL y el servidor responde con un código de estado y un cuerpo.
- Hilo principal: Hilo del navegador donde corre el JavaScript de la página y que además pinta y responde a la interacción.
- XSS: Ataque que inyecta código en una página (p. ej. vía innerHTML con datos del usuario) para ejecutarlo en el navegador de otros.
- Mismo origen: Combinación de esquema, dominio y puerto de una URL; la base de las reglas de seguridad del navegador.
- TLS: Protocolo que cifra la conexión y verifica el certificado del servidor; es la "S" de HTTPS.
- localStorage: Almacén síncrono de strings por origen (~5 MB) que persiste hasta que se borra y se comparte entre pestañas.
- sessionStorage: Como localStorage pero solo vive mientras dura la pestaña y no se comparte con otras.
- IndexedDB: Base de datos asíncrona del navegador, con índices y transacciones, para mucho volumen o uso sin conexión.
- Cookie: Dato pequeño que el navegador guarda por dominio y envía en cada petición a ese dominio; se usa sobre todo para la sesión.
- HttpOnly: Atributo de cookie que impide leerla desde JavaScript.

## Preguntas sugeridas al alumno
- (por-que) ¿Por qué no conviene guardar el token de sesión en localStorage?
- (aplicar) ¿Dónde guardarías los filtros de una tabla de pedidos y por qué?
- (comparar) Compara localStorage y sessionStorage.
- (que-pasa-si) ¿Qué pasa si tu app hace JSON.parse(localStorage.getItem('carrito')) sin protección?
- (por-que) ¿Por qué una cookie grande puede hacer más lenta toda la web?
- (error-comun) Error común: guardar en el navegador la clave de la API de pagos para llamar desde el cliente.

## Simulaciones del subtema
- clasificar: ¿Dónde lo guardo?

## Herramientas del curso en este subtema
- decision: ¿Dónde guardo este dato en el navegador? — Asistente para elegir entre URL, localStorage, sessionStorage, IndexedDB, cookie del servidor o ningún sitio.
