---
title: Accesibilidad básica (WCAG 2.2)
summary: "Teclado, foco visible, textos alternativos, contraste, formularios con
  label, tamaño de objetivos y probar con lector de pantalla: lo mínimo que todo
  junior debe cumplir."
order: 18
section: oficio
status: done
requires: []
---

## Accesibilidad básica (WCAG 2.2)

La **accesibilidad** (a11y) es que todas las personas puedan usar la web: con lector de pantalla, solo con teclado, con baja visión o daltonismo, con temblor en las manos, con discapacidad cognitiva o simplemente con un móvil al sol y una mano ocupada. No es un extra: en muchos países es **obligatoria por ley** y mejora la experiencia de todos.

### WCAG en una página
**WCAG 2.2** (W3C) es el estándar de referencia. Sus criterios se agrupan en cuatro principios (**POUR**):
- **Perceptible**: se puede ver u oír (textos alternativos, subtítulos, contraste).
- **Operable**: se puede usar (teclado, tiempo suficiente, sin trampas de foco).
- **Comprensible**: se entiende (idioma, etiquetas, errores claros, comportamiento predecible).
- **Robusto**: funciona con tecnologías de apoyo (HTML válido, nombres y roles correctos).
Tres niveles: A, **AA** (lo que piden la mayoría de leyes y empresas) y AAA.

### Lo mínimo que un junior debe cumplir
1. **Teclado**: todo lo interactivo se alcanza con **Tab** en un orden lógico y se activa con Enter/Espacio. Sin **trampas de foco** (poder salir siempre). Usa elementos nativos (`button`, `a`, `input`).
2. **Foco visible**: nunca `outline: none` sin una alternativa clara. Usa `:focus-visible`. WCAG 2.2 añade que el elemento con foco **no quede totalmente tapado** por cabeceras fijas o banners.
3. **Textos alternativos**: `alt` útil en imágenes informativas, `alt=""` en decorativas, nombre accesible en botones solo con icono.
4. **Contraste**: texto normal ≥ **4,5:1**, texto grande (≥ 24 px, o ≥ ~18,7 px en negrita) ≥ **3:1**, bordes de campos, iconos y estados de foco ≥ **3:1**.
5. **Formularios**: cada campo con `label` visible; errores en texto (no solo en rojo), junto al campo y asociados con `aria-describedby`.
6. **No depender solo del color**: "los campos en rojo son obligatorios" no sirve a quien no distingue el rojo. Añade texto o icono.
7. **Tamaño de objetivos**: WCAG 2.2 pide al menos **24×24 px** (o espacio suficiente alrededor).
8. **Zoom y reflow**: al 200 % y a 320 px de ancho nada se corta ni obliga a scroll horizontal; con espaciado de texto ampliado tampoco.
9. **Idioma y título**: `<html lang="es">` y un `<title>` que describa cada página.
10. **Estructura**: encabezados en orden, landmarks y listas reales.

### Novedades de WCAG 2.2 que conviene conocer
- **Foco no oculto** (2.4.11).
- **Tamaño mínimo de objetivo** (2.5.8).
- **Movimientos de arrastre** (2.5.7): si algo se arrastra (reordenar, un slider), debe haber alternativa con un solo clic o toque.
- **Ayuda consistente** (3.2.6): la ayuda (chat, teléfono) en el mismo sitio en todas las páginas.
- **Entrada redundante** (3.3.7): no pedir dos veces el mismo dato en un proceso.
- **Autenticación accesible** (3.3.8): no exigir resolver puzzles o memorizar para entrar; permitir pegar y gestores de contraseñas.

### Cómo se usa la web con tecnologías de apoyo
- **Lector de pantalla** (NVDA y JAWS en Windows, VoiceOver en macOS/iOS, TalkBack en Android): lee el **árbol de accesibilidad**. El usuario salta por encabezados, landmarks, enlaces o formularios. Si tu botón es un `div`, no aparece.
- **Solo teclado**: personas con movilidad reducida o usuarios avanzados.
- **Ampliación**: ven solo una parte de la pantalla; un mensaje que aparece lejos del foco pasa desapercibido.
- **Control por voz**: dicen "pulsa Enviar"; el nombre accesible debe **contener el texto visible** del botón.

### Cómo probar (15 minutos que encuentran la mayoría de fallos)
1. **Solo teclado**: desenchufa el ratón y completa la tarea principal. ¿Ves siempre dónde está el foco? ¿Puedes salir del modal con Escape?
2. **Herramienta automática** (axe DevTools, Lighthouse, WAVE): detecta contraste, alt ausentes, labels. Encuentra solo una **parte** de los problemas; no sustituye a probar a mano.
3. **Lector de pantalla** unos minutos: navega por encabezados (tecla H en NVDA), rellena un formulario, abre un menú.
4. **Zoom al 200 %** y ventana estrecha.
5. **Contraste** de textos y estados con un comprobador.

### ARIA con cuidado
La primera regla de ARIA: **si existe un elemento HTML nativo, úsalo**. ARIA cambia lo que se **anuncia**, no lo que se **hace**: `role="button"` no añade foco ni teclado. Usos sencillos y seguros:
- `aria-label` en botones solo con icono.
- `aria-expanded` en el botón que abre un menú.
- `aria-current="page"` en el enlace de la página actual.
- `aria-describedby` para ayudas y errores.
- `aria-hidden="true"` en iconos decorativos (nunca en algo enfocable).
Un ARIA mal puesto empeora la accesibilidad más que no ponerlo.

### Texto oculto solo visualmente
```css
.solo-lector {
  position: absolute; width: 1px; height: 1px; overflow: hidden;
  clip-path: inset(50%); white-space: nowrap;
}
```
Para dar contexto al lector sin cambiar el diseño: `<a href="/pedido/42">Ver <span class="solo-lector">pedido 42</span></a>`, así no hay diez enlaces "Ver" iguales.

### Enlace "Saltar al contenido"
El primer elemento enfocable de la página: `<a href="#principal" class="saltar">Saltar al contenido</a>`, visible al recibir el foco. Evita tener que tabular por todo el menú en cada página.

### Errores comunes
- `outline: none` sin alternativa.
- Iconos-botón sin nombre ("botón" a secas).
- Modales que no atrapan el foco o no vuelven a él al cerrar.
- Texto gris claro sobre blanco.
- Confiar en que "Lighthouse da 100" significa accesible.

### En resumen
**Teclado, foco visible, alt, contraste, labels, no solo color, objetivos de 24 px y zoom.** Usa HTML nativo, ARIA solo cuando haga falta, y prueba con teclado y lector de pantalla además de con herramientas automáticas.
