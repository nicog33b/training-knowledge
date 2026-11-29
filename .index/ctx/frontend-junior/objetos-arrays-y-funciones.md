# Subtema: Objetos, arrays y funciones [frontend-junior/objetos-arrays-y-funciones]
map, filter, reduce y compañía, desestructuración, spread, inmutabilidad, this, clases y optional chaining: el JavaScript del día a día.

## Objetos, arrays y funciones

El JavaScript del día a día es **transformar datos**: una respuesta de la API llega como array de objetos y hay que filtrarla, ordenarla, agruparla y pintarla. Estas herramientas hacen ese trabajo en pocas líneas y sin mutar.

### Objetos
```js
const usuario = { nombre: 'Ana', edad: 31, direccion: { ciudad: 'Lima' } };
usuario.nombre;              // acceso por punto
usuario['edad'];             // acceso por clave dinámica
const clave = 'nombre';
const copia = { ...usuario, edad: 32 };   // copia + cambio
Object.keys(usuario);        // ['nombre', 'edad', 'direccion']
Object.entries(usuario);     // [['nombre','Ana'], …]
```
- **Shorthand**: `{ nombre, edad }` en lugar de `{ nombre: nombre, edad: edad }`.
- **Claves calculadas**: `{ [clave]: valor }`.
- **Optional chaining** `?.`: `usuario.direccion?.ciudad` devuelve `undefined` en vez de romper si `direccion` no existe. También `fn?.()` y `arr?.[0]`.
- Para mapas con claves que no son strings o que cambian mucho, usa **`Map`**; para listas sin duplicados, **`Set`** (`[...new Set(ids)]` elimina repetidos).

### Desestructuración
```js
const { nombre, edad = 18, direccion: { ciudad } } = usuario;
const [primero, , tercero, ...resto] = lista;
function Tarjeta({ titulo, subtitulo = '' }) { /* … */ }
```
Extrae lo que necesitas, con valores por defecto, y es la forma habitual de recibir **props** en React.

### Spread y rest
- **Spread** (`...`) **expande**: `[...a, ...b]` une arrays; `{ ...base, ...cambios }` mezcla objetos (gana el último).
- **Rest** (`...`) **recoge**: `function sumar(...numeros)`, `const { id, ...resto } = obj`.

### Métodos de arrays que debes dominar
| Método | Devuelve | Para |
|---|---|---|
| `map(fn)` | array nuevo, mismo largo | transformar cada elemento |
| `filter(fn)` | array nuevo, ≤ largo | quedarte con los que cumplen |
| `find(fn)` / `findIndex` | el primero / su índice | buscar uno |
| `some(fn)` / `every(fn)` | boolean | ¿alguno? / ¿todos? |
| `reduce(fn, inicial)` | cualquier valor | acumular (sumar, agrupar) |
| `includes(x)` | boolean | ¿está? |
| `flatMap(fn)` | array aplanado | mapear y aplanar un nivel |
| `toSorted`, `toReversed`, `with` | array **nuevo** | ordenar/invertir/cambiar sin mutar |

Ejemplo resuelto: total de pedidos pagados por cliente.
```js
const pedidos = [
  { cliente: 'ana', total: 30, pagado: true },
  { cliente: 'luis', total: 20, pagado: false },
  { cliente: 'ana', total: 15, pagado: true },
];
const porCliente = pedidos
  .filter((p) => p.pagado)
  .reduce((acc, p) => ({ ...acc, [p.cliente]: (acc[p.cliente] ?? 0) + p.total }), {});
// { ana: 45 }
```
Para agrupar también existe `Object.groupBy(pedidos, (p) => p.cliente)`.

### Mutar o no mutar
- **Mutan**: `push`, `pop`, `splice`, `sort`, `reverse`, asignar `obj.x = …`.
- **No mutan**: `map`, `filter`, `slice`, `concat`, spread, `toSorted`, `toSpliced`.
- `sort()` además **ordena como texto** por defecto: `[10, 9, 1].sort()` da `[1, 10, 9]`. Pasa un comparador: `toSorted((a, b) => a - b)`; para textos, `a.localeCompare(b)`.

Preferir no mutar hace el código más predecible y es **obligatorio en React**: React detecta cambios comparando referencias, y si mutas el mismo array no se entera.

### this, en lo justo
`this` depende de **cómo se llama** la función, no de dónde se escribe:
```js
const obj = { n: 1, ver() { return this.n; } };
obj.ver();             // 1
const suelta = obj.ver;
suelta();              // undefined (o error): se perdió el this
```
- Las **funciones flecha no tienen `this` propio**: usan el del entorno. Por eso son cómodas en callbacks.
- Al pasar un método como callback, envuélvelo: `boton.addEventListener('click', () => obj.ver())`.

### Clases
```js
class Carrito {
  #items = [];                      // campo privado
  agregar(item) { this.#items.push(item); }
  get total() { return this.#items.reduce((s, i) => s + i.precio, 0); }
}
```
Útiles para modelar algo con estado y comportamiento. En frontend moderno se usan menos que las funciones y los objetos simples; no conviertas todo en clase.

### Funciones de orden superior
Una función que **recibe o devuelve funciones**: `map`, `addEventListener`, un `debounce`. Te permiten separar el "qué" del "cómo":
```js
const porCampo = (campo) => (a, b) => a[campo].localeCompare(b[campo]);
usuarios.toSorted(porCampo('nombre'));
```

### JSON
`JSON.stringify(obj)` convierte a texto y `JSON.parse(texto)` vuelve a objeto. Pierde funciones, `undefined` y convierte fechas en strings: al leer una fecha de una API tienes que hacer `new Date(texto)`.

### Errores comunes
- `forEach` para construir un array nuevo (usa `map`/`filter`).
- `sort()` sin comparador en números.
- Mutar el estado y esperar que la interfaz se actualice.
- Encadenar `?.` en todas partes para esconder datos que **deberían** existir: mejor validar y fallar claro.

### En resumen
**`map`, `filter`, `find`, `reduce`, desestructuración y spread** cubren el 90 % de las transformaciones. **No mutes**: crea copias nuevas. Y recuerda que `this` depende de cómo se llama la función.

## Subtemas relacionados (solo resumen; el cuerpo con leer_subtema)
- javascript-esencial: JavaScript esencial: valores, ámbito y closures — Tipos y comparación, coerción, let/const, ámbito de bloque, hoisting, funciones como valores, closures y referencias frente a copias. [secciones: JavaScript esencial: valores, ámbito y closures · Tipos: primitivos y objetos · Números · Comparar: === siempre · Declarar variables · Ámbito y hoisting · Funciones como valores · Closures · Errores y excepciones · Modo estricto · Errores comunes · En resumen]

## Glosario usado
- API: Application Programming Interface. Contrato por el cual un programa expone funciones a otro.
- JSON: Formato de texto para datos estructurados (objetos, listas, números, cadenas) que entienden casi todos los lenguajes.
- Optional chaining: Operador ?. que devuelve undefined en vez de lanzar un error si la parte anterior es null o undefined.
- Desestructuración: Sintaxis para extraer propiedades de un objeto o elementos de un array en variables, con valores por defecto.
- Spread: Operador ... que expande un array u objeto (spread) o recoge el resto de elementos en uno nuevo (rest).
- Inmutabilidad: No modificar un valor existente sino crear uno nuevo con los cambios; React depende de ello para detectar cambios.
- Función de orden superior: Función que recibe o devuelve otras funciones, como map, addEventListener o debounce.
- Callback: Función que se pasa a otra para que la llame más tarde, por ejemplo cuando termina una operación o llega un evento.
- Props: Datos de solo lectura que un componente recibe de su padre.
- React: Librería para construir interfaces como funciones del estado, con componentes y reconciliación del DOM.

## Preguntas sugeridas al alumno
- (por-que) ¿Por qué en React no debes usar push para añadir un elemento al estado?
- (error-comun) ¿Qué devuelve [10, 9, 1].sort() y cómo lo ordenas bien?
- (comparar) Compara map, filter y reduce con un ejemplo de carrito.
- (que-pasa-si) ¿Qué pasa al pasar obj.metodo como callback a addEventListener si el método usa this?
- (aplicar) Desestructura id, nombre y el resto de un objeto usuario, con nombre por defecto 'Anónimo'.
- (error-comun) ¿Por qué abusar de optional chaining (a?.b?.c?.d) puede esconder bugs?
