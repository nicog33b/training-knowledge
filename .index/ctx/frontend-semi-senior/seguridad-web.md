# Subtema: Seguridad web para frontend [frontend-semi-senior/seguridad-web]
XSS y cómo lo evitan los frameworks, CSP, CSRF y cookies SameSite, CORS, dónde guardar tokens y dependencias vulnerables.

## Seguridad web para frontend

El frontend corre en un entorno **hostil**: el navegador del usuario, con extensiones, redes inseguras, scripts de terceros y atacantes que escriben datos que otros verán. La seguridad de verdad (permisos, validación) vive en el servidor, pero el frontend puede **abrir o cerrar** puertas muy grandes.

### XSS: el ataque más importante del frontend
**Cross-Site Scripting**: lograr que tu página ejecute código del atacante, con todos los permisos del usuario (leer la página, hacer peticiones en su nombre, robar datos visibles).
- **Almacenado**: el atacante guarda `<img src=x onerror=…>` en su nombre de perfil y se ejecuta a quien lo vea.
- **Reflejado**: viene en la URL (`?q=<script>…`) y la página lo pinta.
- **Basado en DOM**: tu JavaScript toma algo de `location.hash` o `postMessage` y lo mete en `innerHTML`.

React, Vue y Angular **escapan el texto** por defecto: `{comentario}` nunca se ejecuta. El peligro está en las **salidas de emergencia**:
- `dangerouslySetInnerHTML`, `v-html`, `innerHTML`, `insertAdjacentHTML`, `document.write`.
- **URLs** con `javascript:` en `href` o `src`: `<a href={usuario.web}>` es peligroso si `web` es `javascript:robar()`. Valida que empiece por `https:`.
- `eval`, `new Function`, `setTimeout('código como string')`.
- Datos de usuario dentro de `<script>` en el HTML del servidor (por ejemplo, estado inicial serializado sin escapar).
Si necesitas HTML de usuarios (markdown, editor rico), **sanéalo** con una librería probada como **DOMPurify**, con una lista de etiquetas permitidas, justo antes de insertarlo.

### CSP: el cinturón de seguridad
La **Content Security Policy** es una cabecera que dice qué puede cargar y ejecutar la página:
```
Content-Security-Policy: default-src 'self'; script-src 'self' 'nonce-r4nd0m'; object-src 'none'; base-uri 'none'; frame-ancestors 'none'
```
- Con una CSP **estricta** (scripts solo con *nonce* o *hash*, sin `unsafe-inline` ni `unsafe-eval`), un XSS que consiga inyectar `<script>` no se ejecuta.
- `frame-ancestors 'none'` impide que otra web meta la tuya en un iframe (*clickjacking*).
- Despliégala primero en modo **`Content-Security-Policy-Report-Only`** y recoge informes para ver qué romperías.
- Es una **segunda línea**, no sustituye a no tener XSS.

### CSRF y cookies
**CSRF** (*Cross-Site Request Forgery*): otra web hace que el navegador de la víctima envíe una petición a tu sitio, y el navegador adjunta sus cookies.
- Cookies con **`SameSite=Lax`** (valor por defecto en navegadores modernos) o `Strict`: no se envían en la mayoría de peticiones iniciadas desde otros sitios.
- **Tokens anti-CSRF** en formularios y peticiones que cambian datos, o comprobar la cabecera `Origin` en el servidor.
- **Nunca** cambies datos con `GET`.

### ¿Dónde guardo el token de sesión?
| Opción | Riesgo principal |
|---|---|
| `localStorage` / `sessionStorage` | **cualquier XSS lo lee** y lo usa desde otro sitio, durante días |
| Memoria (variable JS) | se pierde al recargar; un XSS puede usarlo mientras la página está abierta |
| Cookie **`HttpOnly; Secure; SameSite`** | JavaScript no puede leerla; hay que cuidar CSRF |

Para la mayoría de aplicaciones web, la **cookie HttpOnly** es la opción más segura: un XSS sigue siendo grave (puede actuar mientras el usuario tiene la página abierta), pero no puede **robar** la sesión. El curso senior profundiza en OAuth, OIDC y el patrón BFF.

### CORS no es seguridad del servidor
CORS controla qué **páginas** pueden **leer** respuestas desde un navegador. No impide que alguien llame a tu API con `curl` o un script. Y `Access-Control-Allow-Origin: *` junto a cookies no está permitido por el navegador por algo: no reflejes cualquier `Origin` con `credentials`. La **autorización** va siempre en el servidor, en cada petición.

### Otras cabeceras útiles
- `Strict-Transport-Security` (HSTS): solo HTTPS.
- `X-Content-Type-Options: nosniff`: el navegador no adivina tipos de archivo.
- `Referrer-Policy: strict-origin-when-cross-origin`: no filtrar URLs completas a terceros.
- `Permissions-Policy`: desactivar cámara, micrófono o geolocalización si no los usas.

### Scripts de terceros y dependencias
La mayor parte del código que envías **no lo escribiste tú**:
- **Lockfile** y auditorías automáticas (Dependabot, Renovate, `npm audit`).
- Revisa paquetes nuevos: mantenimiento, popularidad, scripts de instalación.
- Scripts de terceros (analítica, chat, A/B testing) se ejecutan con **todos los permisos** de tu página. Cárgalos solo si aportan, desde dominios fiables, y con **SRI** (`integrity="sha384-…"`) cuando la URL apunta a una versión fija.
- Nada de secretos en el bundle ni en variables de entorno públicas.

### Datos sensibles en el cliente
- No pongas datos personales en URLs (quedan en historiales, logs y la cabecera Referer).
- Borra datos del usuario del almacenamiento al cerrar sesión.
- Ten cuidado con lo que envías a herramientas de errores y analítica (contraseñas en formularios, tokens en URLs).
- `autocomplete="off"` no es seguridad; no lo pongas en contraseñas.

### Errores comunes
- `dangerouslySetInnerHTML` con contenido no saneado.
- `href` con URLs de usuario sin validar el esquema.
- Tokens en `localStorage` "porque es lo que hace el tutorial".
- Pensar que CORS protege la API.
- Comprobar permisos solo ocultando botones en la UI.

### En resumen
**Escapar siempre (y sanear con DOMPurify cuando haya que insertar HTML), CSP estricta como segunda línea, cookies HttpOnly + Secure + SameSite para la sesión, nada de GET que cambie datos, CORS no es autorización, y terceros con cuentagotas.**

## Glosario usado
- API: Application Programming Interface. Contrato por el cual un programa expone funciones a otro.
- DOM: Árbol de objetos que representa la página y que JavaScript puede leer y modificar.
- XSS: Ataque que inyecta código en una página (p. ej. vía innerHTML con datos del usuario) para ejecutarlo en el navegador de otros.
- CORS: Mecanismo por el que un servidor permite, con cabeceras, que páginas de otro origen lean sus respuestas.
- TLS: Protocolo que cifra la conexión y verifica el certificado del servidor; es la "S" de HTTPS.
- Cookie: Dato pequeño que el navegador guarda por dominio y envía en cada petición a ese dominio; se usa sobre todo para la sesión.
- Lockfile: Archivo que fija la versión exacta de cada dependencia instalada para que todos instalen lo mismo; se sube al repositorio.
- Variable de entorno: Valor de configuración que se pasa al programa desde fuera del código; los secretos nunca van en .env subido al repo.
- HttpOnly: Atributo de cookie que impide leerla desde JavaScript.
- SameSite: Atributo de cookie que limita su envío en peticiones desde otros sitios (Lax, Strict, None).
- React: Librería para construir interfaces como funciones del estado, con componentes y reconciliación del DOM.
- CSP: Cabecera que limita qué scripts, estilos y recursos puede cargar una página; mitiga XSS.
- CSRF: Ataque en el que otra web hace que el navegador de la víctima envíe peticiones a tu sitio con sus cookies.
- SRI: Hash en una etiqueta script o link que garantiza que el archivo de un tercero no fue alterado.
- DOMPurify: Librería que sanea HTML no confiable eliminando lo que pueda ejecutar código.
- BFF: Backend propio del frontend que agrega APIs, gestiona la sesión y entrega datos con la forma que necesitan las pantallas.
- Dependabot: Bots que abren PRs para actualizar dependencias y avisar de vulnerabilidades.
- Clickjacking: Meter tu web en un iframe invisible de otra para engañar al usuario y que pulse algo; se evita con frame-ancestors.
- HSTS: Cabecera que obliga al navegador a usar siempre HTTPS con ese dominio.
- Nonce: Valor aleatorio por respuesta que la CSP exige en cada script permitido; un script inyectado no lo conoce.

## Preguntas sugeridas al alumno
- (por-que) ¿Por qué React previene la mayoría de XSS y dónde deja de hacerlo?
- (comparar) Compara guardar el token de sesión en localStorage o en una cookie HttpOnly.
- (que-pasa-si) ¿Qué pasa si confías en CORS para proteger tu API?
- (aplicar) Tienes que mostrar comentarios en markdown escritos por usuarios. ¿Cómo lo haces seguro?
- (por-que) ¿Por qué una CSP estricta reduce el impacto de un XSS?
- (error-comun) Error común: añadir scripts de terceros sin revisar.
- (por-que) ¿Por qué <a href={usuario.web}> puede ser un XSS aunque React escape el texto?
- (aplicar) ¿Por qué desplegar la CSP primero en modo Report-Only?
