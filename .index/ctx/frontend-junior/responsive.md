# Subtema: Diseño responsive [frontend-junior/responsive]
Mobile first, viewport, unidades relativas, clamp, media queries y container queries, y diseño intrínseco que se adapta sin breakpoints.

## Diseño responsive

Una web **responsive** se adapta al espacio disponible: móvil, tableta, escritorio, ventanas partidas, zoom al 200 % o letra grande. No es "hacer tres diseños": es diseñar **un sistema flexible** que se ajusta.

### La base imprescindible
```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```
Sin ella el móvil simula un escritorio de ~980 px y encoge todo. No bloquees el zoom (`user-scalable=no`): es un fallo de accesibilidad.

### Mobile first
Escribe los estilos base para la pantalla **pequeña** y añade complejidad con `min-width`:
```css
.galeria { display: grid; gap: 1rem; }
@media (min-width: 48rem) { .galeria { grid-template-columns: 1fr 1fr; } }
@media (min-width: 72rem) { .galeria { grid-template-columns: repeat(3, 1fr); } }
```
- El móvil, que suele tener peor red y CPU, recibe el CSS más sencillo.
- Te obliga a priorizar: ¿qué es lo esencial de esta pantalla?
- Pon los breakpoints **donde el diseño se rompe**, no en tamaños de dispositivos concretos.
- Usa `em`/`rem` en las media queries: respetan el zoom de texto.

### Unidades
| Unidad | Uso |
|---|---|
| **`rem`** | Tamaños de letra, espacios. Relativa a la letra raíz: si el usuario sube su tamaño de letra, todo escala. |
| `em` | Relativa a la letra del elemento: padding de botones que crece con su texto. |
| `%` | Relativa al contenedor. |
| `fr` | Fracciones de espacio libre en Grid. |
| `vw` / `vh` | Ventana. En móvil usa `dvh`/`svh` para evitar la barra del navegador. |
| `ch` | Ancho de un carácter: `max-width: 65ch` da líneas cómodas de leer. |
| `px` | Bordes finos, sombras. No para letra. |

### Tamaños fluidos con clamp()
```css
h1 { font-size: clamp(1.75rem, 1rem + 3vw, 3rem); }
.contenedor { width: min(100% - 2rem, 70rem); margin-inline: auto; }
```
`clamp(mínimo, preferido, máximo)` crece con la ventana pero con límites. Incluir `rem` en el valor preferido mantiene el zoom funcionando. `min()` y `max()` evitan muchas media queries.

### Diseño intrínseco: que el contenido decida
- `repeat(auto-fill, minmax(15rem, 1fr))` en Grid.
- `flex-wrap: wrap` con `flex: 1 1 15rem` en Flexbox: cada elemento quiere 15rem y salta de línea cuando no cabe.
Muchos layouts no necesitan **ninguna** media query.

### Container queries
Las **media queries** miran la **ventana**; las **container queries** miran el **contenedor** del componente:
```css
.zona-tarjeta { container-type: inline-size; }
@container (min-width: 30rem) {
  .tarjeta { display: grid; grid-template-columns: 10rem 1fr; }
}
```
La misma tarjeta se ve en columna en una barra lateral estrecha y en fila en el contenido principal. Es lo ideal para **componentes reutilizables**. También hay unidades de contenedor (`cqi`).

### Media queries de preferencias
- `prefers-color-scheme: dark` para el modo oscuro.
- `prefers-reduced-motion: reduce` para quitar animaciones grandes.
- `hover: hover` y `pointer: coarse` para distinguir ratón de dedo: no escondas acciones solo en `:hover`.
- `prefers-contrast: more`.

### Táctil
- Objetivos de toque de al menos **24×24 px** (WCAG 2.2, nivel AA), idealmente ~44 px.
- Nada de acciones solo con hover.
- `input` con `font-size` de al menos 16 px evita que iOS haga zoom al enfocarlo.

### Imágenes y tablas
- `img { max-width: 100%; height: auto; }` y `srcset`/`sizes` (ver el subtema de imágenes).
- Tablas anchas: envuélvelas en un contenedor con `overflow-x: auto` en vez de romper la página entera.

### Probar de verdad
- Modo dispositivo de DevTools para tamaños, pero también **zoom al 200 %** y texto grande del sistema.
- **Reflow** (WCAG 1.4.10): a 320 px CSS de ancho no debe haber scroll horizontal salvo en tablas, mapas o similares.
- Un **móvil real**: el modo dispositivo no simula CPU lenta ni el táctil.

### Errores comunes
- Diseñar solo para el iPhone del diseñador y el monitor de 27".
- Alturas fijas que rompen con texto más largo o más grande.
- Letra en `px` que ignora la preferencia del usuario.
- Ocultar contenido importante en móvil "porque no cabe".

### En resumen
**Viewport, mobile first, unidades relativas, `clamp()`, layouts intrínsecos y container queries para componentes.** Prueba con zoom y en un dispositivo real.

## Subtemas relacionados (solo resumen; el cuerpo con leer_subtema)
- flexbox-y-grid: Maquetación con Flexbox y Grid — Flexbox para una dimensión, Grid para dos; alinear, repartir espacio, flex-basis, fr, minmax, auto-fit y áreas sin hacks. [secciones: Maquetación con Flexbox y Grid · Flexbox: una fila o una columna · Grid: filas y columnas · Cuál usar · Ejemplo resuelto: tarjeta de producto · Accesibilidad: el orden visual · Errores comunes · En resumen]

## Glosario usado
- Flexbox: Modelo de maquetación de CSS para distribuir elementos en una dimensión (fila o columna).
- Grid: Modelo de maquetación de CSS en dos dimensiones (filas y columnas) con plantillas y la unidad fr.
- Media query: Regla CSS que aplica estilos según características de la ventana o del dispositivo (ancho, tema, movimiento).
- Container query: Regla CSS que aplica estilos según el tamaño del contenedor del componente, no de la ventana.
- Mobile first: Escribir primero los estilos para pantallas pequeñas y añadir con min-width los de pantallas grandes.
- Viewport: Área visible de la página en el navegador; la meta viewport controla cómo se escala en móviles.
- WCAG: Pautas de Accesibilidad para el Contenido Web del W3C; el nivel AA es el exigido habitualmente.
- clamp(): Función CSS clamp(mínimo, preferido, máximo): un valor que crece con la ventana pero sin salirse de los límites.
- Diseño intrínseco: Layout que se adapta según el contenido y el espacio (auto-fill, wrap, minmax) sin depender de breakpoints fijos.
- DevTools: Herramientas del navegador (F12) para inspeccionar el DOM y el CSS, la consola, la red, depurar y medir rendimiento.
- Breakpoint: Marca que pausa la ejecución en una línea para ver variables y avanzar paso a paso; también condicional o por evento.
- Componente: Pieza reutilizable de interfaz; en React, una función que recibe props y devuelve lo que se pinta.

## Preguntas sugeridas al alumno
- (que-pasa-si) ¿Qué pasa si olvidas la meta viewport?
- (por-que) ¿Por qué mobile first produce CSS más simple?
- (comparar) Compara media queries y container queries.
- (por-que) ¿Por qué usar rem en vez de px para la letra?
- (aplicar) Optimiza una foto de cabecera para móvil y escritorio.
- (error-comun) Error común: probar solo con el modo dispositivo del navegador.
- (por-que) ¿Por qué incluir rem en el valor central de clamp() para el tamaño de letra?
- (aplicar) ¿Qué comprueba el criterio de reflow (1.4.10) y cómo lo pruebas?
