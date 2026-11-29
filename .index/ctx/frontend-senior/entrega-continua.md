# Subtema: Entrega continua y despliegue frontend [frontend-senior/entrega-continua]
Pipelines, builds reproducibles, caché de monorepo, previews por PR, despliegue atómico en CDN y edge, versiones desfasadas y rollback en minutos.

## Entrega continua y despliegue frontend

Desplegar debería ser **aburrido**: algo que ocurre varias veces al día, sin ceremonias, y que se deshace en minutos si sale mal. Para el frontend eso implica builds reproducibles, artefactos inmutables, CDN bien configurada, entornos de preview y un plan para los usuarios que tienen abierta la versión anterior.

### Del commit a producción
1. **PR** → CI (tipos, lint, tests, build, presupuestos) → **preview** desplegada con su URL.
2. Merge a `main` → build **una sola vez** → artefacto versionado e inmutable.
3. Despliegue a **staging** (mismo artefacto) → e2e y comprobaciones.
4. **Producción** gradual (canary o flag) → vigilancia de métricas → 100 %.
5. Si algo falla: **rollback** al artefacto anterior en minutos.
**Construye una vez, despliega muchas**: el mismo artefacto que se probó es el que llega a producción. La configuración que cambia por entorno (URL de la API, claves públicas) se inyecta en tiempo de despliegue o se lee en ejecución, no se recompila.

### Builds reproducibles y rápidos
- Versión de Node fijada, `npm ci`/`pnpm install --frozen-lockfile`, sin depender de la hora ni de la máquina.
- **Caché de tareas** en monorepos (Turborepo, Nx) local y **remota**: si un paquete no cambió, se reutiliza su build y sus tests de otra ejecución (o de otra persona).
- Solo construir y probar **lo afectado** por el cambio.
- Registrar la **versión** (hash del commit) en el build: aparece en los errores, en el RUM y en un endpoint o meta de la app.

### Despliegue atómico en CDN
Una SPA o un sitio estático es un conjunto de archivos. Para que un despliegue sea **atómico**:
- Los archivos con **hash** en el nombre (`app.3f9a1c.js`) se suben **antes** y con `Cache-Control: public, max-age=31536000, immutable`.
- El **HTML** (que apunta a los archivos nuevos) se publica **al final** y con `no-cache` (revalidar siempre).
- **No borres** los archivos de versiones anteriores enseguida: los usuarios con la pestaña abierta los seguirán pidiendo. Mantén varias versiones o un periodo de gracia.
- Invalida en la CDN solo lo que no lleva hash (HTML, `manifest`, `robots.txt`).
Plataformas como Vercel, Netlify o Cloudflare Pages hacen esto por ti: cada despliegue es inmutable y "pasar a producción" es cambiar a qué despliegue apunta el dominio, por eso el rollback es instantáneo.

### Renderizado en servidor y edge
Con SSR, el despliegue incluye **código de servidor** (Node, funciones serverless o **edge**):
- **Serverless**: escala solo, pero cuidado con los arranques en frío y los límites de tiempo.
- **Edge** (funciones en los puntos de presencia de la CDN): latencia mínima cerca del usuario, pero entorno reducido (sin todas las APIs de Node) y lejos de la base de datos: una página en el edge que hace cinco consultas a una base en otro continente es **más lenta**. Pon cerca del usuario lo que no necesita datos (redirecciones, geolocalización, A/B, autenticación ligera) o usa datos replicados.
- Versiones de servidor y cliente deben ser **compatibles**: durante un despliegue gradual conviven.

### Versiones desfasadas (*version skew*)
El problema propio del frontend: el usuario cargó la versión 41 hace tres horas y ahora:
- Pide un **chunk** de la 41 que ya no existe → `ChunkLoadError`.
- Llama a una **API** que cambió en la 42.
- Envía una **Server Action** con un id de la versión anterior.
Mitigaciones:
- Conservar artefactos de versiones anteriores un tiempo.
- APIs **compatibles hacia atrás** (añadir campos, no quitar; versionar si hay que romper) con el patrón *expand and contract*: primero el servidor acepta lo viejo y lo nuevo, luego se migra el cliente, al final se retira lo viejo.
- Detectar versión nueva (cabecera o endpoint `/version`) y **pedir recargar** en un momento seguro (al navegar, no en medio de un formulario).
- Recargar automáticamente una vez ante un `ChunkLoadError`.
- Algunas plataformas ofrecen "protección contra version skew", que enruta a cada cliente a su versión del servidor.

### Entornos de preview
Cada PR con su URL y, si es posible, sus datos (base de datos efímera o datos de prueba). Sirven para revisión de diseño y producto, e2e contra la preview, enlaces en la descripción del PR y detectar fallos de build de producción antes del merge. Protégelas (no indexables, acceso restringido si exponen funcionalidades no lanzadas).

### Lanzar sin miedo
- **Feature flags** para separar desplegar de lanzar.
- **Canary**: un porcentaje pequeño recibe la versión nueva; se comparan errores, Web Vitals y métricas de negocio con la versión estable antes de seguir.
- **Rollback** en minutos y **probado** (si nunca lo has ensayado, no sabes si funciona).
- Migraciones de datos compatibles con la versión anterior y la nueva.
- **Changelog** y comunicación de cambios visibles.

### Métricas de entrega
Las métricas DORA ayudan a ver si el sistema mejora:
- **Frecuencia de despliegue**.
- **Tiempo de entrega** (de commit a producción).
- **Tasa de fallos** en cambios (despliegues que causan incidentes).
- **Tiempo de recuperación** tras un fallo.
Mejorar una a costa de otra (desplegar más y romper más) no es progreso.

### Errores comunes
- Recompilar para cada entorno (lo probado no es lo desplegado).
- Borrar los archivos viejos en cada despliegue y romper a quien tenía la pestaña abierta.
- HTML cacheado mucho tiempo en la CDN que apunta a archivos que ya no existen.
- Funciones edge que hablan con una base de datos lejana.
- Un rollback que nunca se ha probado.

### En resumen
**Construye una vez y despliega el mismo artefacto, con builds reproducibles y caché; publica estáticos con hash primero y HTML al final; conserva versiones anteriores y diseña APIs compatibles para el version skew; preview por PR; lanza con flags y canary; y que revertir sea un botón ensayado.**

## Subtemas relacionados (solo resumen; el cuerpo con leer_subtema)
- estrategia-de-calidad: Estrategia de calidad y testing a escala — Qué probar en cada capa, tests de contrato, regresión visual, tests inestables, cobertura con criterio y cómo hacer que la CI sea rápida y fiable. [secciones: Estrategia de calidad y testing a escala · Pensar en riesgo, no en cobertura · Tests de contrato · Regresión visual sin ruido · Tests inestables: una política · Que la CI sea rápida · Cobertura con criterio · Accesibilidad en la estrategia · Probar en producción (con cuidado) · Calidad es más que tests · Errores comunes · En resumen]

## Glosario usado
- API: Application Programming Interface. Contrato por el cual un programa expone funciones a otro.
- Latencia: Tiempo que tarda una petición en recibir respuesta.
- CI: Integración continua: cada cambio se construye y se prueba automáticamente en un servidor antes de integrarlo.
- PR: Pull request: propuesta de cambio de código que otros revisan y prueban antes de integrarla a la rama principal.
- Commit: Instantánea de cambios en Git con autor, fecha y mensaje.
- Inmutabilidad: No modificar un valor existente sino crear uno nuevo con los cambios; React depende de ello para detectar cambios.
- Node.js: Entorno que ejecuta JavaScript fuera del navegador; en frontend se usa para herramientas (servidor de desarrollo, build, tests).
- Staging: Zona intermedia de Git donde se prepara lo que entrará en el siguiente commit.
- Merge: Unir la historia de dos ramas, normalmente con un commit de unión que conserva lo ocurrido.
- Revalidación: Volver a pedir datos cacheados para comprobar si cambiaron, mostrando mientras tanto los anteriores.
- Test de extremo a extremo: Prueba que recorre un flujo completo en un navegador real (Playwright, Cypress).
- SPA: Aplicación que cambia de vista en el navegador sin recargar la página completa.
- CDN: Red de servidores repartidos geográficamente que sirve contenido desde el punto más cercano al usuario.
- Server Action: Función marcada para ejecutarse en el servidor que se puede llamar desde un formulario o el cliente.
- Chunk: Archivo JavaScript separado que genera el bundler, por ejemplo uno por ruta o por cada import() dinámico.
- Entorno de preview: Despliegue automático de cada PR con su propia URL para probarlo antes de integrarlo.
- SSR: Renderizado en el servidor: el HTML se genera en cada petición con los datos del momento.
- RUM: Medición del rendimiento y los errores en los navegadores de usuarios reales.
- Feature flag: Interruptor que activa o desactiva una funcionalidad en producción sin desplegar código.
- Despliegue gradual: Activar un cambio para un porcentaje creciente de usuarios vigilando métricas para revertir a tiempo.
- Monorepo: Un repositorio con varios paquetes o apps que comparten herramientas y permiten cambios atómicos entre ellos.
- Turborepo: Orquestadores de monorepo que ejecutan solo las tareas afectadas y cachean sus resultados local y remotamente.
- Presencia: Datos efímeros de colaboración (cursores, quién está, quién escribe) que no se guardan.
- Canary: Desplegar a un porcentaje pequeño y comparar sus métricas con la versión estable antes de ampliar.
- Version skew: Usuarios con una versión vieja del cliente hablando con un servidor o archivos de otra versión.
- Expand and contract: Cambiar una API en pasos compatibles: aceptar lo viejo y lo nuevo, migrar clientes y luego retirar lo viejo.
- Artefacto inmutable: Resultado de un build que no cambia y se despliega igual en todos los entornos.
- Edge: Código que se ejecuta en los puntos de presencia de la CDN, cerca del usuario, con un entorno reducido.
- Serverless: Funciones que la plataforma arranca y escala bajo demanda; pueden sufrir arranques en frío.
- DORA: Métricas de entrega de software: frecuencia de despliegue, tiempo de entrega, tasa de fallos en cambios y tiempo de recuperación.

## Preguntas sugeridas al alumno
- (por-que) ¿Por qué 'construir una vez y desplegar muchas' en lugar de recompilar para cada entorno?
- (aplicar) ¿En qué orden publicas los archivos de un despliegue estático y por qué?
- (que-pasa-si) ¿Qué pasa si mueves el renderizado al edge y cada página hace cinco consultas a una base de datos en otro continente?
- (por-que) Explica el patrón expand and contract para cambiar un campo de la API sin romper a usuarios con la versión vieja.
- (comparar) Compara las métricas DORA de frecuencia de despliegue y tasa de fallos en cambios.
- (error-comun) Error común: el rollback está documentado pero nunca se ha probado.

## Herramientas del curso en este subtema
- checklist: Checklist de lanzamiento seguro en frontend — Antes de abrir una funcionalidad importante a todos los usuarios.
