# Subtema: JavaScript esencial: valores, ámbito y closures [frontend-junior/javascript-esencial]
Tipos y comparación, coerción, let/const, ámbito de bloque, hoisting, funciones como valores, closures y referencias frente a copias.

## JavaScript esencial: valores, ámbito y closures

Antes de frameworks, conviene dominar cómo JavaScript guarda valores, compara y decide **qué variable existe dónde**. Casi todos los bugs "raros" de React o de los eventos vienen de aquí.

### Tipos: primitivos y objetos
- **Primitivos**: `string`, `number`, `boolean`, `null`, `undefined`, `bigint`, `symbol`. Son **inmutables** y se copian **por valor**.
- **Objetos** (incluidos arrays, funciones, fechas): la variable guarda una **referencia**.
```js
const a = { n: 1 };
const b = a;      // no copia: b apunta al mismo objeto
b.n = 2;
console.log(a.n); // 2
```
- Copia **superficial**: `{ ...obj }`, `[...arr]`, `Object.assign`. Solo copia el primer nivel; los objetos anidados siguen compartidos.
- Copia **profunda**: `structuredClone(obj)` (no copia funciones).
- Dos objetos distintos nunca son iguales: `{} === {}` es `false`, porque se comparan **referencias**.

`typeof` ayuda a comprobar tipos, con trampas conocidas: `typeof null === 'object'` y `typeof []` es `'object'` (usa `Array.isArray`).

### Números
- Solo hay un tipo `number` (coma flotante de 64 bits): `0.1 + 0.2 === 0.30000000000000004`. Para dinero, trabaja en **céntimos enteros** o con una librería decimal.
- `NaN` ("no es un número") no es igual ni a sí mismo: usa `Number.isNaN(x)`.
- `Number('12px')` es `NaN`; `parseInt('12px', 10)` es 12.

### Comparar: === siempre
- **`===`** compara sin convertir tipos. **`==`** convierte y da sorpresas: `0 == ''`, `null == undefined`, `'1' == 1` son `true`.
- **Falsy**: `false`, `0`, `''`, `null`, `undefined`, `NaN` (y `0n`). Todo lo demás es truthy, incluidos `[]` y `{}`.
- `||` usa el valor de la derecha si el de la izquierda es falsy; **`??`** solo si es `null` o `undefined`:
```js
const cantidad = 0;
cantidad || 10;  // 10  ← ¡error si 0 era válido!
cantidad ?? 10;  // 0
```

### Declarar variables
- **`const`** por defecto, **`let`** si vas a reasignar, **nunca `var`**.
- `const` impide **reasignar**, no **mutar**: `const lista = []; lista.push(1)` es válido.
- `var` tiene ámbito de función y se "eleva" (hoisting) con valor `undefined`: produce bugs difíciles de ver.

### Ámbito y hoisting
El **ámbito** decide dónde existe una variable.
- `let` y `const` tienen **ámbito de bloque**: solo existen dentro de las `{ }` donde se declaran.
- **Ámbito léxico**: una función ve las variables del lugar **donde se escribió**, no de donde se llama.
- Las declaraciones `function nombre() {}` se elevan completas (se pueden llamar antes de su línea). `let`/`const` también se elevan, pero usarlas antes de declararlas lanza un error: la **zona muerta temporal**.

### Funciones como valores
Las funciones son valores: se guardan en variables, se pasan como argumento y se devuelven.
```js
const doble = (x) => x * 2;              // función flecha
[1, 2, 3].map(doble);                    // [2, 4, 6]
setTimeout(() => console.log('ya'), 500); // callback
```
- Parámetros por defecto y resto: `function saludar(nombre = 'invitado', ...otros) {}`.
- Prefiere **funciones puras** (misma entrada → misma salida, sin efectos secundarios): son fáciles de probar y de entender.

### Closures
Una **closure** es una función que **recuerda las variables de su ámbito** aunque ese ámbito ya haya terminado:
```js
function crearContador() {
  let n = 0;                // privada: nadie de fuera puede tocarla
  return () => ++n;
}
const c = crearContador();
c(); c();                   // 2
```
Están en todas partes: manejadores de eventos, `setTimeout`, módulos, hooks de React. Permiten **estado privado** y **funciones configuradas** (`const sumar5 = crearSumador(5)`).

El lado peligroso: la closure recuerda **la variable que vio**. El ejemplo clásico:
```js
for (var i = 0; i < 3; i++) setTimeout(() => console.log(i)); // 3, 3, 3
for (let i = 0; i < 3; i++) setTimeout(() => console.log(i)); // 0, 1, 2
```
Con `var` hay **una sola** `i` compartida; con `let` cada vuelta tiene la suya. En React verás la versión moderna de este problema: un callback que usa un valor de estado **viejo** (closure obsoleta).

### Errores y excepciones
```js
try {
  const datos = JSON.parse(texto);
} catch (error) {
  console.error('JSON inválido', error);
} finally {
  ocultarSpinner();
}
```
- Lanza **objetos `Error`** (`throw new Error('motivo')`), no strings: así tienes la pila de llamadas.
- Captura solo donde puedas **hacer algo** con el error (reintentar, mostrar un mensaje); si no, deja que suba.

### Modo estricto
Los **módulos ES** y las clases funcionan siempre en modo estricto: asignar a una variable no declarada lanza error en lugar de crear una global. Es lo que quieres.

### Errores comunes
- `==` en comparaciones.
- `||` para valores por defecto cuando 0 o `''` son válidos.
- Creer que `const b = a` copia un objeto.
- Mutar un objeto recibido y sorprender a quien lo pasó.
- Sumar decimales para dinero.

### En resumen
**Primitivos por valor, objetos por referencia; `===` y `??`; `const`/`let` con ámbito de bloque; y las closures recuerdan variables, no valores congelados.**

## Glosario usado
- Closure: Función que recuerda las variables del ámbito donde se creó aunque ese ámbito haya terminado.
- Ámbito: Zona del código donde una variable existe y es accesible.
- Hoisting: Comportamiento por el que las declaraciones se procesan antes de ejecutar el código de su ámbito.
- Zona muerta temporal: Tramo entre el inicio del bloque y la declaración de un let/const en el que usar la variable lanza un error.
- Falsy: Valores que se tratan como false en una condición: false, 0, "", null, undefined y NaN; el resto son truthy.
- Función pura: Función que con la misma entrada devuelve siempre la misma salida y no produce efectos secundarios.
- Callback: Función que se pasa a otra para que la llame más tarde, por ejemplo cuando termina una operación o llega un evento.
- Pila de llamadas: Registro de las funciones que se están ejecutando, una dentro de otra; el event loop espera a que quede vacía.
- Hook: Función de React que empieza por use (useState, useEffect…) y solo se llama en el nivel superior del componente.
- Módulos ES: Sistema estándar de módulos de JavaScript con import/export estáticos.
- React: Librería para construir interfaces como funciones del estado, con componentes y reconciliación del DOM.
- useEffect: Hook de React para sincronizar un componente con un sistema externo, con dependencias y función de limpieza.

## Preguntas sugeridas al alumno
- (por-que) ¿Por qué `const lista = []; lista.push(1)` no da error?
- (que-pasa-si) ¿Qué pasa al hacer `const b = a` con un objeto y luego cambiar `b.nombre`?
- (comparar) Compara `||` y `??` para valores por defecto.
- (aplicar) Explica qué es una closure con un ejemplo.
- (por-que) ¿Por qué no usar var?
- (error-comun) Error común: comparar con `==`.
- (por-que) ¿Por qué 0.1 + 0.2 no da 0.3 y cómo manejas dinero en JavaScript?
- (aplicar) ¿Qué imprime for (var i = 0; i < 3; i++) setTimeout(() => console.log(i)) y por qué cambia con let?
