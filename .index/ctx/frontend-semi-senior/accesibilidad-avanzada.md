# Subtema: Accesibilidad avanzada: ARIA y foco [frontend-semi-senior/accesibilidad-avanzada]
Patrones accesibles (diálogo, menú, pestañas, combobox), gestión del foco en SPA, regiones live y probar con lectores de pantalla.

## Accesibilidad avanzada: ARIA y foco

En una **SPA** construyes componentes que HTML no trae (combobox, pestañas, menús, tooltips) y cambias la página sin recargarla. Ahí la accesibilidad ya no viene gratis: **depende de ti**. La guía de referencia es la **APG** (*ARIA Authoring Practices Guide*) del W3C, con el comportamiento esperado de teclado para cada patrón.

### ARIA: rol, nombre, estado y relaciones
Cada control expone a las tecnologías de apoyo:
- Un **rol**: `button`, `tab`, `dialog`, `combobox`, `switch`.
- Un **nombre accesible**: del contenido, de un `label`, de `aria-labelledby` (referencia a un texto visible) o de `aria-label`.
- **Estados y propiedades**: `aria-expanded`, `aria-selected`, `aria-checked`, `aria-pressed`, `aria-disabled`, `aria-invalid`, `aria-current`.
- **Relaciones**: `aria-controls`, `aria-describedby`, `aria-activedescendant`, `aria-owns`.
ARIA **no añade comportamiento**: el teclado y la gestión del foco los programas tú. Y prima siempre lo **nativo**: `<button>`, `<dialog>`, `<details>`, `<select>`, `<input type="checkbox">`.

### Patrones clave
**Diálogo modal**
- Usa `<dialog>` con `showModal()`: el resto de la página queda inerte, Escape cierra y el navegador gestiona la capa superior.
- Al abrir, el foco entra (al primer control o al título); queda **dentro** mientras está abierto; al cerrar, **vuelve** al botón que lo abrió.
- Nombre con `aria-labelledby` apuntando al título.

**Disclosure (mostrar/ocultar)**
- Un `<button aria-expanded="false" aria-controls="panel">` que muestra un panel. Es el patrón correcto para la mayoría de **menús de navegación** y acordeones. `role="menu"` es para menús de **aplicación** (como los de un editor), con flechas y comportamiento propio; usarlo en navegación confunde.

**Pestañas**
- `role="tablist"` con `role="tab"` (con `aria-selected` y `aria-controls`) y `role="tabpanel"`.
- **Flechas** izquierda/derecha cambian de pestaña; **Tab** salta al panel.
- Solo la pestaña activa está en el orden de tabulación: **roving tabindex** (`tabIndex={0}` en la activa, `-1` en el resto, y mover el foco con las flechas).

**Combobox / autocompletar**
- Input con `role="combobox"`, `aria-expanded`, `aria-controls` hacia un `listbox` y `aria-activedescendant` apuntando a la opción resaltada (el foco real se queda en el input).
- Flechas recorren opciones, Enter elige, Escape cierra, y se anuncia el número de resultados.
- De los más difíciles: usa una librería accesible probada (React Aria, Radix, Headless UI, Ariakit) y pruébala.

**Tooltips**
- Solo para texto **complementario**, que aparece con hover **y** con foco, se puede cerrar con Escape y no desaparece si mueves el ratón sobre él (WCAG 1.4.13). Nada interactivo dentro de un tooltip: para eso, un popover o diálogo.

### Gestión del foco en una SPA
- **Al navegar**: mueve el foco al `<h1>` de la nueva vista (`tabIndex={-1}`) y actualiza `document.title`. Sin esto, el lector no anuncia el cambio y el foco se queda en un enlace que ya no existe.
- **Al borrar** un elemento de una lista: lleva el foco al siguiente, al anterior o al título de la lista; nunca lo pierdas en el `body`.
- **Al abrir y cerrar** paneles: el foco entra y vuelve.
- **Al mostrar un error** de formulario: foco al resumen o al primer campo inválido.
- **Contenido nuevo** que se carga (scroll infinito): no muevas el foco; anuncia y permite llegar.
- El atributo **`inert`** desactiva por completo una zona (no se enfoca ni se lee): útil para el fondo de un panel lateral.

### Regiones live
Para avisos que aparecen sin que el usuario los busque:
```tsx
<div role="status" aria-live="polite">{mensaje}</div>      {/* "Guardado", "3 resultados" */}
<div role="alert">{errorGrave}</div>                       {/* interrumpe: solo lo urgente */}
```
- La región debe **existir en el DOM antes** de cambiar su contenido; si la montas a la vez que el texto, muchos lectores no lo anuncian.
- `polite` espera a que el lector termine; `assertive`/`alert` interrumpe.
- No abuses: anunciar cada tecla es ruido.

### Movimiento, contraste y preferencias
- Respeta `prefers-reduced-motion` en transiciones de rutas, carruseles y animaciones.
- **Modo de alto contraste forzado** (Windows): usa bordes reales, no solo sombras o fondos, para que los controles se vean; comprueba con `forced-colors: active`.
- Nada que parpadee más de tres veces por segundo.

### Probar de verdad
1. **Teclado**: cada patrón según la APG (Tab, flechas, Escape, Enter, Espacio, Inicio/Fin).
2. **Lectores de pantalla**: **NVDA** con Firefox o Chrome en Windows, **VoiceOver** con Safari en macOS e iOS, **TalkBack** en Android. Se comportan distinto: prueba al menos dos.
3. **Automático** en CI: axe en tests de componentes y e2e.
4. **Tests por rol** con Testing Library: si no encuentra el elemento por su rol y nombre, el lector tampoco.
5. **Zoom 400 %** y `forced-colors`.

### Errores comunes
- `role="menu"` para la navegación del sitio.
- Modales que no devuelven el foco al cerrar.
- `aria-label` que no coincide con el texto visible (rompe el control por voz).
- Regiones live que se crean al mismo tiempo que su mensaje.
- `aria-hidden="true"` sobre algo que contiene elementos enfocables.
- Componentes propios donde bastaba el nativo.

### En resumen
**Nativo primero; si no, el patrón de la APG completo (rol, nombre, estado y teclado); gestiona el foco en cada navegación, apertura, cierre y borrado; anuncia con regiones live que ya existían; y prueba con teclado y al menos dos lectores de pantalla.**

## Glosario usado
- CI: Integración continua: cada cambio se construye y se prueba automáticamente en un servidor antes de integrarlo.
- Lector de pantalla: Software que lee en voz alta (o en braille) la interfaz usando el árbol de accesibilidad: NVDA, JAWS, VoiceOver, TalkBack.
- ARIA: Atributos (role, aria-label, aria-expanded…) que añaden semántica cuando HTML no alcanza; mal usados empeoran la accesibilidad.
- DOM: Árbol de objetos que representa la página y que JavaScript puede leer y modificar.
- WCAG: Pautas de Accesibilidad para el Contenido Web del W3C; el nivel AA es el exigido habitualmente.
- Contraste: Diferencia de luminancia entre texto y fondo; WCAG AA pide 4,5:1 en texto normal y 3:1 en grande.
- Foco: Indicador del elemento que recibe la entrada del teclado; debe verse siempre.
- Nombre accesible: Texto con el que las tecnologías de apoyo anuncian un elemento (de su label, contenido, alt o aria-label).
- Componente: Pieza reutilizable de interfaz; en React, una función que recibe props y devuelve lo que se pinta.
- Región live: Zona cuyo cambio de contenido anuncia el lector de pantalla sin mover el foco.
- React: Librería para construir interfaces como funciones del estado, con componentes y reconciliación del DOM.
- Testing Library: Familia de librerías para probar componentes buscando elementos como un usuario: por rol, label o texto.
- Test de extremo a extremo: Prueba que recorre un flujo completo en un navegador real (Playwright, Cypress).
- SPA: Aplicación que cambia de vista en el navegador sin recargar la página completa.
- APG: Guía del W3C con patrones accesibles (diálogo, pestañas, combobox) y su comportamiento de teclado.
- Roving tabindex: Técnica en la que solo un elemento de un grupo es tabulable y las flechas mueven el foco dentro del grupo.
- Combobox: Input con una lista de opciones desplegable que se recorre con flechas; patrón difícil, mejor de una librería probada.
- Disclosure: Botón con aria-expanded que muestra u oculta un panel; patrón adecuado para la mayoría de menús de navegación.
- forced-colors: Modo en el que el sistema impone una paleta propia (alto contraste de Windows); los controles deben tener bordes reales.

## Preguntas sugeridas al alumno
- (aplicar) ¿Qué debe pasar con el foco al abrir y cerrar un diálogo modal?
- (por-que) ¿Por qué ARIA no añade comportamiento?
- (que-pasa-si) ¿Qué pasa en una SPA si al cambiar de ruta no gestionas el foco?
- (comparar) Compara aria-live polite y assertive.
- (por-que) ¿Por qué un menú de navegación desplegable no debería usar role=menu?
- (error-comun) Error común: implementar un combobox de autocompletar desde cero sin probarlo.
- (error-comun) ¿Por qué no usar role="menu" para el menú de navegación del sitio?
- (que-pasa-si) ¿Qué pasa si montas la región live en el mismo render en que aparece su mensaje?
