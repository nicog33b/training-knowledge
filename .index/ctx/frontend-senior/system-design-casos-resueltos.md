# Subtema: System design: casos resueltos [frontend-senior/system-design-casos-resueltos]
Tres diseños completos paso a paso: autocompletar, feed infinito y editor colaborativo, con sus compromisos y lo que preguntaría un entrevistador.

## System design: casos resueltos

Tres diseños completos aplicando el marco del subtema anterior. Úsalos como **ejemplos resueltos**: lee uno, cierra la página e intenta reproducirlo; después compara qué te faltó. Las decisiones importan menos que **el porqué** de cada una.

### Caso 1: autocompletar de búsqueda
**Requisitos.** Sugerencias mientras se escribe en un buscador de productos; resultados en menos de ~100 ms percibidos; teclado y lector de pantalla; móvil y escritorio; búsquedas recientes. Fuera de alcance: la página de resultados completa.

**Arquitectura.** Componente `Autocompletar` (cliente) con: input, lista de sugerencias, caché en memoria, capa de API. Se monta en la cabecera de todas las páginas (SSR del input para que se vea al instante; la lógica se hidrata).

**Datos.** Caché `Map<término normalizado, Sugerencia[]>` con límite (LRU, ~100 entradas) y caducidad corta; búsquedas recientes en `localStorage` (con try/catch). `Sugerencia = { id, texto, tipo: 'producto' | 'categoria', url, imagen? }`.

**API.** `GET /api/sugerencias?q=tecl&limit=8` → `{ q, sugerencias }`. Respuesta cacheable en CDN por término (igual para todos) con `max-age` corto. El servidor devuelve el `q` para descartar respuestas que no corresponden.

**Optimizaciones y profundización.**
- **Debounce** ~150–250 ms y mínimo 2 caracteres.
- **Cancelar** la petición anterior con `AbortController` y descartar respuestas cuyo `q` no sea el actual (condición de carrera).
- **Caché** del cliente: al borrar letras, las sugerencias previas aparecen al instante.
- **Precarga** de las top-búsquedas al enfocar el input.
- **Accesibilidad**: patrón **combobox** de la APG: `role="combobox"`, `aria-expanded`, `aria-controls` a un `listbox`, `aria-activedescendant` en la opción resaltada; flechas, Enter, Escape; región live "8 sugerencias"; resaltado de coincidencias con `<mark>` y no solo con color.
- **Seguridad**: el resaltado se construye con texto, nunca insertando HTML de la API.
- **Fallos**: si la API falla, sin sugerencias y sin bloquear la búsqueda normal (el formulario sigue enviando).
- **Métricas**: latencia p75 hasta mostrar sugerencias, tasa de clic en sugerencias, búsquedas sin resultados.
**Lo que preguntaría el entrevistador**: "¿y con 10.000 consultas por segundo?" → caché en CDN por término, límite de tasa, sugerencias populares precalculadas. "¿Por qué no un trie en el cliente?" → viable si el catálogo es pequeño y estable (descargarlo una vez); con millones de productos y personalización, servidor.

### Caso 2: feed infinito (red social)
**Requisitos.** Publicaciones con texto, imágenes y reacciones; scroll infinito; nuevas publicaciones sin recargar; móvil de gama media; accesible; reacción instantánea. Fuera de alcance: crear publicaciones con editor rico.

**Arquitectura.** SSR/streaming de la primera página del feed (LCP rápido, el contenido aparece sin esperar al JS); hidratación de las tarjetas interactivas; páginas siguientes en el cliente.

**Datos.** Normalizado: `posts` por id, `usuarios` por id; el feed es una lista de ids por páginas. Reacciones con actualización **optimista**.

**API.**
- `GET /api/feed?cursor=…&limit=20` → `{ items, siguienteCursor }`. **Cursor**, porque llegan publicaciones nuevas constantemente (con offset se repetirían o saltarían).
- `POST /api/posts/:id/reacciones` con **clave de idempotencia** (el doble toque no duplica).
- **SSE** `/api/feed/eventos` que avisa "hay N publicaciones nuevas" (no empuja el contenido completo).

**Optimizaciones y profundización.**
- **Virtualización** cuando la lista supera unos cientos de elementos, con alturas variables medidas; o, más simple, limitar a las últimas N páginas en el DOM.
- `IntersectionObserver` sobre un centinela para pedir la siguiente página **antes** de llegar al final.
- Imágenes con `srcset`, dimensiones reservadas (**CLS**), lazy fuera de pantalla y prioridad alta en la primera.
- Las nuevas publicaciones **no se insertan arriba** mientras el usuario lee (saltaría el contenido): botón "Ver 5 publicaciones nuevas" que al pulsarlo las inserta y lleva el foco al principio.
- Reacción optimista: cambio inmediato, reversión y aviso si falla.
- **Accesibilidad**: cada publicación es un `article` con encabezado; patrón *feed* de la APG (`role="feed"`, `aria-setsize` desconocido = -1, `aria-busy` mientras carga); un enlace "saltar el feed" para llegar al pie; el contenido nuevo se anuncia sin mover el foco.
- **Seguridad**: texto de usuarios siempre escapado; enlaces con validación de esquema y `rel="noopener noreferrer ugc"`.
- **Fallos**: error al cargar más → mensaje con "Reintentar" en el sitio del centinela; sin red → mostrar lo cacheado y el estado "Sin conexión".
- **Restaurar el scroll** al volver desde el detalle de una publicación (caché de páginas + posición).
- **Métricas**: INP de las reacciones, LCP de la primera página, tiempo hasta la siguiente página, errores de carga.

### Caso 3: editor de documentos colaborativo
**Requisitos.** Varias personas editan el mismo documento a la vez; cursores de los demás; funciona con mala red y sin conexión un rato; historial; accesible con teclado y lector. Fuera de alcance: comentarios y permisos avanzados.

**Arquitectura.** Página tras login, muy interactiva → **CSR** (o SSR solo del armazón). Editor basado en un framework de edición estructurada (ProseMirror, Lexical, Tiptap) en lugar de `contenteditable` a mano. Modelo de datos del documento como **CRDT** (Yjs o Automerge) sincronizado por **WebSocket**.

**Datos.**
- Documento: CRDT con el contenido; cada cliente tiene su réplica en memoria y en **IndexedDB** (para offline y carga rápida).
- **Presencia** (cursores, quién está): datos efímeros por un canal aparte, sin persistir.
- Historial: instantáneas periódicas en el servidor.

**API.**
- WebSocket `/colab/:docId`: autenticación al conectar, **autorización** por documento, mensajes de actualización del CRDT y de presencia.
- REST para metadatos (título, permisos, historial) y exportación.

**Por qué CRDT.** Las ediciones concurrentes se **fusionan siempre** sin conflictos y todas las réplicas convergen, también tras trabajar sin conexión. La alternativa clásica, **OT** (transformación operacional), necesita un servidor central que ordene las operaciones; funciona, pero el offline es más difícil. Coste del CRDT: metadatos que crecen (hay que compactar) y menos control sobre la "intención" en conflictos raros.

**Optimizaciones y profundización.**
- **Reconexión** con backoff y jitter; al reconectar, intercambio del estado de cada réplica (vectores de estado) para enviar solo lo que falta.
- Agrupar actualizaciones (cada ~50 ms) para no enviar un mensaje por tecla.
- **Rendimiento**: documentos grandes con renderizado incremental; no re-renderizar el documento entero por cada cursor remoto.
- **Accesibilidad**: el área de edición con `role="textbox"` `aria-multiline` y nombre; atajos documentados que no choquen con los del lector; anunciar con moderación quién entra o sale; los cursores remotos con nombre, no solo color.
- **Seguridad**: pegar desde fuera pasa por el esquema del editor (no se insertan scripts); exportar a HTML saneado.
- **Fallos**: indicador claro de "Guardado", "Sin conexión, los cambios se guardarán" y "Sincronizando"; nunca perder una edición local.
- **Métricas**: latencia de propagación entre clientes, tasa de desconexiones, tamaño de documentos, errores de sincronización.
**Lo que preguntaría el entrevistador**: "¿Cómo implementas deshacer?" → deshacer **local** por usuario (solo tus cambios), no global. "¿Y con 200 personas en el mismo documento?" → muestreo de presencia, servidor de sincronización escalado por documento, modo solo lectura para la mayoría.

### Qué tienen en común
1. Empezar por **requisitos y escala**.
2. Elegir el **renderizado** según el tipo de página.
3. Datos con **identidad** (normalizados o CRDT) y caché con una política clara.
4. API pensada para el caso: **cursor**, **idempotencia**, el canal de tiempo real **más simple** que sirva.
5. **Accesibilidad**, **seguridad**, **fallos** y **métricas** siempre, no como extra.

### En resumen
**Autocompletar = debounce + cancelación + caché + combobox accesible. Feed = SSR de la primera página + cursor + virtualización + nuevas publicaciones sin saltos. Editor colaborativo = CRDT + WebSocket + IndexedDB + presencia efímera.** En todos, el valor está en justificar cada compromiso.

## Subtemas relacionados (solo resumen; el cuerpo con leer_subtema)
- system-design-frontend: System design de frontend — Cómo abordar el diseño de un sistema frontend (feed, autocompletar, editor): requisitos, modelo de datos, API, estado, rendimiento, accesibilidad y fallos. [secciones: System design de frontend · Un marco para cualquier problema (método RADIO ampliado) · Normalizar el estado · Cómo comunicarlo · Lo que suele faltar (y se nota) · Errores comunes · En resumen]

## Glosario usado
- API: Application Programming Interface. Contrato por el cual un programa expone funciones a otro.
- Latencia: Tiempo que tarda una petición en recibir respuesta.
- Lector de pantalla: Software que lee en voz alta (o en braille) la interfaz usando el árbol de accesibilidad: NVDA, JAWS, VoiceOver, TalkBack.
- DOM: Árbol de objetos que representa la página y que JavaScript puede leer y modificar.
- Debounce: Esperar a que pare una ráfaga de eventos (p. ej. teclear) antes de ejecutar la acción.
- Conflicto: Situación en la que dos ramas cambian las mismas líneas y Git necesita que una persona decida el resultado.
- Foco: Indicador del elemento que recibe la entrada del teclado; debe verse siempre.
- Condición de carrera: Fallo que depende del orden en que terminan operaciones concurrentes, como una respuesta vieja que pisa a una nueva.
- Idempotente: Operación que, repetida, deja el mismo resultado que hecha una vez (GET, PUT, DELETE); POST normalmente no lo es.
- Backoff: Esperar cada vez más entre reintentos (1 s, 2 s, 4 s…) para no saturar un servicio que está fallando.
- IndexedDB: Base de datos asíncrona del navegador, con índices y transacciones, para mucho volumen o uso sin conexión.
- Componente: Pieza reutilizable de interfaz; en React, una función que recibe props y devuelve lo que se pinta.
- INP: Latencia de las interacciones hasta el siguiente pintado durante toda la visita; bueno ≤ 200 ms. Sustituyó a FID en 2024.
- LCP: Tiempo hasta que se pinta el elemento más grande visible; bueno ≤ 2,5 s.
- CLS: Medida de cuánto se mueve el contenido de forma inesperada; bueno ≤ 0,1.
- Región live: Zona cuyo cambio de contenido anuncia el lector de pantalla sin mover el foco.
- Re-render: Volver a ejecutar un componente para obtener la nueva descripción de la UI tras un cambio.
- Actualización optimista: Mostrar el resultado de una acción antes de que el servidor confirme, revirtiendo si falla.
- Percentil 75: Valor por debajo del cual está el 75 % de las mediciones; umbral usado en Core Web Vitals.
- APG: Guía del W3C con patrones accesibles (diálogo, pestañas, combobox) y su comportamiento de teclado.
- Paginación por cursor: Paginar con un marcador del último elemento visto en lugar de un número de página; estable ante inserciones.
- Virtualización: Renderizar solo los elementos visibles de una lista larga para ahorrar DOM y trabajo.
- SSE: Canal HTTP en el que el servidor envía eventos al cliente de forma continua (una sola dirección).
- WebSocket: Conexión persistente y bidireccional entre navegador y servidor para tiempo real.
- Hidratación: Ejecutar en el navegador los componentes de un HTML renderizado en servidor para conectarles eventos y estado.
- CDN: Red de servidores repartidos geográficamente que sirve contenido desde el punto más cercano al usuario.
- REST: Estilo de API organizado en recursos con URLs y métodos HTTP (GET, POST, PATCH, DELETE).
- Paginación por offset: Paginar con número de página o desplazamiento; permite saltar de página pero repite o salta elementos si los datos cambian.
- Combobox: Input con una lista de opciones desplegable que se recorre con flechas; patrón difícil, mejor de una librería probada.
- CSR: Renderizado en el cliente: el servidor envía un HTML casi vacío y JavaScript construye la página en el navegador.
- SSR: Renderizado en el servidor: el HTML se genera en cada petición con los datos del momento.
- Normalizar: Guardar entidades una sola vez por id y referenciarlas, en lugar de duplicarlas anidadas.
- CRDT: Estructuras de datos replicadas que se fusionan siempre sin conflictos y convergen en todas las réplicas (Yjs, Automerge).
- Transformación operacional: Técnica de edición colaborativa en la que un servidor central ordena y transforma operaciones concurrentes.
- Presencia: Datos efímeros de colaboración (cursores, quién está, quién escribe) que no se guardan.
- Jitter: Componente aleatorio en la espera entre reintentos para que muchos clientes no reconecten a la vez.
- LRU: Política de caché que descarta primero lo usado hace más tiempo (least recently used).

## Preguntas sugeridas al alumno
- (por-que) En el autocompletar, ¿por qué el servidor devuelve el q que recibió?
- (por-que) ¿Por qué en el feed las publicaciones nuevas no se insertan arriba automáticamente?
- (comparar) Compara CRDT y transformación operacional para el editor colaborativo.
- (que-pasa-si) ¿Qué pasa si el feed usa paginación por offset mientras llegan publicaciones nuevas?
- (aplicar) ¿Cómo implementarías deshacer en el editor colaborativo?
- (error-comun) ¿Qué tienen en común los tres diseños resueltos que suele faltar en una respuesta floja?

## Herramientas del curso en este subtema
- decision: ¿Qué técnica de tiempo real necesito? — Asistente para elegir la opción más simple entre revalidar, polling, SSE, WebSocket y CRDT.
- checklist: Checklist de system design frontend — Lo que una respuesta completa de system design debe cubrir, en orden.
