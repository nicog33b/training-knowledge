# Subtema: CSS moderno: variables, selectores y animación [frontend-junior/css-moderno]
Custom properties, nesting, :has() e :is(), propiedades lógicas, modo oscuro, transiciones y animaciones que respetan prefers-reduced-motion.

## CSS moderno: variables, selectores y animación

CSS ha cambiado mucho: hoy hace de forma nativa lo que antes pedía preprocesadores (Sass) o JavaScript. Conocer estas piezas te ahorra código y dependencias.

### Custom properties (variables CSS)
```css
:root {
  --color-texto: #1a1a1a;
  --color-fondo: #ffffff;
  --espacio: 1rem;
  --radio: .5rem;
}
.tarjeta { padding: var(--espacio); border-radius: var(--radio); color: var(--color-texto); }
.tarjeta.compacta { --espacio: .5rem; }   /* se redefine solo aquí */
```
- **Se heredan** y se pueden cambiar en cualquier punto del árbol, incluso desde JavaScript (`el.style.setProperty('--x', '10px')`).
- Valor por defecto: `var(--acento, royalblue)`.
- Son la base de los **temas** (claro/oscuro) y de los **tokens de diseño**.
- A diferencia de las variables de Sass, existen **en tiempo de ejecución**.

### Modo oscuro
```css
:root { color-scheme: light dark; --fondo: #fff; --texto: #111; }
@media (prefers-color-scheme: dark) { :root { --fondo: #111; --texto: #eee; } }
body { background: var(--fondo); color: var(--texto); }
```
`color-scheme` hace que los controles nativos (scrollbars, inputs) también cambien. La función `light-dark(#fff, #111)` lo simplifica más. Revisa el **contraste** en los dos temas.

### Nesting nativo
```css
.tarjeta {
  padding: 1rem;
  & h2 { font-size: 1.25rem; }
  &:hover { box-shadow: 0 2px 8px rgb(0 0 0 / .2); }
  @media (min-width: 48rem) { padding: 2rem; }
}
```
Útil, pero **no anides más de dos niveles**: cada nivel sube la especificidad y acopla el CSS a la estructura del HTML.

### Selectores que cambian el juego
- **`:has()`**, el "selector padre": `.tarjeta:has(img)` estiliza la tarjeta si contiene imagen; `form:has(:user-invalid)` marca el formulario con errores; `label:has(input:checked)`.
- **`:is()`** agrupa: `:is(h1, h2, h3) a { … }`. **`:where()`** igual pero con especificidad cero.
- **`:focus-visible`**: muestra el anillo de foco cuando se navega con teclado, no al hacer clic con el ratón. Úsalo en lugar de quitar el `outline`.
- `:user-invalid`, `:placeholder-shown`, `:checked`, `:disabled`, `:nth-child(2n)`.

### Propiedades lógicas
En vez de `left/right/top/bottom` piensa en **inicio y fin** del texto:
- `margin-inline` (izquierda/derecha en español), `margin-block` (arriba/abajo).
- `padding-inline-start`, `inset-inline-end`, `border-block-end`.
En un idioma de derecha a izquierda (árabe, hebreo) se invierten solas. Hacen el CSS más corto: `margin-inline: auto` centra.

### Otras piezas útiles
- `aspect-ratio: 16 / 9` para cajas proporcionales.
- `object-fit: cover` para que una imagen llene su caja sin deformarse.
- `scroll-margin-top` para que un ancla no quede tapada por una cabecera fija; `scroll-behavior: smooth` (respetando reduced motion).
- `accent-color` para colorear checkboxes y radios nativos.
- `text-wrap: balance` en títulos y `text-wrap: pretty` en párrafos.
- `position: sticky` para cabeceras que se quedan pegadas al hacer scroll.

### Transiciones y animaciones
```css
.boton { transition: background-color .2s ease, transform .2s ease; }
.boton:hover { transform: translateY(-2px); }

@keyframes aparecer { from { opacity: 0; transform: translateY(8px); } to { opacity: 1; transform: none; } }
.aviso { animation: aparecer .3s ease-out; }
```
- Anima **`transform` y `opacity`**: solo afectan a la composición, son fluidas. Animar `width`, `top` o `height` provoca layout en cada fotograma.
- Duraciones cortas (150–300 ms) para microinteracciones.
- No uses `transition: all`: animas cosas que no querías y cuesta más.

### Respetar prefers-reduced-motion
Hay personas a las que el movimiento grande provoca mareo (trastornos vestibulares). WCAG pide poder desactivar animaciones de movimiento activadas por interacción:
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: .01ms !important;
    transition-duration: .01ms !important;
    scroll-behavior: auto !important;
  }
}
```
Mejor aún: añade el movimiento solo dentro de `@media (prefers-reduced-motion: no-preference)`. Un fundido suave suele ser aceptable; un parallax o un zoom grande, no.

### Cómo saber si puedes usarlo
Comprueba el soporte en navegadores (MDN, "Baseline", caniuse) antes de depender de una función nueva. Con **`@supports`** aplicas algo solo donde existe:
```css
@supports (container-type: inline-size) { … }
```
Y diseña con **mejora progresiva**: la página funciona sin la función nueva y se ve mejor con ella.

### Errores comunes
- Quitar `outline` sin dar otro indicador de foco.
- Animar propiedades de layout.
- Anidar cinco niveles con nesting.
- Usar una función nueva sin comprobar soporte ni tener respaldo.

### En resumen
**Variables para temas y consistencia, `:has()` y `:focus-visible` para menos JavaScript, propiedades lógicas para cualquier idioma, y animaciones de `transform`/`opacity` que respetan `prefers-reduced-motion`.**

## Subtemas relacionados (solo resumen; el cuerpo con leer_subtema)
- cascada-y-especificidad: La cascada, la especificidad y el box model — Por qué un estilo gana a otro (origen, capas, especificidad, orden), herencia, box-sizing, márgenes que colapsan y cómo evitar guerras de !important. [secciones: La cascada, la especificidad y el box model · Quién gana, en orden · Calcular la especificidad · Mantenerla baja y plana · Capas de cascada: orden explícito · Herencia · El box model · Desbordamiento · Depurar · Errores comunes · En resumen]

## Glosario usado
- Especificidad: Peso de un selector CSS (ids, clases/atributos/pseudoclases, elementos) que decide qué regla gana a igual origen y capa.
- WCAG: Pautas de Accesibilidad para el Contenido Web del W3C; el nivel AA es el exigido habitualmente.
- Contraste: Diferencia de luminancia entre texto y fondo; WCAG AA pide 4,5:1 en texto normal y 3:1 en grande.
- Foco: Indicador del elemento que recibe la entrada del teclado; debe verse siempre.
- Custom property: Variable de CSS (--nombre) que existe en tiempo de ejecución, se hereda y se lee con var().
- :has(): Pseudoclase que selecciona un elemento si contiene (o va seguido de) algo que cumple el selector interior.
- Propiedad lógica: Propiedad CSS que usa inicio/fin del texto (margin-inline, padding-block) en vez de izquierda/derecha; se adapta a idiomas RTL.
- prefers-reduced-motion: Media query que indica que la persona pidió en su sistema reducir animaciones; hay que quitar el movimiento grande.
- Mejora progresiva: Construir primero lo que funciona en todas partes y añadir mejoras donde el navegador las soporta.

## Preguntas sugeridas al alumno
- (comparar) ¿Qué ventaja tienen las custom properties sobre las variables de Sass para hacer un modo oscuro?
- (que-pasa-si) ¿Qué pasa si quitas el outline de los botones y no añades nada?
- (aplicar) Escribe un selector que marque una tarjeta que contiene un checkbox marcado.
- (error-comun) ¿Por qué no se recomienda transition: all?
- (aplicar) ¿Cómo respetas prefers-reduced-motion sin romper la interfaz?
- (por-que) ¿Por qué margin-inline es mejor que margin-left y margin-right?

## Simulaciones del subtema
- clasificar: ¿Barato o caro de animar?

## Herramientas del curso en este subtema
- calculadora: Calculadora de contraste (luminancia aproximada) — Introduce la luminancia relativa aproximada de texto y fondo (0 = negro, 100 = blanco) y comprueba los mínimos de WCAG.
