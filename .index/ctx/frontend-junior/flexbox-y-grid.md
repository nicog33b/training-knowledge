# Subtema: Maquetación con Flexbox y Grid [frontend-junior/flexbox-y-grid]
Flexbox para una dimensión, Grid para dos; alinear, repartir espacio, flex-basis, fr, minmax, auto-fit y áreas sin hacks.

## Maquetación con Flexbox y Grid

Hoy no hace falta ningún truco (floats, tablas, `position` absoluto) para maquetar. **Flexbox** reparte elementos en **una dimensión**; **Grid**, en **dos**. Se combinan constantemente.

### Flexbox: una fila o una columna
```css
.barra { display: flex; align-items: center; gap: 1rem; }
.barra .buscar { flex: 1; }   /* ocupa el espacio que sobra */
```
En el **contenedor**:
- `flex-direction`: `row` (por defecto) o `column`. Define el **eje principal**.
- `justify-content`: reparto en el eje principal (`start`, `center`, `space-between`, `space-around`).
- `align-items`: alineación en el **eje transversal** (`stretch` por defecto, `center`, `start`, `baseline`).
- `flex-wrap: wrap`: permite saltar de línea cuando no cabe.
- **`gap`**: espacio entre hijos, sin márgenes negativos ni "último hijo sin margen".

En cada **hijo**, `flex: <grow> <shrink> <basis>`:
- `flex-basis`: tamaño de partida (`auto` usa el contenido o el `width`).
- `flex-grow`: cuánto del espacio **sobrante** se lleva.
- `flex-shrink`: cuánto encoge si **falta** espacio.
- `flex: 1` = `1 1 0`: todos crecen por igual desde cero → columnas iguales.
- `flex: none` = no crece ni encoge (un icono, un botón).
- `margin-left: auto` empuja un elemento al extremo (el clásico "logo a la izquierda, usuario a la derecha").

Centrar algo en las dos direcciones:
```css
.centro { display: flex; justify-content: center; align-items: center; }
```

### Grid: filas y columnas
```css
.layout {
  display: grid;
  grid-template-columns: 16rem 1fr;
  grid-template-rows: auto 1fr auto;
  grid-template-areas:
    "cabecera cabecera"
    "lateral  contenido"
    "pie      pie";
  min-height: 100dvh;
}
.cabecera { grid-area: cabecera; }
```
- La unidad **`fr`** reparte el espacio libre: `1fr 2fr` da un tercio y dos tercios.
- **`minmax(min, max)`**: una pista que nunca baja de `min` ni pasa de `max`.
- **`repeat(auto-fill, minmax(15rem, 1fr))`**: tantas columnas como quepan, de al menos 15rem. Una rejilla de tarjetas **responsive sin media queries**. Con `auto-fit` las pistas vacías se colapsan y las existentes se estiran.
- Colocar a mano: `grid-column: 1 / -1` ocupa todas las columnas; `grid-column: span 2`, dos.
- `place-items: center` centra todo en cada celda.
- **Subgrid** (`grid-template-rows: subgrid`) hace que los hijos de una tarjeta se alineen con las filas de la rejilla padre: títulos y botones de todas las tarjetas a la misma altura.

### Cuál usar
| Situación | Mejor |
|---|---|
| Barra de navegación, fila de botones, icono + texto | Flexbox |
| El tamaño del **contenido** manda | Flexbox |
| Layout de página con zonas | Grid |
| Rejilla de tarjetas alineadas | Grid |
| La **estructura** manda sobre el contenido | Grid |

Regla práctica: **Grid para el esqueleto, Flexbox dentro de cada pieza.**

### Ejemplo resuelto: tarjeta de producto
```css
.tarjetas { display: grid; grid-template-columns: repeat(auto-fill, minmax(14rem, 1fr)); gap: 1.5rem; }
.tarjeta { display: flex; flex-direction: column; gap: .5rem; }
.tarjeta .precio { margin-top: auto; }   /* empuja el precio al fondo */
```
Todas las tarjetas de una fila miden lo mismo (grid estira), y dentro el precio queda abajo aunque el título ocupe una o tres líneas.

### Accesibilidad: el orden visual
`order`, `flex-direction: row-reverse` o colocar elementos en Grid **cambian el orden visual pero no el del DOM**. El teclado y el lector siguen el DOM: si los desordenas, el foco salta de forma confusa. Ordena en el HTML.

### Errores comunes
- Márgenes en cada hijo en lugar de `gap`.
- Anidar flex dentro de flex para simular una rejilla (usa Grid).
- Alturas fijas que se rompen cuando el texto crece (letra grande, traducciones largas).
- Un hijo flex con texto largo que desborda: añade `min-width: 0`.
- `100vh` en móvil, que no cuenta la barra del navegador: usa `100dvh`.

### En resumen
**Flexbox para alinear y repartir en una línea, Grid para estructurar en dos dimensiones, `gap` para separar y `fr` + `minmax` para que se adapte solo.**

## Subtemas relacionados (solo resumen; el cuerpo con leer_subtema)
- cascada-y-especificidad: La cascada, la especificidad y el box model — Por qué un estilo gana a otro (origen, capas, especificidad, orden), herencia, box-sizing, márgenes que colapsan y cómo evitar guerras de !important. [secciones: La cascada, la especificidad y el box model · Quién gana, en orden · Calcular la especificidad · Mantenerla baja y plana · Capas de cascada: orden explícito · Herencia · El box model · Desbordamiento · Depurar · Errores comunes · En resumen]

## Glosario usado
- Flexbox: Modelo de maquetación de CSS para distribuir elementos en una dimensión (fila o columna).
- Grid: Modelo de maquetación de CSS en dos dimensiones (filas y columnas) con plantillas y la unidad fr.
- Media query: Regla CSS que aplica estilos según características de la ventana o del dispositivo (ancho, tema, movimiento).
- DOM: Árbol de objetos que representa la página y que JavaScript puede leer y modificar.
- Foco: Indicador del elemento que recibe la entrada del teclado; debe verse siempre.
- Subgrid: Valor de Grid que hace que un elemento hijo use las filas o columnas de la rejilla padre para alinear su contenido.

## Preguntas sugeridas al alumno
- (comparar) Compara Flexbox y Grid.
- (aplicar) Haz una rejilla de tarjetas que se adapte sola sin media queries.
- (por-que) ¿Por qué gap es mejor que márgenes para separar elementos?
- (que-pasa-si) ¿Qué pasa si fijas la altura de una tarjeta a 200px?
- (aplicar) ¿Cómo centras un elemento vertical y horizontalmente?
- (error-comun) Error común: confundir justify-content y align-items en Flexbox.
- (comparar) ¿Qué diferencia hay entre auto-fill y auto-fit en repeat()?
- (error-comun) Un texto largo dentro de un hijo flex desborda el contenedor. ¿Por qué y cómo lo arreglas?

## Herramientas del curso en este subtema
- decision: ¿Flexbox o Grid? — Asistente rápido para elegir el modelo de maquetación según lo que estés construyendo.
