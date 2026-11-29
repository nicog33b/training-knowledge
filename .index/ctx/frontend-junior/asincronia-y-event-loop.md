# Subtema: Asincronía: event loop, promesas y async/await [frontend-junior/asincronia-y-event-loop]
Cómo JavaScript hace varias cosas con un solo hilo: pila, cola de tareas y microtareas; promesas, async/await, paralelismo y manejo de errores.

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

## Subtemas relacionados (solo resumen; el cuerpo con leer_subtema)
- javascript-esencial: JavaScript esencial: valores, ámbito y closures — Tipos y comparación, coerción, let/const, ámbito de bloque, hoisting, funciones como valores, closures y referencias frente a copias. [secciones: JavaScript esencial: valores, ámbito y closures · Tipos: primitivos y objetos · Números · Comparar: === siempre · Declarar variables · Ámbito y hoisting · Funciones como valores · Closures · Errores y excepciones · Modo estricto · Errores comunes · En resumen]

## Glosario usado
- Event loop: Mecanismo que, cuando la pila queda vacía, ejecuta las microtareas pendientes y luego la siguiente tarea, dejando pintar entre medias.
- Promesa: Objeto que representa un valor futuro: pendiente, cumplida con un valor o rechazada con un error.
- Microtarea: Callback de alta prioridad (then de promesas, código tras await) que se ejecuta antes de la siguiente tarea.
- async/await: Sintaxis para escribir código con promesas como si fuera secuencial; await pausa la función, no el hilo.
- Debounce: Esperar a que pare una ráfaga de eventos (p. ej. teclear) antes de ejecutar la acción.
- Paint: Fase en la que el navegador rellena los píxeles de cada caja (texto, colores, bordes, sombras).
- Callback: Función que se pasa a otra para que la llame más tarde, por ejemplo cuando termina una operación o llega un evento.
- Pila de llamadas: Registro de las funciones que se están ejecutando, una dentro de otra; el event loop espera a que quede vacía.

## Preguntas sugeridas al alumno
- (por-que) ¿Por qué setTimeout(fn, 0) no se ejecuta inmediatamente?
- (aplicar) ¿En qué orden se imprime: log('A'); setTimeout(()=>log('B')); Promise.resolve().then(()=>log('C')); log('D')?
- (comparar) Compara Promise.all y Promise.allSettled.
- (que-pasa-si) ¿Qué pasa si haces await dentro de un for para 10 peticiones independientes?
- (por-que) ¿Por qué await no bloquea la página?
- (error-comun) Error común: no manejar el error de una promesa.
- (que-pasa-si) ¿Qué pasa si usas ids.forEach(async (id) => await guardar(id)) y luego muestras 'Guardado'?
- (aplicar) Explica la condición de carrera de un buscador y dos formas de evitarla.

## Simulaciones del subtema
- clasificar: ¿Tarea o microtarea?
