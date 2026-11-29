# Subtema: DOM y eventos [frontend-junior/dom-y-eventos]
Seleccionar y modificar el DOM, crear elementos sin XSS, escuchar eventos, propagación y delegación, y no bloquear el hilo principal.

## DOM y eventos

El **DOM** (*Document Object Model*) es el árbol de objetos que el navegador construye a partir del HTML. JavaScript lo lee y lo modifica para que la página cambie, y escucha **eventos** para reaccionar a lo que hace el usuario. Los frameworks lo hacen por ti, pero por debajo es esto.

### Seleccionar
```js
const lista = document.querySelector('#resultados');      // el primero que coincide
const botones = document.querySelectorAll('.boton');       // NodeList estática
botones.forEach((b) => b.classList.add('listo'));
const tarjeta = boton.closest('.tarjeta');                 // ancestro más cercano
```
`querySelector` acepta cualquier selector CSS. Si no encuentra nada devuelve `null`: compruébalo antes de usarlo.

### Modificar
- Texto: **`textContent`**. Es seguro: lo que pongas se muestra como texto, nunca como HTML.
- **`innerHTML` con datos del usuario es la puerta de XSS**: si el texto contiene `<img src=x onerror="robar()">`, se ejecuta.
- Clases: `classList.add/remove/toggle/contains`. Cambia **clases**, no estilos sueltos: el CSS queda en el CSS.
- Atributos: `setAttribute('aria-expanded', 'true')`, `removeAttribute`, `hidden = true`.
- Datos propios: `<li data-id="42">` → `li.dataset.id`.

### Crear elementos de forma segura
```js
function itemProducto(p) {
  const li = document.createElement('li');
  const nombre = document.createElement('strong');
  nombre.textContent = p.nombre;                      // seguro aunque traiga "<script>"
  li.append(nombre, ` — ${p.precio} €`);
  li.dataset.id = p.id;
  return li;
}
lista.replaceChildren(...productos.map(itemProducto)); // un solo cambio en el DOM
```
- Agrupa los cambios: construye los nodos y añádelos **de una vez** (`append` con varios, `replaceChildren` o un `DocumentFragment`). Cada inserción puede forzar recálculo de estilos y layout.
- `<template>` en el HTML sirve como molde: `template.content.cloneNode(true)`.

### Escuchar eventos
```js
boton.addEventListener('click', (event) => {
  console.log(event.target, event.currentTarget);
});
input.addEventListener('input', (e) => buscar(e.target.value));
document.addEventListener('keydown', (e) => { if (e.key === 'Escape') cerrar(); });
```
- `event.target`: dónde ocurrió el evento. `event.currentTarget`: el elemento que tiene el listener.
- `event.preventDefault()` cancela la acción por defecto (enviar, navegar). `event.stopPropagation()` corta la subida; úsalo con mucha moderación, rompe otros listeners.
- Eventos útiles: `click`, `input` (cada cambio), `change` (al confirmar), `submit`, `keydown`, `focus`/`blur` (o `focusin`/`focusout`, que burbujean), `pointerdown`.
- Opciones: `{ once: true }` (se quita solo), `{ passive: true }` en scroll y touch (el navegador no espera a ver si cancelas), `{ signal }` para quitar varios listeners con un `AbortController`.
- Quitar: `removeEventListener` con **la misma función**, no una flecha nueva.

### Propagación: captura y burbujeo
Un evento viaja en tres fases: **captura** (de `window` hacia abajo), **objetivo** y **burbujeo** (hacia arriba). Por defecto los listeners escuchan en el burbujeo. Por eso un clic en un `<span>` dentro de un `<button>` también es un clic en el botón y en todos sus ancestros.

### Delegación de eventos
En vez de un listener por cada fila, **uno en el contenedor**:
```js
lista.addEventListener('click', (e) => {
  const boton = e.target.closest('button[data-accion="borrar"]');
  if (!boton || !lista.contains(boton)) return;
  borrar(boton.closest('li').dataset.id);
});
```
- Funciona con elementos **añadidos después**.
- Menos listeners y menos memoria.
- `closest` evita fallos cuando el clic cae en un icono dentro del botón.

### El hilo principal: no lo bloquees
JavaScript del navegador corre en el **hilo principal**, el mismo que calcula estilos, pinta y responde a la interacción. Un bucle de 300 ms congela la página: el usuario hace clic y no pasa nada (mala **INP**).
- Parte el trabajo y **cede el control** entre trozos (`await new Promise(r => setTimeout(r))`, o `scheduler.yield()` donde exista).
- Mueve cálculos pesados (parsear un CSV enorme, procesar imágenes) a un **Web Worker**.
- No leas medidas (`offsetHeight`, `getBoundingClientRect`) justo después de escribir estilos dentro de un bucle: fuerza layout en cada vuelta (*layout thrashing*). Lee todo primero, escribe después.
- Para animar desde JS, `requestAnimationFrame`.

### Observadores
En lugar de escuchar `scroll` o `resize` sin parar:
- **`IntersectionObserver`**: avisa cuando un elemento entra en pantalla (cargar más, animar al aparecer).
- `ResizeObserver`: cuando cambia el tamaño de un elemento.
- `MutationObserver`: cuando cambia el DOM.

### Accesibilidad
Si creas controles propios deben funcionar con **teclado** (Tab, Enter, Espacio, flechas, Escape) y anunciar su estado (`aria-expanded`, `aria-pressed`). Casi siempre es mejor partir del elemento nativo (`button`, `details`, `dialog`, `select`). Y escucha `click` en botones: el navegador lo dispara también con Enter y Espacio.

### Errores comunes
- `innerHTML` con datos externos.
- Un listener por elemento en listas largas o dinámicas.
- Escuchar `click` en el botón de un formulario en lugar de `submit` en el form.
- `div` con `onclick` que no se puede usar con teclado.
- Cálculos largos en un manejador de evento.

### En resumen
**Selecciona con `querySelector`, modifica con `textContent` y `classList`, crea nodos en vez de concatenar HTML, delega eventos en el contenedor y mantén libre el hilo principal.**

## Subtemas relacionados (solo resumen; el cuerpo con leer_subtema)
- javascript-esencial: JavaScript esencial: valores, ámbito y closures — Tipos y comparación, coerción, let/const, ámbito de bloque, hoisting, funciones como valores, closures y referencias frente a copias. [secciones: JavaScript esencial: valores, ámbito y closures · Tipos: primitivos y objetos · Números · Comparar: === siempre · Declarar variables · Ámbito y hoisting · Funciones como valores · Closures · Errores y excepciones · Modo estricto · Errores comunes · En resumen]

## Glosario usado
- DOM: Árbol de objetos que representa la página y que JavaScript puede leer y modificar.
- Delegación de eventos: Escuchar un evento en un ancestro y averiguar con event.target qué hijo lo originó.
- Hilo principal: Hilo del navegador donde corre el JavaScript de la página y que además pinta y responde a la interacción.
- Web Worker: Hilo aparte del navegador para ejecutar JavaScript pesado sin bloquear el hilo principal.
- XSS: Ataque que inyecta código en una página (p. ej. vía innerHTML con datos del usuario) para ejecutarlo en el navegador de otros.
- Layout thrashing: Alternar escrituras de estilo y lecturas de geometría (offsetHeight) en un bucle, obligando a recalcular el layout una y otra vez.
- INP: Latencia de las interacciones hasta el siguiente pintado durante toda la visita; bueno ≤ 200 ms. Sustituyó a FID en 2024.

## Preguntas sugeridas al alumno
- (por-que) ¿Por qué textContent es más seguro que innerHTML con datos del usuario?
- (aplicar) Explica la delegación de eventos y cuándo usarla.
- (que-pasa-si) ¿Qué pasa si un clic dispara un cálculo de 400 ms en el hilo principal?
- (comparar) Compara escuchar el click del botón y el submit del formulario.
- (por-que) ¿Por qué agrupar muchos cambios en el DOM?
- (error-comun) Error común: crear un menú desplegable con divs que solo funciona con ratón.
- (por-que) ¿Qué es layout thrashing y cómo lo evitas?
- (comparar) ¿Para qué sirve IntersectionObserver frente a escuchar el evento scroll?
