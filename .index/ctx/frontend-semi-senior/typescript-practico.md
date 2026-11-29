# Subtema: TypeScript práctico [frontend-semi-senior/typescript-practico]
Tipos que aportan: inferencia, uniones y estrechamiento, genéricos, tipos de utilidad, unknown frente a any y validar en el borde (zod).

## TypeScript práctico

**TypeScript** añade tipos a JavaScript y los comprueba **al compilar**; en tiempo de ejecución desaparecen. Su valor está en detectar errores antes de que lleguen al usuario, documentar los contratos entre partes del código y permitir **refactorizaciones seguras**: cambias el tipo y el compilador te lista cada sitio afectado.

### Deja que infiera, anota en los bordes
No anotes todo. `const total = precios.reduce((a, b) => a + b, 0)` ya es `number`. Anota donde aporta:
- **Parámetros** de funciones (TypeScript no los infiere).
- **Retorno** de funciones públicas de un módulo: si cambias la implementación, el tipo actúa de contrato.
- **Props** de componentes.
- **Respuestas de API** (mejor, derivadas de un esquema; ver más abajo).

### type e interface
```ts
type Usuario = { id: string; nombre: string; email?: string };   // ? = opcional
interface Producto { id: string; precio: number; readonly sku: string }
```
Para objetos son casi equivalentes. `interface` se puede ampliar con `extends` y fusionar declaraciones; `type` permite uniones, intersecciones y tipos calculados. Elige una convención en el equipo y no le des más vueltas.

### Uniones y estrechamiento
Las **uniones** (`A | B`) modelan valores que pueden ser varias cosas. El **estrechamiento** es cómo TypeScript reduce la unión según tus comprobaciones:
```ts
function formatear(valor: string | number | null) {
  if (valor === null) return '—';
  if (typeof valor === 'number') return valor.toFixed(2); // aquí es number
  return valor.trim();                                     // aquí es string
}
```
Comprobaciones que estrechan: `typeof`, `instanceof`, `in` (`'email' in usuario`), igualdad con un literal y funciones guarda (`function esError(x): x is Error`).

### Uniones discriminadas: estados imposibles fuera
```ts
type Estado =
  | { tipo: 'cargando' }
  | { tipo: 'ok'; datos: Pedido[] }
  | { tipo: 'error'; mensaje: string };

function Vista({ estado }: { estado: Estado }) {
  switch (estado.tipo) {
    case 'cargando': return <Spinner />;
    case 'ok': return <Lista pedidos={estado.datos} />;   // datos solo existe aquí
    case 'error': return <Error texto={estado.mensaje} />;
    default: { const _exhaustivo: never = estado; return _exhaustivo; }
  }
}
```
Con un campo discriminante (`tipo`) cada rama conoce sus campos y el `never` final hace que el compilador **avise si añades un estado y olvidas tratarlo**. Compáralo con `{ cargando: boolean; datos?: Pedido[]; error?: string }`, que permite combinaciones absurdas (cargando con error y datos a la vez).

### Genéricos
Un **genérico** es un tipo con parámetro. Permite funciones y componentes reutilizables **sin perder información**:
```ts
function primero<T>(lista: T[]): T | undefined { return lista[0]; }
const p = primero([{ id: 1 }]);       // p: { id: number } | undefined

function porId<T extends { id: string }>(items: T[]): Record<string, T> {
  return Object.fromEntries(items.map((i) => [i.id, i]));
}
```
`extends` **restringe** qué se puede pasar. Un componente genérico: `function Lista<T>({ items, render }: { items: T[]; render: (i: T) => ReactNode })`.

### Tipos de utilidad
Derivan tipos de otros en lugar de duplicarlos:
| Utilidad | Hace |
|---|---|
| `Partial<T>` | todo opcional (formularios de edición) |
| `Required<T>` | todo obligatorio |
| `Pick<T, 'a' \| 'b'>` | solo esas claves |
| `Omit<T, 'id'>` | todas menos esas (crear sin id) |
| `Record<K, V>` | objeto con claves K y valores V |
| `ReturnType<typeof f>` | lo que devuelve una función |
| `Awaited<T>` | el valor dentro de una promesa |
| `NonNullable<T>` | quita `null` y `undefined` |

### any frente a unknown
- **`any`** apaga el compilador: todo vale y los errores se propagan en silencio a todo lo que toca. Es contagioso.
- **`unknown`** significa "no sé qué es": obliga a **comprobar** antes de usar. Úsalo para datos de origen incierto (`JSON.parse`, `catch (e)`, mensajes de `postMessage`).
- `as Tipo` (aserción) es decirle al compilador "confía en mí": no comprueba nada en ejecución. Úsalo poco y nunca para tapar un error que no entiendes.
- El operador `!` (`usuario!.nombre`) afirma que no es null: otro "confía en mí".

### Validar en el borde
Los tipos **no validan datos en ejecución**: si la API devuelve otra forma, TypeScript no se entera y el error aparece lejos, en un componente. Valida en el **borde** con un esquema y deriva el tipo de él:
```ts
import { z } from 'zod';
const PedidoSchema = z.object({
  id: z.string(),
  total: z.number().nonnegative(),
  estado: z.enum(['pendiente', 'pagado', 'enviado']),
  creado: z.coerce.date(),
});
type Pedido = z.infer<typeof PedidoSchema>;   // una sola fuente de verdad

const pedidos = z.array(PedidoSchema).parse(await r.json()); // falla aquí, con un mensaje claro
```
El mismo esquema sirve para validar formularios en el cliente y, si compartes código, en el servidor.

### Tipar React sin sufrir
```ts
type BotonProps = React.ComponentProps<'button'> & { variante?: 'primario' | 'secundario' };
function Boton({ variante = 'primario', ...resto }: BotonProps) { return <button data-variante={variante} {...resto} />; }

const [usuario, setUsuario] = useState<Usuario | null>(null);
const ref = useRef<HTMLInputElement>(null);
function onChange(e: React.ChangeEvent<HTMLInputElement>) { /* … */ }
```
`ComponentProps<'button'>` hereda todas las props nativas (incluidas las de accesibilidad) sin escribirlas a mano.

### Configuración
`"strict": true` desde el primer día (incluye `strictNullChecks`, que obliga a tratar `null`). Activarlo después en un proyecto grande cuesta semanas. Útiles además: `noUncheckedIndexedAccess` (acceder a `lista[i]` da `T | undefined`) y `exactOptionalPropertyTypes`.

### Errores comunes
- `any` para "salir del paso" y que se quede para siempre.
- Tipos escritos a mano para la API que se desincronizan del backend.
- `as` para callar al compilador.
- Anotarlo todo, incluso lo que se infiere, haciendo el código ruidoso.
- Booleanos sueltos (`cargando`, `error`) en vez de una unión discriminada.

### En resumen
**Infiere dentro, anota en los bordes, modela estados con uniones discriminadas, `unknown` en vez de `any`, y valida en ejecución con un esquema del que derivas el tipo.**

## Glosario usado
- API: Application Programming Interface. Contrato por el cual un programa expone funciones a otro.
- Promesa: Objeto que representa un valor futuro: pendiente, cumplida con un valor o rechazada con un error.
- Rama: Línea de desarrollo independiente en Git que luego se integra en otra.
- Componente: Pieza reutilizable de interfaz; en React, una función que recibe props y devuelve lo que se pinta.
- Props: Datos de solo lectura que un componente recibe de su padre.
- React: Librería para construir interfaces como funciones del estado, con componentes y reconciliación del DOM.
- TypeScript: Superconjunto de JavaScript con tipos estáticos que se comprueban al compilar y desaparecen en ejecución.
- Unión discriminada: Tipo que es una de varias formas, distinguidas por un campo común (p. ej. tipo: 'ok' | 'error').
- Estrechamiento: Cuando TypeScript reduce un tipo amplio a uno concreto tras una comprobación (if, switch, in).
- Genérico: Tipo o función con parámetros de tipo (T) que permite reutilizarla sin perder información de tipos.
- unknown: Tipo de TypeScript para valores de origen incierto: obliga a comprobarlos antes de usarlos (a diferencia de any).
- Tipo de utilidad: Tipos genéricos de TypeScript que derivan otros (Partial, Pick, Omit, Record, ReturnType, Awaited).

## Preguntas sugeridas al alumno
- (por-que) ¿Por qué los tipos de TypeScript no te protegen de una API que devuelve otra forma?
- (comparar) Compara any y unknown.
- (aplicar) Modela con tipos el estado de una petición para que «datos y error a la vez» sea imposible.
- (que-pasa-si) ¿Qué pasa si activas strict en un proyecto grande que nunca lo tuvo?
- (por-que) ¿Por qué no anotar el tipo de cada variable?
- (error-comun) Error común: duplicar a mano un tipo que ya existe en otro sitio.
- (por-que) ¿Qué ventaja tiene el caso default con never en un switch sobre una unión discriminada?
- (que-pasa-si) ¿Qué pasa si tipas la respuesta de la API con as Pedido[] y el backend cambia un campo?
