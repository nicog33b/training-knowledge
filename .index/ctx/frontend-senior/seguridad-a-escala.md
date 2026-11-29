# Subtema: Seguridad a escala: autenticación y cadena de suministro [frontend-senior/seguridad-a-escala]
OAuth 2.0 y OIDC con PKCE, sesión frente a token, BFF, CSP estricta con nonces, Trusted Types, dependencias y SBOM.

## Seguridad a escala: autenticación y cadena de suministro

El curso semi senior cubre XSS, CSP, CSRF y cookies. A nivel senior las preguntas son de **arquitectura**: cómo se autentica la aplicación frente a varios servicios, dónde viven los tokens, cómo se asegura que ningún script de terceros ni dependencia comprometida pueda robar a los usuarios, y cómo se convierte la seguridad en algo que el sistema garantiza, no en algo que cada persona debe recordar.

### OAuth 2.0 y OpenID Connect en una página
- **OAuth 2.0** es un marco de **autorización**: una aplicación obtiene un **token de acceso** para llamar a una API en nombre del usuario.
- **OpenID Connect** (OIDC) añade **autenticación** encima: un **ID token** que dice quién es el usuario.
- El flujo recomendado para aplicaciones web y móviles es **Authorization Code con PKCE**:
  1. La app redirige al proveedor de identidad con un `code_challenge` (hash de un secreto aleatorio, el `code_verifier`), un `state` contra CSRF y los permisos (`scope`).
  2. El usuario se autentica en el proveedor (nunca en tu formulario con su contraseña de Google).
  3. El proveedor redirige de vuelta con un **código** de un solo uso.
  4. La app canjea el código **más el verifier** por los tokens. Quien intercepte el código no puede canjearlo sin el verifier.
- El flujo **implícito** (tokens en la URL) está **desaconsejado**.

### Sesión, tokens y el patrón BFF
| Modelo | Dónde está el token | Riesgo principal |
|---|---|---|
| **Tokens en el navegador** (SPA pura) | memoria o almacenamiento del navegador | un XSS puede robarlos o usarlos; refresh tokens expuestos |
| **Sesión con cookie** | el servidor guarda la sesión; el navegador solo una cookie `HttpOnly` | CSRF (se mitiga con SameSite y tokens) |
| **BFF** (*backend for frontend*) | el BFF guarda los tokens; el navegador solo tiene una cookie de sesión `HttpOnly` con el BFF | el BFF es una pieza más que operar |

Con un **BFF**, el navegador nunca ve los tokens de acceso: el BFF hace el flujo OIDC, guarda y **rota** los tokens, y reenvía las llamadas a las APIs. Es el patrón que recomiendan las guías actuales de OAuth para aplicaciones de navegador con necesidades de seguridad serias. Los meta-frameworks con servidor (Next.js, React Router) hacen natural este modelo.
Buenas prácticas de tokens:
- Tokens de acceso de **vida corta** (minutos) y refresh tokens con **rotación** y detección de reutilización.
- **Cierre de sesión** real: invalidar en el servidor y en el proveedor, no solo borrar la cookie.
- Scopes mínimos.

### CSP estricta con nonces
Una CSP basada en listas de dominios (`script-src cdn.ejemplo.com`) es fácil de saltar si alguno de esos dominios sirve contenido controlable. La recomendada:
```
Content-Security-Policy:
  script-src 'nonce-{aleatorio-por-respuesta}' 'strict-dynamic';
  object-src 'none'; base-uri 'none'; frame-ancestors 'none';
  report-to csp-endpoint
```
- El servidor genera un **nonce** distinto en cada respuesta y lo pone en cada `<script nonce="…">` legítimo; un script inyectado no lo conoce.
- **`strict-dynamic`**: los scripts con nonce pueden cargar otros scripts (útil con bundlers y terceros que cargan módulos).
- Requiere renderizar el HTML en servidor (o usar hashes en sitios estáticos).
- Despliégala en **Report-Only**, analiza los informes y actívala.

### Trusted Types
Una CSP con `require-trusted-types-for 'script'` hace que el navegador **rechace** asignar strings a los "sumideros" peligrosos (`innerHTML`, `eval`, `script.src`…) salvo que pasen por una **política** que tú defines (por ejemplo, sanear con DOMPurify). Convierte el XSS basado en DOM en algo que se detecta por diseño, y concentra en un único sitio revisable todo el código que puede insertar HTML. Soporte completo en navegadores basados en Chromium; en el resto sirve de defensa adicional donde exista.

### Cadena de suministro
El código que más se ejecuta en tu web no es tuyo: dependencias de npm (cientos de paquetes transitivos), scripts de terceros y las herramientas de build. Ataques reales: paquetes populares comprometidos que publican una versión maliciosa, nombres casi iguales (*typosquatting*), scripts de instalación que roban credenciales de la CI, CDNs de terceros que sirven código alterado.
Defensas por capas:
- **Lockfile** obligatorio e instalación congelada en la CI.
- **Retraso en actualizaciones** (no instalar versiones publicadas hace minutos) y revisión de las nuevas dependencias (mantenimiento, scripts de instalación, permisos que necesita).
- Desactivar o limitar **scripts de instalación** donde se pueda.
- Herramientas de análisis (Dependabot, Socket, Snyk, `npm audit`) y alertas.
- **SBOM** (*Software Bill of Materials*): inventario de todos los componentes y versiones de cada release, para saber en minutos si te afecta una vulnerabilidad nueva.
- **Procedencia** de paquetes (npm provenance, firmas) para verificar que se construyeron desde el repositorio declarado.
- **Secretos** de la CI con mínimo privilegio y tokens de corta vida (OIDC entre la CI y la nube, en lugar de claves fijas).
- Scripts de terceros: inventario con dueño, **SRI** cuando la URL es fija, autoalojar cuando sea posible, y sandbox (iframe con `sandbox`) para widgets que no necesitan acceso a tu página.

### Datos sensibles y privacidad por diseño
- Mínimo de datos personales en el cliente, en logs, en analítica y en URLs.
- Cabeceras de seguridad consistentes desde la plataforma (no por página).
- Revisión de permisos del navegador (`Permissions-Policy`).
- Para pagos, usar los **campos alojados** del proveedor (iframes) para que los datos de tarjeta nunca toquen tu código.

### Seguridad como sistema
- **Valores seguros por defecto**: el componente `Html` del design system sanea siempre; la plantilla del proyecto trae CSP y cabeceras; el cliente HTTP no permite URLs de usuario sin validar.
- **Reglas de lint** que prohíben `dangerouslySetInnerHTML` salvo en el componente autorizado.
- **Revisión de amenazas** en features que tocan autenticación, pagos, datos personales o contenido generado por usuarios.
- Programa de **divulgación responsable** y un proceso para responder a vulnerabilidades.
- Formación concreta (lo que ha pasado en vuestro código, no presentaciones genéricas).

### Errores comunes
- Flujo implícito de OAuth o tokens de larga vida en `localStorage`.
- CSP con `unsafe-inline` "temporal" que se queda para siempre.
- Instalar dependencias en la CI sin lockfile congelado.
- Cargar un script de marketing desde un dominio ajeno sin dueño ni revisión.
- Confiar en que la seguridad "es cosa del backend".

### En resumen
**Authorization Code con PKCE y, para aplicaciones serias, un BFF que mantiene los tokens fuera del navegador; CSP estricta con nonces y `strict-dynamic`, Trusted Types para el XSS de DOM; cadena de suministro con lockfile, revisión, SBOM, procedencia y mínimo privilegio; y valores seguros por defecto en la plataforma.**

## Glosario usado
- API: Application Programming Interface. Contrato por el cual un programa expone funciones a otro.
- HTTP: Protocolo de petición-respuesta de la web: el cliente envía un método (GET, POST…) a una URL y el servidor responde con un código de estado y un cuerpo.
- Repositorio: Carpeta de un proyecto bajo control de versiones (normalmente Git) con todo su historial de cambios.
- CI: Integración continua: cada cambio se construye y se prueba automáticamente en un servidor antes de integrarlo.
- DOM: Árbol de objetos que representa la página y que JavaScript puede leer y modificar.
- XSS: Ataque que inyecta código en una página (p. ej. vía innerHTML con datos del usuario) para ejecutarlo en el navegador de otros.
- Cookie: Dato pequeño que el navegador guarda por dominio y envía en cada petición a ese dominio; se usa sobre todo para la sesión.
- npm: Gestor de paquetes de JavaScript; instala dependencias en node_modules y ejecuta los scripts del package.json.
- Lockfile: Archivo que fija la versión exacta de cada dependencia instalada para que todos instalen lo mismo; se sube al repositorio.
- Typosquatting: Publicar paquetes con nombres casi iguales a los populares para que alguien los instale por error.
- Componente: Pieza reutilizable de interfaz; en React, una función que recibe props y devuelve lo que se pinta.
- SameSite: Atributo de cookie que limita su envío en peticiones desde otros sitios (Lax, Strict, None).
- React: Librería para construir interfaces como funciones del estado, con componentes y reconciliación del DOM.
- Bundler: Herramienta que transforma, resuelve y empaqueta módulos para el navegador (Vite, Rollup, esbuild, webpack).
- CSP: Cabecera que limita qué scripts, estilos y recursos puede cargar una página; mitiga XSS.
- CSRF: Ataque en el que otra web hace que el navegador de la víctima envíe peticiones a tu sitio con sus cookies.
- SRI: Hash en una etiqueta script o link que garantiza que el archivo de un tercero no fue alterado.
- DOMPurify: Librería que sanea HTML no confiable eliminando lo que pueda ejecutar código.
- SPA: Aplicación que cambia de vista en el navegador sin recargar la página completa.
- Design system: Conjunto de tokens, componentes, patrones y documentación que hace consistente la interfaz de un producto.
- Invalidación: Marcar datos cacheados como obsoletos para que se vuelvan a pedir, por ejemplo tras una mutación.
- BFF: Backend propio del frontend que agrega APIs, gestiona la sesión y entrega datos con la forma que necesitan las pantallas.
- Dependabot: Bots que abren PRs para actualizar dependencias y avisar de vulnerabilidades.
- Nonce: Valor aleatorio por respuesta que la CSP exige en cada script permitido; un script inyectado no lo conoce.
- Meta-framework: Framework sobre una librería de UI que añade rutas, renderizado en servidor, datos y build (Next.js, React Router, Astro).
- OAuth 2.0: Marco de autorización con el que una app obtiene un token de acceso para llamar a una API en nombre del usuario.
- OIDC: Capa de autenticación sobre OAuth 2.0 que entrega un ID token con la identidad del usuario.
- PKCE: Extensión del flujo Authorization Code que impide canjear un código interceptado sin el secreto original de la app.
- Refresh token: Token de larga vida para obtener nuevos tokens de acceso de vida corta; debe rotarse y protegerse.
- Trusted Types: Mecanismo que hace que el navegador rechace strings en sumideros peligrosos (innerHTML) salvo que pasen por una política.
- SBOM: Inventario de todos los componentes y versiones de una release para saber rápido si te afecta una vulnerabilidad.
- Procedencia: Prueba verificable de que un paquete se construyó desde un repositorio y un proceso concretos.
- Cadena de suministro: Todo el código y herramientas de terceros que entran en tu producto (dependencias, scripts, build) y sus riesgos.

## Preguntas sugeridas al alumno
- (por-que) ¿Qué problema resuelve PKCE en el flujo Authorization Code?
- (comparar) Compara guardar los tokens OAuth en el navegador con un BFF.
- (por-que) ¿Qué ventaja tiene una CSP con nonce y strict-dynamic sobre una lista de dominios permitidos?
- (aplicar) ¿Qué hace Trusted Types y por qué ayuda a escala?
- (aplicar) Un paquete popular de npm publica una versión maliciosa. ¿Qué defensas limitan el daño?
- (error-comun) Error común: mantener 'unsafe-inline' en la CSP de forma temporal.
