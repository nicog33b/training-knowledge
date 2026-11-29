# Subtema: La cascada, la especificidad y el box model [frontend-junior/cascada-y-especificidad]
Por qué un estilo gana a otro (origen, capas, especificidad, orden), herencia, box-sizing, márgenes que colapsan y cómo evitar guerras de !important.

## La cascada, la especificidad y el box model

CSS significa *Cascading* Style Sheets: cuando varias reglas aplican al mismo elemento y la misma propiedad, la **cascada** decide cuál gana. Entenderla es la diferencia entre escribir CSS con intención y acumular `!important` hasta que nadie se atreve a tocar nada.

### Quién gana, en orden
1. **Origen e importancia**: estilos del navegador < estilos del autor (los tuyos). `!important` invierte el orden; úsalo casi nunca (un uso legítimo: utilidades como `.oculto { display: none !important }`).
2. **Capas** (`@layer`): entre capas, **gana la declarada después**, sin importar la especificidad. Lo que no está en ninguna capa gana a todas las capas.
3. **Especificidad**: cuánto de concreto es el selector.
4. **Orden de aparición**: a igual especificidad, gana la regla que aparece **después**.

### Calcular la especificidad
Se cuenta como tres números **(ids, clases/atributos/pseudoclases, elementos/pseudoelementos)** y se comparan de izquierda a derecha:

| Selector | Especificidad |
|---|---|
| `p` | (0,0,1) |
| `.card p` | (0,1,1) |
| `.nav a:hover` | (0,2,1) |
| `#menu a` | (1,0,1) |
| `style="…"` en línea | gana a cualquier selector |

`(1,0,0)` gana a `(0,15,0)`: un id pesa más que cualquier número de clases. Casos especiales:
- `:is(a, #b)` y `:not(…)` toman la especificidad de su argumento **más específico**.
- **`:where()` tiene especificidad cero**: perfecto para estilos base que cualquiera puede sobrescribir.
- El selector universal `*` y los combinadores (`>`, `+`, `~`) no suman.

### Mantenerla baja y plana
- Prefiere **una clase por regla** (`.card-title`) a cadenas largas (`main section .card h3`).
- Evita ids para estilos; resérvalos para anclas y JavaScript.
- Si necesitas `!important` para ganar, el problema es la **arquitectura** del CSS, no la regla.

### Capas de cascada: orden explícito
```css
@layer reset, base, componentes, utilidades;

@layer base { a { color: var(--color-enlace); } }
@layer componentes { .boton { color: white; } }
@layer utilidades { .texto-rojo { color: red; } }
```
La primera línea fija el orden: las **utilidades** ganan a los componentes aunque tengan menos especificidad. Así el CSS de terceros (en una capa temprana) no pelea con el tuyo.

### Herencia
Algunas propiedades se **heredan** del padre (color, `font-*`, `line-height`, `text-align`, `visibility`) y otras no (`margin`, `padding`, `border`, `background`, `width`). Valores globales útiles:
- `inherit`: toma el valor del padre. `button { font: inherit; }` evita que los botones usen otra fuente.
- `initial`: el valor inicial de la especificación.
- `unset`: hereda si la propiedad es heredable; si no, inicial.
- `currentColor`: el color de texto actual (ideal para iconos SVG y bordes).

### El box model
Cada elemento es una caja: **contenido + padding + border + margin**.
- Por defecto (`content-box`), `width` mide solo el contenido: `width: 200px; padding: 20px` ocupa 240 px.
- Con **`box-sizing: border-box`** el ancho incluye padding y borde: 200 px son 200 px. Casi todos los proyectos lo aplican a todo:
```css
*, *::before, *::after { box-sizing: border-box; }
```
- **Colapso de márgenes**: dos márgenes verticales seguidos entre bloques se funden en el mayor (20 px + 30 px = 30 px, no 50). No pasa dentro de flex ni grid, ni con padding o borde entre medias. Usar `gap` en un contenedor flex/grid evita el problema.
- `display` cambia la caja: `block` ocupa todo el ancho, `inline` no acepta `width` ni márgenes verticales, `inline-block` mezcla ambos, `none` la quita del render.

### Desbordamiento
Contenido más grande que su caja **desborda**. Controla con `overflow: auto` (scroll solo si hace falta), y para textos largos (URLs, palabras alemanas) `overflow-wrap: anywhere`. Un hijo de flex que no encoge suele arreglarse con `min-width: 0`.

### Depurar
En DevTools (panel Elements → Styles) verás qué reglas aplican, cuáles están **tachadas** (perdieron) y de qué archivo vienen; el panel Computed muestra el valor final y el diagrama del box model. **Mira ahí antes de añadir otra regla.**

### Errores comunes
- Subir la especificidad para ganar (`.a .b .c`) en vez de entender por qué se pierde.
- Olvidar `box-sizing: border-box` y descuadrar anchos con el padding.
- Esperar que dos márgenes verticales se sumen.
- Estilos en línea o `!important` repartidos que luego nadie puede sobrescribir.

### En resumen
**Origen → capas → especificidad → orden.** Mantén la especificidad baja con clases, ordena con `@layer`, usa `border-box` y aprende a leer el panel de estilos.

## Glosario usado
- Cascada: Algoritmo de CSS que decide qué declaración gana cuando varias aplican: origen e importancia, capas, especificidad y orden.
- Especificidad: Peso de un selector CSS (ids, clases/atributos/pseudoclases, elementos) que decide qué regla gana a igual origen y capa.
- Box model: Cada elemento es una caja de contenido + padding + border + margin; box-sizing decide qué mide width.
- Flexbox: Modelo de maquetación de CSS para distribuir elementos en una dimensión (fila o columna).
- Grid: Modelo de maquetación de CSS en dos dimensiones (filas y columnas) con plantillas y la unidad fr.
- Capa de cascada: Grupo de reglas declarado con @layer; entre capas gana la declarada después, sin importar la especificidad.
- DevTools: Herramientas del navegador (F12) para inspeccionar el DOM y el CSS, la consola, la red, depurar y medir rendimiento.
- Componente: Pieza reutilizable de interfaz; en React, una función que recibe props y devuelve lo que se pinta.

## Preguntas sugeridas al alumno
- (aplicar) Entre `#menu a` y `.nav a`, ¿cuál gana y por qué?
- (por-que) ¿Por qué casi todos los proyectos aplican box-sizing: border-box a todo?
- (que-pasa-si) ¿Qué pasa si usas !important para ganar una regla?
- (comparar) Compara propiedades heredadas y no heredadas.
- (por-que) ¿Por qué :where() es útil para estilos base?
- (error-comun) Error común: añadir más reglas sin mirar por qué la tuya no aplica.
- (aplicar) ¿Qué gana: una regla en @layer utilidades con .rojo o una regla sin capa con #menu a?
- (por-que) ¿Por qué el padding de un botón con width: 200px lo hace medir 240px?

## Simulaciones del subtema
- predecir-observar: ¿Qué regla gana?
