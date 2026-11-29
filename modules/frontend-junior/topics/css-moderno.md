---
title: "CSS moderno: variables, selectores y animación"
summary: Custom properties, nesting, :has() e :is(), propiedades lógicas, modo
  oscuro, transiciones y animaciones que respetan prefers-reduced-motion.
order: 8
section: css
status: done
requires:
  - cascada-y-especificidad
---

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
