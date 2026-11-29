# Subtema: Estilos a escala [frontend-semi-senior/estilos-a-escala]
CSS Modules, Tailwind, CSS-in-JS y BEM comparados; capas de cascada, tokens y cómo evitar que el CSS crezca sin control.

## Estilos a escala

Con dos personas, cualquier forma de escribir CSS funciona. Con veinte personas y tres años de código, el CSS sin estrategia se convierte en lo que nadie se atreve a borrar: selectores que pisan a otros, `!important` por todas partes y 400 KB de estilos de los que se usa el 20 %. Elegir **cómo se escriben los estilos** es una decisión de arquitectura.

### El problema de fondo
CSS es **global** por naturaleza: cualquier regla puede afectar a cualquier elemento. Los enfoques modernos buscan:
1. **Aislar**: que los estilos de un componente no se filtren a otros.
2. **Eliminar código muerto**: saber qué estilos ya no usa nadie.
3. **Consistencia**: colores, espacios y tipografía desde una escala común (tokens).
4. **Rendimiento**: poco CSS, sin trabajo en ejecución.

### Las opciones
| Enfoque | Cómo aísla | A favor | En contra |
|---|---|---|---|
| **BEM** (`.tarjeta__titulo--destacado`) | convención de nombres | CSS puro, sin herramientas | depende de la disciplina; el CSS muerto se acumula |
| **CSS Modules** (`styles.titulo`) | el build genera nombres únicos por archivo | CSS real, aislamiento automático, cero runtime | estilos dinámicos vía clases o variables |
| **Tailwind** (`class="p-4 text-lg font-bold"`) | utilidades atómicas, sin nombres propios | consistencia forzada por la escala, CSS final pequeño, muy rápido de escribir | marcado cargado; hay que aprender el vocabulario |
| **CSS-in-JS con runtime** (styled-components, Emotion) | genera clases en ejecución | estilos dinámicos y colocados con el componente | coste en ejecución, problemas con Server Components y streaming |
| **CSS-in-JS sin runtime** (vanilla-extract, Panda, StyleX) | extrae CSS en el build | tipado y colocación sin coste en ejecución | más configuración |

Tendencia actual: los enfoques **sin coste en ejecución** (CSS Modules, Tailwind, extracción en build) por rendimiento y compatibilidad con el renderizado en servidor.

### CSS Modules en la práctica
```css
/* Tarjeta.module.css */
.tarjeta { padding: var(--espacio-4); border-radius: var(--radio-m); }
.titulo { font-size: var(--texto-l); }
.destacada { outline: 2px solid var(--color-acento); }
```
```tsx
import styles from './Tarjeta.module.css';
<article className={clsx(styles.tarjeta, destacada && styles.destacada)}>
  <h2 className={styles.titulo}>{titulo}</h2>
</article>
```
Las clases se convierten en algo como `Tarjeta_titulo__x7f2a`: imposible que choquen.

### Tailwind en la práctica
```tsx
<button className="inline-flex items-center gap-2 rounded-md bg-blue-700 px-4 py-2 text-white hover:bg-blue-800 focus-visible:outline-2 focus-visible:outline-offset-2 disabled:opacity-50">
  Guardar
</button>
```
- La **escala** (espacios, colores, tamaños) se configura una vez con tus tokens; nadie inventa un `margin: 13px`.
- El build genera **solo las utilidades que aparecen** en el código: el CSS final no crece con el proyecto.
- Para no repetir marcado, la unidad de reutilización es el **componente** (`<Boton>`), no una clase.
- Ordena las clases automáticamente con el plugin de Prettier y usa una utilidad para fusionar clases que entran como props.

### Capas y estrategia de cascada
Sea cual sea el enfoque, ordena la cascada con `@layer`:
```css
@layer reset, tokens, base, componentes, utilidades, overrides;
```
El CSS de terceros va en una capa temprana; las utilidades ganan a los componentes sin pelear con especificidad.

### Tokens: la base de la consistencia
```css
:root {
  --color-texto: #1a1a1a;  --color-acento: #2952cc;
  --espacio-1: .25rem; --espacio-2: .5rem; --espacio-4: 1rem;
  --texto-s: .875rem; --texto-m: 1rem; --texto-l: 1.25rem;
  --radio-m: .5rem;
}
```
Los **tokens de diseño** (colores, espacios, tipografía, radios, sombras) son la fuente de verdad compartida con diseño. Los componentes usan tokens, nunca valores sueltos. Los temas (oscuro, alto contraste, marca blanca) son solo otro juego de valores. Un design system formaliza esto (curso senior).

### Estilos dinámicos sin runtime
Para valores que vienen de datos (un color de usuario, un porcentaje), usa **custom properties** en línea:
```tsx
<div className={styles.barra} style={{ '--progreso': `${pct}%` } as React.CSSProperties} />
```
```css
.barra { width: var(--progreso); }
```

### Mantener el CSS sano
- **Colocación**: el estilo junto al componente; si borras el componente, se va su CSS.
- **Stylelint** para reglas (sin ids, sin `!important`, orden de propiedades).
- Regresión visual en componentes clave para detectar cambios no deseados.
- Revisa el CSS en los PR como revisas el JS.

### Errores comunes
- Mezclar tres enfoques en el mismo proyecto sin criterio.
- Valores mágicos (`#3b5bdb`, `13px`) en lugar de tokens.
- Clases globales genéricas (`.titulo`, `.activo`) que chocan entre equipos.
- CSS-in-JS con runtime en una app que renderiza en servidor y sufre por ello.
- Sobrescribir estilos de una librería con selectores larguísimos en vez de usar su API de temas.

### En resumen
**Elige un enfoque que aísle y elimine código muerto (CSS Modules o Tailwind son las opciones más seguras hoy), ordena la cascada con `@layer`, construye sobre tokens y reutiliza componentes, no clases.**

## Glosario usado
- API: Application Programming Interface. Contrato por el cual un programa expone funciones a otro.
- PR: Pull request: propuesta de cambio de código que otros revisan y prueban antes de integrarla a la rama principal.
- Cascada: Algoritmo de CSS que decide qué declaración gana cuando varias aplican: origen e importancia, capas, especificidad y orden.
- Especificidad: Peso de un selector CSS (ids, clases/atributos/pseudoclases, elementos) que decide qué regla gana a igual origen y capa.
- Contraste: Diferencia de luminancia entre texto y fondo; WCAG AA pide 4,5:1 en texto normal y 3:1 en grande.
- Custom property: Variable de CSS (--nombre) que existe en tiempo de ejecución, se hereda y se lee con var().
- Prettier: Formateador automático de código que deja el estilo igual para todo el equipo.
- Componente: Pieza reutilizable de interfaz; en React, una función que recibe props y devuelve lo que se pinta.
- Props: Datos de solo lectura que un componente recibe de su padre.
- Re-render: Volver a ejecutar un componente para obtener la nueva descripción de la UI tras un cambio.
- Regresión visual: Test que compara capturas de la interfaz con una referencia para detectar cambios visuales no deseados.
- Tokens de diseño: Decisiones de diseño con nombre (color, espaciado, tipografía) usadas como fuente común por diseño y código.
- Server Components: Componentes que se ejecutan solo en el servidor y no envían su JavaScript al cliente.
- Design system: Conjunto de tokens, componentes, patrones y documentación que hace consistente la interfaz de un producto.
- CSS Modules: Archivos CSS cuyas clases el build convierte en nombres únicos por componente para aislar estilos.
- Tailwind: Framework de utilidades CSS atómicas con una escala de tokens; genera solo las clases que se usan.
- BEM: Convención de nombres de clases (bloque__elemento--modificador) para evitar choques en CSS global.
- CSS-in-JS: Escribir estilos en JavaScript junto al componente; con runtime cuesta en ejecución, con extracción se compila a CSS.
- Stylelint: Linter de CSS que aplica reglas (sin ids, sin !important, orden de propiedades).

## Preguntas sugeridas al alumno
- (por-que) ¿Por qué los enfoques sin coste en ejecución ganan terreno frente a CSS-in-JS con runtime?
- (comparar) Compara CSS Modules y Tailwind.
- (que-pasa-si) ¿Qué pasa si cada desarrollador escribe colores y espacios con valores sueltos (#3b5bdb, 13px)?
- (aplicar) ¿Cómo aplicas un color que viene de los datos del usuario sin CSS-in-JS?
- (por-que) ¿Para qué sirve declarar @layer reset, base, componentes, utilidades?
- (error-comun) Error común: sobrescribir estilos de una librería de componentes con selectores larguísimos.
