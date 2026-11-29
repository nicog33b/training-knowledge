# Subtema: Depurar con DevTools [frontend-junior/depuracion-con-devtools]
Elements, Console, Network, Sources con breakpoints y la pestaña de rendimiento: un método para encontrar el fallo en vez de adivinar.

## Depurar con DevTools

Depurar no es probar cosas al azar hasta que funcione: es un **método** para encontrar dónde está la diferencia entre lo que esperas y lo que pasa. Las herramientas de desarrollo del navegador (DevTools, F12) te dan todo lo necesario.

### El método
1. **Reproduce** el fallo de forma fiable. Apunta los pasos exactos.
2. **Lee el mensaje de error** completo y la pila (*stack trace*): dice qué falló y en qué línea.
3. **Formula una hipótesis**: "creo que `usuario` llega `undefined` porque la API devuelve `user`".
4. **Compruébala** con una sola observación (un breakpoint, un log, la pestaña Network).
5. **Acota**: divide el problema a la mitad hasta encontrar el punto exacto.
6. **Arregla la causa**, no el síntoma, y añade un test si es posible.

### Leer errores
```
TypeError: Cannot read properties of undefined (reading 'nombre')
    at Tarjeta (Tarjeta.jsx:12:23)
    at renderWithHooks (react-dom.development.js:…)
```
- **Tipo**: `TypeError` (usar algo como lo que no es), `ReferenceError` (variable que no existe), `SyntaxError` (código mal escrito).
- **Mensaje**: intentaste leer `.nombre` de algo `undefined`.
- **Pila**: la primera línea **tuya** (`Tarjeta.jsx:12`) es donde empezar. Las del framework casi nunca son el problema.
Los **source maps** hacen que veas tu código original aunque el navegador ejecute el compilado.

### Console: más que console.log
- `console.log({ usuario, carrito })`: con llaves ves el **nombre** de cada variable.
- `console.table(lista)`: arrays de objetos como tabla.
- `console.error` / `console.warn`: se distinguen y se filtran.
- `console.trace()`: quién llamó a esta función.
- En la consola puedes ejecutar código: `$0` es el elemento seleccionado en Elements.
- Ojo: un objeto en consola se muestra **como está ahora**, no como estaba al hacer el log. Para una foto, `console.log(structuredClone(obj))`.
Y **borra los logs** antes del PR.

### Sources: breakpoints
Un breakpoint **pausa** la ejecución en una línea y te deja ver **todas** las variables en ese momento.
- Clic en el número de línea, o escribe `debugger;` en el código.
- **Breakpoint condicional**: pausa solo si `id === 42`.
- Avanzar: **step over** (siguiente línea), **step into** (entra en la función), **step out** (sale).
- Panel **Scope**: variables locales y de la closure. **Watch**: expresiones que quieres vigilar. **Call stack**: cómo llegaste ahí.
- **Pausar en excepciones**: se detiene justo donde se lanza el error, incluso si alguien lo captura.
- Breakpoints de eventos (por ejemplo, en todos los `click`) y de **cambios del DOM** (clic derecho en el elemento → Break on → atributo modificado): descubren qué código está cambiando algo.

### Elements: HTML y CSS en vivo
- Inspecciona un elemento (clic derecho → Inspeccionar) y mira el **DOM real**, no tu HTML original.
- Panel Styles: reglas que aplican, cuáles están **tachadas** y de qué archivo vienen. Edita valores en vivo para probar.
- **Computed**: el valor final y el diagrama del box model.
- Fuerza estados `:hover`, `:focus`, `:focus-visible` para depurar estilos.
- Insignias `flex` y `grid` dibujan las líneas del layout.
- El panel **Accessibility** muestra el rol y el nombre accesible de cada elemento.

### Network: lo que pasa por la red
- Cada petición con método, estado, tamaño y tiempo. Filtra por `Fetch/XHR` para ver solo la API.
- En cada petición: cabeceras enviadas y recibidas, **payload** (lo que mandaste) y **response** (lo que llegó). Así sabes si el fallo es del frontend o del backend.
- **Throttling** ("Slow 4G") para ver tu app con mala red.
- "Disable cache" mientras DevTools está abierto.
- Clic derecho → "Copy as cURL" para reproducir una petición fuera del navegador o pasársela a quien lleva el backend.

### Application y Performance
- **Application**: `localStorage`, `sessionStorage`, cookies, IndexedDB, service workers. Puedes ver, editar y borrar.
- **Performance**: graba una interacción y muestra qué hizo el hilo principal. Las **tareas largas** salen marcadas en rojo. Lo usarás a fondo con INP.
- **Lighthouse**: auditoría automática de rendimiento, accesibilidad, buenas prácticas y SEO. Una pista, no la verdad: mide en tu máquina, no en los usuarios.

### Técnicas que funcionan
- **Bisección**: comenta la mitad del código sospechoso, o usa `git bisect` para encontrar qué commit introdujo el fallo.
- **Caso mínimo**: reproduce el error en lo más pequeño posible; muchas veces al hacerlo ves la causa.
- **Explícalo en voz alta** (el "patito de goma"): al contar paso a paso qué debería pasar, aparece la suposición falsa.
- Comprueba lo obvio: ¿estoy editando el archivo que se ejecuta? ¿recargué? ¿hay caché?

### Pedir ayuda bien
Tras un tiempo razonable atascado (por ejemplo 30–60 minutos), pide ayuda con: qué intentas hacer, pasos para reproducir, qué esperabas, qué pasa (mensaje de error completo) y **qué probaste ya**. Esa pregunta se responde en minutos.

### Errores comunes
- Cambiar código al azar sin hipótesis.
- Ignorar el mensaje de error o leer solo la primera palabra.
- Llenar el código de `console.log` y olvidarlos en el PR.
- Culpar al backend sin mirar Network.

### En resumen
**Reproduce → lee el error → hipótesis → una observación (breakpoint, Network, Elements) → acota → arregla la causa.** DevTools es tu laboratorio: aprende a moverte por Elements, Console, Sources y Network.

## Glosario usado
- API: Application Programming Interface. Contrato por el cual un programa expone funciones a otro.
- PR: Pull request: propuesta de cambio de código que otros revisan y prueban antes de integrarla a la rama principal.
- Box model: Cada elemento es una caja de contenido + padding + border + margin; box-sizing decide qué mide width.
- DOM: Árbol de objetos que representa la página y que JavaScript puede leer y modificar.
- Closure: Función que recuerda las variables del ámbito donde se creó aunque ese ámbito haya terminado.
- Ámbito: Zona del código donde una variable existe y es accesible.
- Hilo principal: Hilo del navegador donde corre el JavaScript de la página y que además pinta y responde a la interacción.
- Commit: Instantánea de cambios en Git con autor, fecha y mensaje.
- SEO: Optimización para buscadores: que las páginas se entiendan e indexen bien.
- Pila de llamadas: Registro de las funciones que se están ejecutando, una dentro de otra; el event loop espera a que quede vacía.
- Stack trace: Lista de llamadas que llevó hasta un error, con archivo y línea; la primera línea de tu código es donde empezar.
- IndexedDB: Base de datos asíncrona del navegador, con índices y transacciones, para mucho volumen o uso sin conexión.
- Cookie: Dato pequeño que el navegador guarda por dominio y envía en cada petición a ese dominio; se usa sobre todo para la sesión.
- DevTools: Herramientas del navegador (F12) para inspeccionar el DOM y el CSS, la consola, la red, depurar y medir rendimiento.
- Breakpoint: Marca que pausa la ejecución en una línea para ver variables y avanzar paso a paso; también condicional o por evento.
- git bisect: Búsqueda binaria en la historia de commits para encontrar cuál introdujo un fallo.
- Nombre accesible: Texto con el que las tecnologías de apoyo anuncian un elemento (de su label, contenido, alt o aria-label).
- INP: Latencia de las interacciones hasta el siguiente pintado durante toda la visita; bueno ≤ 200 ms. Sustituyó a FID en 2024.
- Source map: Archivo que relaciona el código generado con el original para depurar y leer errores.
- Lighthouse: Herramienta de laboratorio que audita rendimiento, accesibilidad y buenas prácticas de una página.

## Preguntas sugeridas al alumno
- (comparar) ¿Por qué un breakpoint suele ser mejor que llenar el código de console.log?
- (aplicar) El error dice TypeError: Cannot read properties of undefined (reading 'nombre'). ¿Cómo empiezas?
- (que-pasa-si) ¿Qué pasa si haces console.log(obj) y luego el código modifica obj?
- (aplicar) ¿Cómo descubres qué código está cambiando un atributo de un elemento?
- (por-que) ¿Cómo compruebas si un fallo es del frontend o del backend?
- (error-comun) Error común: pedir ayuda solo con 'no funciona'.

## Herramientas del curso en este subtema
- checklist: Depurar paso a paso — El método para encontrar un fallo con DevTools en lugar de probar cosas al azar.
