---
title: "Proyecto guiado: buscador de películas"
summary: "Ejemplo resuelto de punta a punta: maquetar accesible, buscar con
  debounce y fetch cancelable, estados de carga y error, y revisarlo antes del
  PR."
order: 20
section: primer-framework
status: done
requires:
  - html-semantico
  - flexbox-y-grid
  - dom-y-eventos
  - http-y-fetch
  - accesibilidad-basica
---

## Proyecto guiado: buscador de películas

Este subtema es un **ejemplo resuelto** de punta a punta: una tarea completa como las del primer mes de trabajo. Léelo entero una vez y luego intenta rehacerlo sin mirar. El objetivo: un buscador que consulte una API mientras escribes, accesible, rápido y robusto ante errores.

### 1. Entender la tarea
"Como usuaria quiero buscar películas por título y ver los resultados con póster, año y nota."
Antes de programar, aclara:
- ¿Qué devuelve la API? `GET /api/peliculas?q=texto` → `{ resultados: [{ id, titulo, anio, nota, poster }] }`.
- ¿Desde cuántas letras se busca? (2).
- ¿Qué pasa si no hay resultados? ¿Y si la API falla?
- ¿Se debe poder compartir una búsqueda? (sí → el texto va en la URL).

### 2. Maquetar con HTML semántico
```html
<main>
  <h1>Buscar películas</h1>
  <form role="search" id="form-busqueda">
    <label for="q">Título</label>
    <input id="q" name="q" type="search" autocomplete="off" minlength="2">
  </form>
  <p id="estado" role="status" aria-live="polite"></p>
  <ul id="resultados" class="rejilla"></ul>
</main>
```
- `role="search"` crea un landmark de búsqueda.
- `label` visible. `type="search"` muestra el botón de borrar y el teclado adecuado.
- El párrafo `role="status"` es una **región live**: lo que escribas en él (por ejemplo "12 resultados") lo anuncia el lector de pantalla sin mover el foco.

### 3. CSS: rejilla que se adapta sola
```css
.rejilla { display: grid; grid-template-columns: repeat(auto-fill, minmax(10rem, 1fr)); gap: 1rem; padding: 0; list-style: none; }
.pelicula img { width: 100%; height: auto; aspect-ratio: 2 / 3; object-fit: cover; }
```
Sin media queries: caben tantas columnas como permita el ancho. El `aspect-ratio` reserva el hueco del póster y evita saltos (CLS).

### 4. Pintar resultados sin XSS
```js
function tarjeta(p) {
  const li = document.createElement('li');
  li.className = 'pelicula';
  const img = document.createElement('img');
  img.src = p.poster; img.alt = ''; img.loading = 'lazy'; img.width = 200; img.height = 300;
  const h2 = document.createElement('h2');
  h2.textContent = `${p.titulo} (${p.anio})`;
  const nota = document.createElement('p');
  nota.textContent = `Nota: ${p.nota.toFixed(1)}`;
  li.append(img, h2, nota);
  return li;
}
```
- `textContent` en lugar de `innerHTML`: un título con `<script>` se muestra como texto.
- `alt=""`: el póster es decorativo porque el título ya está en el `h2`.
- `loading="lazy"` porque hay muchos pósters debajo de la primera pantalla.

### 5. Buscar mientras se escribe: debounce + cancelación
```js
const input = document.querySelector('#q');
const lista = document.querySelector('#resultados');
const estado = document.querySelector('#estado');
let ctrl;

function debounce(fn, ms) {
  let t;
  return (...args) => { clearTimeout(t); t = setTimeout(() => fn(...args), ms); };
}

async function buscar(q) {
  ctrl?.abort();                                   // cancela la búsqueda anterior
  if (q.trim().length < 2) { lista.replaceChildren(); estado.textContent = ''; return; }
  ctrl = new AbortController();
  estado.textContent = 'Buscando…';
  try {
    const url = new URL('/api/peliculas', location.origin);
    url.searchParams.set('q', q);
    const r = await fetch(url, { signal: ctrl.signal });
    if (!r.ok) throw new Error(`HTTP ${r.status}`);
    const { resultados } = await r.json();
    lista.replaceChildren(...resultados.map(tarjeta));
    estado.textContent = resultados.length ? `${resultados.length} resultados` : `No hay películas para «${q}»`;
  } catch (e) {
    if (e.name === 'AbortError') return;          // la cancelamos nosotros: no es un error
    estado.textContent = 'No se pudo buscar. Revisa tu conexión e inténtalo de nuevo.';
  }
}

input.addEventListener('input', debounce((e) => buscar(e.target.value), 300));
document.querySelector('#form-busqueda').addEventListener('submit', (e) => { e.preventDefault(); buscar(input.value); });
```
Decisiones y su porqué:
- **Debounce de 300 ms**: no lanzar una petición por tecla.
- **AbortController**: evita la **condición de carrera** en la que la respuesta de "ma" llega después que la de "matrix" y la pisa.
- **`URL` + `searchParams`**: escapa bien caracteres como `&` o espacios.
- **`r.ok`**: `fetch` no falla con un 500.
- **Cuatro estados**: buscando, resultados, vacío (con el texto buscado) y error (con qué hacer).
- Escuchar `submit`: Enter también busca y no recarga la página.

### 6. La búsqueda en la URL
```js
function sincronizarUrl(q) {
  const params = new URLSearchParams(location.search);
  q ? params.set('q', q) : params.delete('q');
  history.replaceState(null, '', `?${params}`);
}
const inicial = new URLSearchParams(location.search).get('q');
if (inicial) { input.value = inicial; buscar(inicial); }
```
Llamando a `sincronizarUrl(q)` dentro de `buscar`, el enlace se puede compartir y la recarga no pierde la búsqueda.

### 7. Revisión antes del PR
Repasa esta lista (la herramienta «Checklist antes de pedir revisión de tu PR» del curso la tiene completa):
- [ ] Solo teclado: llego al input, busco con Enter, el foco es visible.
- [ ] Lector de pantalla: anuncia "Buscando…" y "12 resultados".
- [ ] Contraste de textos ≥ 4,5:1 y tamaño de letra en `rem`.
- [ ] Network con "Slow 4G": no se acumulan peticiones; las viejas aparecen canceladas.
- [ ] API caída (simúlala bloqueando la URL en DevTools): mensaje de error, no pantalla en blanco.
- [ ] Búsqueda sin resultados y con caracteres raros (`&`, `<b>`).
- [ ] Móvil a 320 px: sin scroll horizontal.
- [ ] Sin `console.log`, sin código comentado, commits pequeños con buen mensaje.

### 8. Cómo lo contarías en el PR
> **Qué**: buscador de películas con resultados mientras se escribe.
> **Por qué**: tarea #123.
> **Cómo**: debounce de 300 ms + cancelación con AbortController para evitar resultados desordenados; la búsqueda se guarda en la URL.
> **Cómo probarlo**: `npm run dev`, buscar "matrix"; probar sin red.
> **Capturas**: resultados, vacío, error.

### Para practicar
Rehazlo en React con `useState` para el texto y los resultados y un `useEffect` que dependa de la búsqueda (con su limpieza que aborta). Luego añade paginación con un botón "Cargar más" y comprueba que el foco no se pierde al añadir resultados.

### En resumen
Una tarea "simple" junta casi todo el curso: **HTML semántico, Grid, imágenes sin saltos, DOM seguro, asincronía con cancelación, HTTP con sus errores, URL como estado, accesibilidad y un PR bien contado.**
