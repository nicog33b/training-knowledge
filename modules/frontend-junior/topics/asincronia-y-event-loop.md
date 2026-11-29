---
title: "Asincronía: event loop, promesas y async/await"
summary: "Cómo JavaScript hace varias cosas con un solo hilo: pila, cola de
  tareas y microtareas; promesas, async/await, paralelismo y manejo de errores."
order: 12
section: javascript
status: done
requires:
  - javascript-esencial
---

## Asincronía: event loop, promesas y async/await

JavaScript ejecuta tu código en **un solo hilo**, pero no se queda bloqueado esperando la red o un temporizador. El secreto es el **event loop**: entenderlo explica por qué `setTimeout(fn, 0)` no es inmediato y por qué un `await` mal puesto hace tu página tres veces más lenta.

### El modelo
- **Pila de llamadas**: el código que se está ejecutando ahora mismo.
- Las operaciones lentas (red, temporizadores, lectura de archivos) las hace el **navegador fuera del hilo**; cuando terminan, encolan su callback.
- **Cola de tareas** (macrotareas): `setTimeout`, `setInterval`, eventos del usuario, mensajes.
- **Cola de microtareas**: callbacks de **promesas** (`then`, `catch`, el código tras un `await`) y `queueMicrotask`.

El ciclo del event loop:
1. Ejecuta **una tarea** hasta que la pila queda vacía.
2. Ejecuta **todas las microtareas** pendientes (y las que estas creen).
3. Si toca, el navegador **renderiza** (estilos, layout, paint).
4. Vuelve al paso 1.

Consecuencias:
- `setTimeout(fn, 0)` espera a que terminen la tarea actual y **todas** las microtareas.
- Una cadena infinita de microtareas **bloquea el pintado** igual que un bucle.
- Una tarea larga (más de 50 ms) retrasa la respuesta a la interacción.

```js
console.log('A');
setTimeout(() => console.log('B'));
Promise.resolve().then(() => console.log('C'));
console.log('D');
// A, D, C, B
```

### Callbacks: de dónde venimos
Antes todo era callbacks: `leer(archivo, (err, datos) => { … })`. Anidar varios producía el "callback hell" y el manejo de errores se repetía en cada nivel. Las promesas resolvieron eso.

### Promesas
Una **promesa** representa un valor que llegará en el futuro. Tiene tres estados: *pending* (pendiente) y luego, una sola vez, *fulfilled* (cumplida, con un valor) o *rejected* (rechazada, con un error).
```js
fetch('/api/usuario')
  .then((r) => r.json())
  .then((usuario) => mostrar(usuario))
  .catch((error) => mostrarError(error))
  .finally(() => ocultarSpinner());
```
- Cada `then` devuelve **una promesa nueva**: por eso se encadenan. Si devuelves una promesa dentro de un `then`, la cadena espera por ella.
- Un error en cualquier punto salta al siguiente `catch`.
- Crear una: `new Promise((resolve, reject) => { … })`. El ejecutor corre **de inmediato** (síncrono).
- Promesa de un temporizador: `const esperar = (ms) => new Promise((r) => setTimeout(r, ms));`

### Combinadores
| Función | Espera | Falla |
|---|---|---|
| `Promise.all([...])` | todas | en cuanto **una** falla |
| `Promise.allSettled([...])` | todas | nunca: da `{status, value | reason}` de cada una |
| `Promise.race([...])` | la **primera** en terminar (bien o mal) | si la primera falla |
| `Promise.any([...])` | la primera que **cumple** | solo si fallan todas |

`Promise.race([fetch(url), esperar(5000).then(() => { throw new Error('timeout') })])` es un timeout casero (hoy es mejor `AbortSignal.timeout(5000)`).

### async/await
`async` hace que una función **devuelva siempre una promesa**; `await` **pausa esa función** (no el hilo) hasta que la promesa se resuelve:
```js
async function cargarPerfil(id) {
  try {
    const r = await fetch(`/api/usuarios/${id}`);
    if (!r.ok) throw new Error(`HTTP ${r.status}`);
    return await r.json();
  } catch (e) {
    registrar(e);
    throw e;              // que decida quien llama
  }
}
```
- Se lee como código secuencial, pero sigue siendo asíncrono.
- Errores con **`try/catch`**.
- El código tras un `await` se reanuda como **microtarea**.
- Puedes usar `await` en el nivel superior de un **módulo ES**.

### Secuencial frente a paralelo
```js
// Lento: una tras otra (3 × 300 ms = 900 ms)
for (const id of ids) resultados.push(await cargar(id));

// Rápido: a la vez (~300 ms)
const resultados = await Promise.all(ids.map(cargar));
```
**Serializa solo cuando una depende de la anterior** o cuando necesitas limitar la concurrencia (no lanzar 500 peticiones a la vez; agrúpalas en lotes).

Ojo: `forEach` **no espera** a funciones async. `ids.forEach(async (id) => await …)` lanza todo y sigue sin esperar; usa `for…of` o `Promise.all` con `map`.

### Condiciones de carrera
Si el usuario escribe "re", "rea", "reac" y cada letra lanza una búsqueda, la respuesta de "re" puede llegar **después** que la de "reac" y pisarla. Soluciones:
- **Cancelar** la petición anterior con `AbortController`.
- Guardar un identificador de la última petición e ignorar respuestas viejas.
- Combinar con **debounce** para no lanzar una petición por tecla.

### Errores no manejados
Una promesa rechazada sin `catch` dispara el evento `unhandledrejection` y deja la interfaz en un estado roto (spinner eterno, datos a medias). Regla: **toda promesa termina en un manejo de error**, aunque sea mostrar "No se pudo cargar. Reintentar".

### Errores comunes
- `await` en un bucle para peticiones independientes.
- `forEach` con callbacks async.
- Olvidar `return` dentro de un `then`, rompiendo la cadena.
- No manejar el rechazo.
- Creer que `async` hace el código más rápido o que ejecuta en otro hilo: solo cambia **cómo esperas**.

### En resumen
**Un hilo, dos colas: primero todas las microtareas (promesas), luego una tarea (timers, eventos), y entre medias se pinta.** Usa `async/await` con `try/catch`, lanza en paralelo lo independiente con `Promise.all` y cancela lo que ya no sirve.
