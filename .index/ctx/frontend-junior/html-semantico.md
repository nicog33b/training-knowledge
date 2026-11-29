# Subtema: HTML semántico [frontend-junior/html-semantico]
Elegir el elemento por su significado (header, nav, main, button, label…): accesibilidad, SEO y comportamiento gratis del navegador.

## HTML semántico

**HTML semántico** es elegir cada elemento por **lo que significa**, no por cómo se ve. El aspecto lo pone CSS; el significado le dice al navegador, a los buscadores y a las tecnologías de apoyo **qué es cada cosa**.

### Por qué importa
- **Accesibilidad**: un lector de pantalla anuncia "botón", "enlace", "navegación", "encabezado de nivel 2" porque lee el **árbol de accesibilidad**, que el navegador construye a partir de tus elementos. Un `<div>` no dice nada.
- **Comportamiento gratis**: `<button>` recibe foco con Tab, se activa con Enter y Espacio y envía formularios. Un `<div onclick>` no hace nada de eso: tendrías que reimplementarlo (y casi siempre se olvida algo).
- **SEO**: los buscadores entienden mejor títulos, artículos y enlaces reales.
- **Mantenimiento**: `<nav>` se entiende al leer el código; `<div class="wrapper-3">` no.

### La estructura de una página
```html
<body>
  <header>
    <a href="/" aria-label="Inicio">Logo</a>
    <nav aria-label="Principal">
      <ul><li><a href="/cursos">Cursos</a></li></ul>
    </nav>
  </header>
  <main>
    <h1>Cursos de frontend</h1>
    <article>
      <h2>HTML semántico</h2>
      <p>…</p>
    </article>
  </main>
  <footer>…</footer>
</body>
```
Los **landmarks** (`header`, `nav`, `main`, `aside`, `footer`, `form` con nombre, `section` con nombre) permiten saltar de región en región con el lector de pantalla. Debe haber **un solo `<main>`** por página.

### Encabezados: el índice de la página
- Un `<h1>` que describe la página y luego `h2`, `h3`… **sin saltar niveles** (de `h2` a `h4`).
- Elige el nivel por la **jerarquía**, no por el tamaño: si quieres un `h2` pequeño, cámbialo con CSS.
- Muchos usuarios de lector de pantalla navegan la página saltando de encabezado en encabezado: es su índice.

### Enlace o botón
| Usa | Cuando |
|---|---|
| `<a href>` | **Navega** a otra URL (otra página, otra sección, descarga). Se puede abrir en otra pestaña. |
| `<button>` | **Hace algo** en la página: abrir un menú, enviar, borrar, mostrar más. |

Un enlace sin `href` o con `href="#"` y un `onclick` es un botón mal hecho. En un formulario, `<button>` es `type="submit"` por defecto: pon `type="button"` si no debe enviar.

### Elementos que conviene conocer
- `article` (contenido que tiene sentido por sí solo: una entrada, una tarjeta de producto), `section` (agrupa contenido con su propio encabezado), `aside` (contenido relacionado, no esencial).
- `figure` + `figcaption` para imágenes o código con pie.
- `ul`/`ol` para listas: el lector anuncia "lista, 5 elementos".
- `table` con `th` y `scope` para **datos tabulares**, nunca para maquetar.
- `time datetime="2026-11-29"`, `abbr`, `strong` (importancia) frente a `b` (solo estilo), `em` (énfasis).
- `details` + `summary`: un desplegable accesible sin JavaScript.
- `dialog`: una ventana modal nativa con `showModal()`, que gestiona el foco y la tecla Escape.

### ARIA: la primera regla es no usarlo
**ARIA** añade semántica cuando HTML no alcanza (pestañas, combobox). Pero la regla número uno de ARIA es: **si existe un elemento nativo, úsalo**. `role="button"` en un `div` solo cambia lo que se anuncia; no añade foco ni teclado. Un ARIA mal puesto es peor que ninguno.

### Errores comunes
- "Div soup": todo `div` y `span`, con clics en elementos que no se pueden enfocar.
- Usar encabezados para hacer texto grande, o `<br>` para separar bloques.
- Imágenes que son enlaces sin texto alternativo: el lector dice solo "enlace".
- Placeholder en lugar de `label`.

### En resumen
Pregúntate siempre **"¿qué es esto?"** antes de "¿cómo se ve?". Si es navegación, `nav`; si hace algo, `button`; si lleva a otro sitio, `a`. El navegador te regala accesibilidad, teclado y SEO a cambio de elegir bien.

## Glosario usado
- HTML semántico: Usar cada elemento HTML por su significado (nav, main, button, label…) y no solo por su aspecto.
- Landmark: Región principal de la página (header, nav, main, aside, footer) por la que se puede navegar con lector de pantalla.
- Lector de pantalla: Software que lee en voz alta (o en braille) la interfaz usando el árbol de accesibilidad: NVDA, JAWS, VoiceOver, TalkBack.
- Árbol de accesibilidad: Versión del DOM que el navegador expone a tecnologías de apoyo: rol, nombre y estado de cada elemento.
- ARIA: Atributos (role, aria-label, aria-expanded…) que añaden semántica cuando HTML no alcanza; mal usados empeoran la accesibilidad.
- Foco: Indicador del elemento que recibe la entrada del teclado; debe verse siempre.
- SEO: Optimización para buscadores: que las páginas se entiendan e indexen bien.

## Preguntas sugeridas al alumno
- (por-que) ¿Por qué un div con onclick no es un buen botón?
- (comparar) Compara un enlace y un botón.
- (que-pasa-si) ¿Qué pasa si saltas de h1 a h4 porque el h4 «se ve del tamaño correcto»?
- (aplicar) Escribe el alt para el logo de la empresa que enlaza al inicio.
- (por-que) ¿Por qué cada input necesita una label asociada?
- (error-comun) Error común: usar div y span para todo y arreglarlo luego con ARIA.
- (por-que) ¿Por qué no basta con poner role="button" en un div para que sea accesible?
- (error-comun) Te piden un título pequeño en una barra lateral. ¿Usas un h5 porque se ve más pequeño?

## Herramientas del curso en este subtema
- checklist: Checklist antes de pedir revisión de tu PR — Lo que un buen junior revisa en su propio cambio antes de pedir a otros que lo miren.
