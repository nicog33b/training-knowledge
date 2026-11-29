# Subtema: Hooks y composición de componentes [frontend-semi-senior/hooks-y-composicion]
useRef, useReducer, useMemo, useCallback, custom hooks, children y composición, componentes compuestos y cuándo sobra memorizar.

## Hooks y composición de componentes

Con `useState` y `useEffect` se puede hacer casi todo, pero código mantenible pide conocer el resto de hooks y, sobre todo, **componer bien**: muchos problemas que parecen de rendimiento o de "prop drilling" se resuelven reorganizando componentes.

### Las reglas de los hooks
1. Llámalos **solo en el nivel superior** del componente o de otro hook (nunca en `if`, bucles ni callbacks). React identifica cada hook por su **orden de llamada**.
2. Llámalos solo desde **componentes o custom hooks**.
El plugin de ESLint `react-hooks` lo comprueba, junto con las dependencias de los efectos: tenlo activo.

### useRef: memoria que no re-renderiza
```jsx
const inputRef = useRef(null);
<input ref={inputRef} />;
inputRef.current.focus();                 // acceder al DOM

const intentos = useRef(0);
intentos.current++;                        // valor que persiste entre renders sin provocar render
```
- Un ref es una caja `{ current }` que **persiste** entre renders; cambiarla **no** re-renderiza.
- Usos: acceder al DOM (foco, medir, scroll), guardar ids de temporizadores, instancias de librerías no-React.
- No leas ni escribas refs **durante el render** (salvo inicializarlos): el render debe ser puro.
- En React 19, `ref` se pasa como una prop normal a tus componentes (antes hacía falta `forwardRef`).

### useReducer: lógica de estado en un sitio
```jsx
function carritoReducer(estado, accion) {
  switch (accion.tipo) {
    case 'agregar': return { ...estado, items: [...estado.items, accion.item] };
    case 'quitar': return { ...estado, items: estado.items.filter((i) => i.id !== accion.id) };
    case 'vaciar': return { ...estado, items: [] };
    default: throw new Error(`acción desconocida: ${accion.tipo}`);
  }
}
const [estado, dispatch] = useReducer(carritoReducer, { items: [] });
dispatch({ tipo: 'agregar', item });
```
Cuando varias piezas de estado cambian juntas o hay muchas transiciones, un **reducer** (función pura `(estado, acción) → nuevo estado`) concentra la lógica, es fácil de **testear** sin React y documenta qué puede pasar. Con TypeScript, las acciones son una unión discriminada.

### useMemo y useCallback
- `useMemo(() => calcular(a, b), [a, b])` **memoriza un valor** calculado: solo recalcula si cambian las dependencias.
- `useCallback(fn, [deps])` memoriza **una función** (es `useMemo(() => fn, deps)`).
Sirven para dos cosas: evitar un **cálculo caro** repetido, y mantener la **misma referencia** para un hijo envuelto en `memo` o para la dependencia de un efecto. Fuera de eso, solo añaden ruido y coste.
**React Compiler** (estable desde finales de 2025) memoriza automáticamente componentes y valores en el build: en proyectos que lo usan, casi no hace falta escribir `useMemo`/`useCallback` a mano. Aun así necesitas entender qué es una referencia estable.

### useId, useContext y compañía
- `useId()` genera ids únicos y estables para enlazar `label` y `aria-describedby` en componentes reutilizables (no uses `Math.random`).
- `useContext(Contexto)` lee el valor del provider más cercano.
- `useSyncExternalStore` suscribe a una fuente externa (un store, `matchMedia`, `navigator.onLine`) de forma segura.
- `useTransition` y `useDeferredValue`: marcan actualizaciones como no urgentes (ver "Rendimiento en React").
- `useOptimistic` y `useActionState` (React 19): para acciones y formularios (ver "Formularios en React").

### Custom hooks: reutilizar lógica, no estado
```jsx
function useMediaQuery(query) {
  const subscribe = useCallback((cb) => {
    const m = matchMedia(query);
    m.addEventListener('change', cb);
    return () => m.removeEventListener('change', cb);
  }, [query]);
  return useSyncExternalStore(subscribe, () => matchMedia(query).matches, () => false);
}
const esMovil = useMediaQuery('(max-width: 40rem)');
```
- Un **custom hook** es una función que empieza por `use` y llama a otros hooks.
- Comparte **lógica**; cada componente que lo usa tiene **su propio estado**.
- Nómbralo por **lo que hace** para quien lo usa (`useOnlineStatus`, `useDebouncedValue`), no por cómo lo hace (`useEffectWithTimeout`).
- Si no llama a ningún hook, es una función normal: no le pongas `use`.

### Composición: children y slots
El "prop drilling" (pasar props por cinco niveles que no las usan) muchas veces se resuelve pasando **componentes ya construidos**:
```jsx
// Antes: Pagina → Layout → Barra → MenuUsuario recibe usuario en cada nivel
// Después:
<Layout barra={<Barra acciones={<MenuUsuario usuario={usuario} />} />}>
  <Contenido />
</Layout>
```
`Layout` y `Barra` no necesitan saber nada del usuario: reciben **huecos** (`children`, `barra`, `acciones`). Además, si el estado vive en un padre y los hijos llegan como `children`, esos hijos **no se re-renderizan** cuando el padre cambia su estado.

### Componentes compuestos
Para piezas con partes que cooperan (pestañas, acordeón, menú), en lugar de un componente con 20 props:
```jsx
<Pestanas defaultValue="datos">
  <Pestanas.Lista>
    <Pestanas.Tab value="datos">Datos</Pestanas.Tab>
    <Pestanas.Tab value="envio">Envío</Pestanas.Tab>
  </Pestanas.Lista>
  <Pestanas.Panel value="datos">…</Pestanas.Panel>
  <Pestanas.Panel value="envio">…</Pestanas.Panel>
</Pestanas>
```
El padre guarda el estado en un **context privado** y las partes lo leen. Quien usa el componente controla el marcado y el orden; el componente controla el comportamiento y la accesibilidad. Es el patrón de librerías como Radix o React Aria.

### Controlado o no controlado
Un componente reutilizable puede aceptar `value` + `onChange` (**controlado**: el padre manda) o `defaultValue` (**no controlado**: guarda su propio estado). Los buenos componentes soportan ambos. No cambies de uno a otro durante la vida del componente.

### Errores comunes
- `useMemo`/`useCallback` en todo "por si acaso".
- Custom hooks que esconden efectos con dependencias incorrectas.
- Context para estado que cambia en cada tecla: re-renderiza a todos los consumidores.
- Componentes con decenas de props booleanas (`mostrarIcono`, `esGrande`, `sinBorde`) en vez de composición.
- Usar refs para datos que deberían provocar render.

### En resumen
**Refs para lo que persiste sin pintar, reducers para lógica de estado con muchas transiciones, memorización solo cuando se mide (o con React Compiler), custom hooks para compartir lógica y composición (children, slots, componentes compuestos) antes que props infinitas.**

## Subtemas relacionados (solo resumen; el cuerpo con leer_subtema)
- react-modelo-mental: El modelo mental de React — UI = f(estado): render y commit, props y estado, inmutabilidad, keys, dónde vive el estado y qué provoca un re-render. [secciones: El modelo mental de React · Render y commit · Props, estado y context · El estado es una foto · Inmutabilidad · Identidad: posición y key · Dónde vive el estado · Qué provoca un re-render · Componentes de servidor y cliente (vista rápida) · Errores comunes · En resumen]

## Glosario usado
- ARIA: Atributos (role, aria-label, aria-expanded…) que añaden semántica cuando HTML no alcanza; mal usados empeoran la accesibilidad.
- DOM: Árbol de objetos que representa la página y que JavaScript puede leer y modificar.
- Foco: Indicador del elemento que recibe la entrada del teclado; debe verse siempre.
- Función pura: Función que con la misma entrada devuelve siempre la misma salida y no produce efectos secundarios.
- Callback: Función que se pasa a otra para que la llame más tarde, por ejemplo cuando termina una operación o llega un evento.
- ESLint: Herramienta que analiza el código y avisa de errores probables y malas prácticas según reglas configurables.
- Componente: Pieza reutilizable de interfaz; en React, una función que recibe props y devuelve lo que se pinta.
- Hook: Función de React que empieza por use (useState, useEffect…) y solo se llama en el nivel superior del componente.
- Props: Datos de solo lectura que un componente recibe de su padre.
- React: Librería para construir interfaces como funciones del estado, con componentes y reconciliación del DOM.
- useEffect: Hook de React para sincronizar un componente con un sistema externo, con dependencias y función de limpieza.
- TypeScript: Superconjunto de JavaScript con tipos estáticos que se comprueban al compilar y desaparecen en ejecución.
- Unión discriminada: Tipo que es una de varias formas, distinguidas por un campo común (p. ej. tipo: 'ok' | 'error').
- Context: Mecanismo de React para pasar datos a muchos componentes sin pasarlos por props nivel a nivel.
- useRef: Hook que guarda una caja { current } que persiste entre renders sin provocarlos; también da acceso a nodos del DOM.
- useReducer: Hook que gestiona el estado con una función pura (estado, acción) → nuevo estado.
- useMemo: Hook que memoriza un valor calculado y solo lo recalcula si cambian sus dependencias.
- useCallback: Hook que mantiene la misma referencia de una función entre renders mientras no cambien sus dependencias.
- React Compiler: Compilador que añade memorización automática a los componentes en el build si siguen las reglas de React.
- Custom hook: Función propia que empieza por use y llama a otros hooks para reutilizar lógica; cada uso tiene su propio estado.
- Prop drilling: Pasar props por muchos niveles de componentes que no las usan solo para que lleguen abajo.
- Componente compuesto: Componente formado por partes que cooperan (Pestanas.Tab, Pestanas.Panel) compartiendo estado por un context privado.
- useId: Hook que genera ids únicos y estables para enlazar label, ayudas y errores en componentes reutilizables.
- Store: Contenedor de estado de cliente compartido fuera del árbol de componentes (Zustand, Redux, Jotai).

## Preguntas sugeridas al alumno
- (por-que) ¿Por qué los hooks no se pueden llamar dentro de un if?
- (comparar) Compara useRef y useState para guardar un valor.
- (aplicar) ¿Cuándo tiene sentido useCallback?
- (que-pasa-si) ¿Qué pasa si dos componentes usan el mismo custom hook useContador?
- (aplicar) Pasas usuario por cinco niveles de componentes que no lo usan. ¿Qué alternativa probarías antes que un context?
- (error-comun) Error común: un componente con veinte props booleanas como mostrarIcono, esGrande o sinBorde.

## Simulaciones del subtema
- clasificar: ¿Qué hook usarías?

## Herramientas del curso en este subtema
- decision: ¿Necesito un useEffect? — Asistente para decidir si una lógica va en un efecto, en el render, en el manejador del evento o en otra herramienta.
