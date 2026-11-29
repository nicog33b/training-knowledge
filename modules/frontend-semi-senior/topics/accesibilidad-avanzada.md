---
title: "Accesibilidad avanzada: ARIA y foco"
summary: Patrones accesibles (diálogo, menú, pestañas, combobox), gestión del
  foco en SPA, regiones live y probar con lectores de pantalla.
order: 17
section: rendimiento-y-seguridad
status: done
requires: []
---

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
