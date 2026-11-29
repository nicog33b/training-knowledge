---
title: Hooks y composición de componentes
summary: useRef, useReducer, useMemo, useCallback, custom hooks, children y
  composición, componentes compuestos y cuándo sobra memorizar.
order: 4
section: lenguaje-y-modelo
status: done
requires:
  - react-modelo-mental
---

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
