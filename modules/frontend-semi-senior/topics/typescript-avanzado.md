---
title: "TypeScript avanzado: tipos que modelan el dominio"
summary: Tipos mapeados y condicionales, keyof y typeof, satisfies, as const,
  tipos marcados (branded), sobrecargas y tsconfig estricto.
order: 2
section: lenguaje-y-modelo
status: done
requires:
  - typescript-practico
---

## TypeScript avanzado: tipos que modelan el dominio

Pasado lo básico, TypeScript permite **calcular tipos a partir de otros** y hacer que el compilador impida errores de dominio (mezclar un id de usuario con uno de pedido, olvidar una traducción, pasar una ruta que no existe). No se trata de hacer gimnasia de tipos: se trata de **una fuente de verdad** y de que los errores salten al escribir, no en producción.

### keyof, typeof e indexados
```ts
const RUTAS = { inicio: '/', perfil: '/perfil', pedidos: '/pedidos' } as const;
type NombreRuta = keyof typeof RUTAS;          // 'inicio' | 'perfil' | 'pedidos'
type Ruta = (typeof RUTAS)[NombreRuta];        // '/' | '/perfil' | '/pedidos'

function ir(nombre: NombreRuta) { location.href = RUTAS[nombre]; }
ir('perfl');  // ❌ error al compilar
```
- `typeof valor` obtiene el tipo de un **valor** existente.
- `keyof T` da la unión de sus claves.
- `T[K]` (tipo indexado) da el tipo de una propiedad.
- **`as const`** congela el objeto: los valores son literales (`'/perfil'`, no `string`) y `readonly`.
Así el objeto de configuración es la fuente de verdad y los tipos se derivan solos.

### satisfies: comprobar sin perder precisión
```ts
type Tema = Record<'primario' | 'fondo' | 'texto', `#${string}`>;
const tema = {
  primario: '#2952cc',
  fondo: '#ffffff',
  texto: '#1a1a1a',
} satisfies Tema;
tema.primario;   // tipo '#2952cc', no un string cualquiera
```
**`satisfies`** comprueba que el valor cumple el tipo (no falta ninguna clave, los colores empiezan por `#`) pero **conserva el tipo inferido**, más preciso. Con `const tema: Tema = …` perderías los literales.

### Tipos de plantilla literal
`` `#${string}` ``, `` `on${Capitalize<string>}` ``, `` `${Recurso}:${'leer' | 'escribir'}` `` construyen uniones de strings con forma. Útiles para permisos (`'pedidos:leer'`), nombres de eventos o claves de traducción.

### Tipos mapeados
Recorren las claves de un tipo y producen otro:
```ts
type Errores<T> = { [K in keyof T]?: string };            // un mensaje opcional por campo
type SoloLectura<T> = { readonly [K in keyof T]: T[K] };
type Setters<T> = { [K in keyof T as `set${Capitalize<string & K>}`]: (v: T[K]) => void };
// Setters<{ nombre: string }> → { setNombre: (v: string) => void }
```
`Partial`, `Readonly` y `Record` son tipos mapeados de la librería estándar.

### Tipos condicionales e infer
```ts
type Elemento<T> = T extends (infer U)[] ? U : T;   // Elemento<string[]> = string
type DatosDe<F> = F extends (...a: any[]) => Promise<infer R> ? R : never;
```
`A extends B ? X : Y` elige un tipo según otro; **`infer`** captura una parte. Sobre uniones se **distribuyen**: `Exclude<'a' | 'b' | 'c', 'a'>` da `'b' | 'c'`. Úsalos en utilidades compartidas, no en código de negocio del día a día.

### Tipos marcados (branded)
Dos ids que son `string` se mezclan sin que nadie lo note: `cancelar(usuarioId)` en vez de `cancelar(pedidoId)`. Un **tipo marcado** los distingue:
```ts
type Marca<T, M> = T & { readonly __marca: M };
type UsuarioId = Marca<string, 'UsuarioId'>;
type PedidoId = Marca<string, 'PedidoId'>;

const PedidoId = (s: string) => s as PedidoId;   // único sitio con "as": al validar la entrada
function cancelar(id: PedidoId) { /* … */ }
cancelar(usuario.id);   // ❌ error
```
En ejecución sigue siendo un string; solo cambia lo que acepta el compilador. Zod lo ofrece con `.brand<'PedidoId'>()`.

### Sobrecargas y funciones bien tipadas
```ts
function formatear(v: Date): string;
function formatear(v: number, moneda: string): string;
function formatear(v: Date | number, moneda?: string) { /* implementación */ }
```
Las **sobrecargas** describen combinaciones válidas de argumentos. Muchas veces una unión discriminada de opciones (`{ tipo: 'fecha', valor: Date } | { tipo: 'dinero', valor: number, moneda: string }`) es más clara.

### Exhaustividad en todo el dominio
Con `Record<Estado, …>` el compilador exige una entrada por estado:
```ts
type EstadoPedido = 'pendiente' | 'pagado' | 'enviado';
const ETIQUETA: Record<EstadoPedido, string> = { pendiente: 'Pendiente', pagado: 'Pagado', enviado: 'En camino' };
```
Si alguien añade `'devuelto'`, el compilador marca este objeto, el `switch` con `never` y cada sitio que olvidó el caso nuevo.

### Tipos desde la fuente
La mejor forma de no escribir tipos es **generarlos**:
- De un esquema (`z.infer`).
- De OpenAPI o GraphQL con un generador de código.
- De la base de datos con el ORM.
- De funciones existentes: `Parameters<typeof f>`, `ReturnType`, `Awaited`.

### tsconfig de un proyecto serio
```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "verbatimModuleSyntax": true,
    "moduleResolution": "bundler",
    "skipLibCheck": true
  }
}
```
`verbatimModuleSyntax` obliga a usar `import type` para lo que es solo tipo (el bundler lo elimina sin dudas). `skipLibCheck` acelera compilando sin revisar los `.d.ts` de las dependencias.

### Archivos de declaración
Un `.d.ts` describe tipos de código que no es TypeScript. Para una librería sin tipos: busca `@types/libreria`; si no existe, declara lo mínimo que usas (`declare module 'libreria' { export function x(a: string): number }`). Para variables globales o de entorno, amplía tipos existentes en un `.d.ts` del proyecto.

### Cuándo parar
Un tipo que nadie del equipo entiende es deuda. Señales: tipos condicionales anidados de 20 líneas en código de negocio, errores del compilador ilegibles, compilación lenta. Prefiere **tipos simples y explícitos** en el código de aplicación; reserva la magia para utilidades compartidas con tests de tipos.

### Errores comunes
- Duplicar a mano un tipo que se puede derivar (`keyof typeof`, `z.infer`).
- `const x: Tipo = …` cuando `satisfies` conservaría la precisión.
- Ids de distinto dominio intercambiables.
- Gimnasia de tipos en componentes de negocio.

### En resumen
**Deriva tipos de una fuente de verdad (`as const`, `keyof typeof`, esquemas), comprueba con `satisfies`, distingue ids con tipos marcados, haz exhaustivos los estados con `Record` y `never`, y no compliques más de lo que el equipo puede mantener.**
