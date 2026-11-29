# Subtema: System design de frontend [frontend-senior/system-design-frontend]
Cómo abordar el diseño de un sistema frontend (feed, autocompletar, editor): requisitos, modelo de datos, API, estado, rendimiento, accesibilidad y fallos.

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

## Glosario usado
- API: Application Programming Interface. Contrato por el cual un programa expone funciones a otro.
- XSS: Ataque que inyecta código en una página (p. ej. vía innerHTML con datos del usuario) para ejecutarlo en el navegador de otros.
- Debounce: Esperar a que pare una ráfaga de eventos (p. ej. teclear) antes de ejecutar la acción.
- Conflicto: Situación en la que dos ramas cambian las mismas líneas y Git necesita que una persona decida el resultado.
- Foco: Indicador del elemento que recibe la entrada del teclado; debe verse siempre.
- SEO: Optimización para buscadores: que las páginas se entiendan e indexen bien.
- Idempotente: Operación que, repetida, deja el mismo resultado que hecha una vez (GET, PUT, DELETE); POST normalmente no lo es.
- Componente: Pieza reutilizable de interfaz; en React, una función que recibe props y devuelve lo que se pinta.
- Región live: Zona cuyo cambio de contenido anuncia el lector de pantalla sin mover el foco.
- Datos del servidor: Copia en caché de datos que viven en el servidor: necesita revalidación, invalidación y deduplicación.
- Code splitting: Dividir el JavaScript en partes que se cargan cuando se necesitan (por ruta o con import dinámico).
- APG: Guía del W3C con patrones accesibles (diálogo, pestañas, combobox) y su comportamiento de teclado.
- Paginación por cursor: Paginar con un marcador del último elemento visto en lugar de un número de página; estable ante inserciones.
- Virtualización: Renderizar solo los elementos visibles de una lista larga para ahorrar DOM y trabajo.
- SSE: Canal HTTP en el que el servidor envía eventos al cliente de forma continua (una sola dirección).
- WebSocket: Conexión persistente y bidireccional entre navegador y servidor para tiempo real.
- CDN: Red de servidores repartidos geográficamente que sirve contenido desde el punto más cercano al usuario.
- TanStack Query: Librería de caché de datos del servidor con claves de consulta, revalidación, reintentos, mutaciones e invalidación.
- Mutación: Operación que cambia datos en el servidor (crear, editar, borrar), seguida de invalidar o actualizar la caché.
- REST: Estilo de API organizado en recursos con URLs y métodos HTTP (GET, POST, PATCH, DELETE).
- Polling: Volver a pedir datos cada cierto tiempo para detectar cambios; simple, pero gasta peticiones.
- Combobox: Input con una lista de opciones desplegable que se recorre con flechas; patrón difícil, mejor de una librería probada.
- i18n: Preparar una app para cualquier idioma y región (textos, formatos, dirección); l10n es adaptarla a uno concreto.
- CSR: Renderizado en el cliente: el servidor envía un HTML casi vacío y JavaScript construye la página en el navegador.
- SSR: Renderizado en el servidor: el HTML se genera en cada petición con los datos del momento.
- SSG: Generar el HTML de las páginas al construir el sitio y servirlo estático desde CDN.
- Normalizar: Guardar entidades una sola vez por id y referenciarlas, en lugar de duplicarlas anidadas.

## Preguntas sugeridas al alumno
- (por-que) ¿Por qué empezar un system design preguntando requisitos?
- (comparar) Compara paginación por offset y por cursor para un feed.
- (aplicar) Diseña un autocompletar accesible y eficiente.
- (que-pasa-si) ¿Qué pasa si renderizas 10.000 elementos en un feed sin virtualizar?
- (por-que) ¿Por qué normalizar los datos en el cliente?
- (error-comun) Error común: saltar directo a elegir el framework en una entrevista de system design.
- (por-que) ¿Por qué normalizar por id los datos de un feed en el cliente?
- (aplicar) En una entrevista te piden diseñar un chat. ¿Qué preguntas haces antes de dibujar nada?

## Herramientas del curso en este subtema
- decision: ¿Qué estrategia de renderizado para esta página? — Asistente para elegir CSR, SSR, SSG/ISR o islas según SEO, frescura, personalización e interactividad.
- checklist: Checklist de system design frontend — Lo que una respuesta completa de system design debe cubrir, en orden.
