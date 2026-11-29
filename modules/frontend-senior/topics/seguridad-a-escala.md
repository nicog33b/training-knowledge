---
title: "Seguridad a escala: autenticación y cadena de suministro"
summary: OAuth 2.0 y OIDC con PKCE, sesión frente a token, BFF, CSP estricta con
  nonces, Trusted Types, dependencias y SBOM.
order: 10
section: produccion
status: done
requires: []
---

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
