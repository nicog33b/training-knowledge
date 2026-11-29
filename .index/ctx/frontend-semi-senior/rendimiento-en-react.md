# Subtema: Rendimiento en React [frontend-semi-senior/rendimiento-en-react]
Medir con el Profiler, evitar renders caros, memo y React Compiler, virtualizar listas largas, useTransition y useDeferredValue, y dividir el código.

## Rendimiento en React

React es rápido por defecto para la mayoría de pantallas. Los problemas aparecen con **listas enormes, renders en cascada, contextos que cambian sin parar o trabajo pesado durante el render**. La regla de oro: **mide antes de optimizar**, y optimiza donde el usuario lo nota (casi siempre, INP).

### Medir: React Profiler y el panel Performance
- **React DevTools → Profiler**: graba una interacción y muestra qué componentes se renderizaron, **por qué** ("props changed", "hook changed", "parent rendered") y cuánto tardó cada uno. Activa "Highlight updates" para ver los re-renders en pantalla.
- **Panel Performance** del navegador: tareas largas, tiempo de scripting frente a layout y paint. React 19.2 añade pistas propias de React en este panel.
- Mide en un **perfil de CPU ralentizado** (4× o 6×): tu portátil no es el móvil de tus usuarios.
- Mide el **build de producción**: el de desarrollo es mucho más lento a propósito.

### Las causas más frecuentes
1. **Re-renders amplios**: un estado arriba del todo (o un context) cambia en cada tecla y re-renderiza media app.
2. **Listas largas**: 5.000 filas en el DOM.
3. **Trabajo caro en el render**: ordenar o filtrar miles de elementos en cada render.
4. **Referencias nuevas** en cada render que rompen la memorización de los hijos (`style={{…}}`, `onClick={() => …}`, `options={[…]}`).
5. **Cascadas de efectos** que provocan renders extra.
6. **Bundles grandes** que retrasan la hidratación.

### Primero: mover el estado y componer
Antes de memorizar nada:
- **Baja el estado** al componente que lo usa. Si el texto de un buscador vive en la página, cada tecla re-renderiza toda la página; si vive en `<Buscador>`, solo el buscador.
- **Pasa contenido como children**: un componente que cambia su estado no re-renderiza los `children` que recibió ya creados.
- **Divide contextos**: uno para datos que cambian a menudo y otro para los estables, o usa un store con selectores.
Estos cambios estructurales suelen resolver el problema sin añadir complejidad.

### Memorizar con criterio
```tsx
const FilaPedido = memo(function FilaPedido({ pedido, onSeleccionar }: Props) { /* … */ });

function Tabla({ pedidos, filtro }) {
  const visibles = useMemo(() => pedidos.filter((p) => coincide(p, filtro)).toSorted(porFecha), [pedidos, filtro]);
  const onSeleccionar = useCallback((id) => setSeleccionado(id), []);
  return visibles.map((p) => <FilaPedido key={p.id} pedido={p} onSeleccionar={onSeleccionar} />);
}
```
- **`memo`** evita re-renderizar un componente si sus props son **iguales por referencia**.
- **`useMemo`** evita recalcular algo caro y mantiene la referencia estable.
- **`useCallback`** mantiene la misma función entre renders para no romper el `memo` del hijo.
Las tres se rompen en cuanto **una** prop es nueva en cada render. Por eso memorizar a mano es frágil.

### React Compiler
**React Compiler** analiza tus componentes en el build y añade la memorización automáticamente, con más precisión que a mano. Con él activado, la mayoría de `memo`, `useMemo` y `useCallback` sobran. Requisitos: que tu código siga las **reglas de React** (renders puros, no mutar props ni estado); el plugin de ESLint te avisa de lo que impide compilar un componente. Adóptalo de forma incremental y mide antes y después.

### Listas largas: virtualizar
Con miles de elementos, el coste está en el DOM, no en React. La **virtualización** pinta solo las filas visibles (más un margen) y recicla al hacer scroll:
```tsx
const v = useVirtualizer({ count: filas.length, getScrollElement: () => contenedor.current, estimateSize: () => 48 });
```
Librerías: TanStack Virtual, react-window. Cuidado con la accesibilidad (el lector no "ve" filas no renderizadas: indica el total con `aria-rowcount`/`aria-setsize`) y con la búsqueda del navegador (Ctrl+F no encuentra lo no renderizado). A veces la paginación o "cargar más" es mejor solución.

### Actualizaciones no urgentes: transiciones
```tsx
const [q, setQ] = useState('');
const [isPending, startTransition] = useTransition();
const [filtro, setFiltro] = useState('');
function onChange(e) {
  setQ(e.target.value);                              // urgente: el input responde ya
  startTransition(() => setFiltro(e.target.value));  // no urgente: filtrar 10.000 filas
}
```
- `useTransition` marca una actualización como **interrumpible**: si el usuario sigue escribiendo, React abandona el render a medias y atiende la tecla. El input nunca se congela.
- `useDeferredValue(valor)` da una versión "retrasada" de un valor para la parte cara de la UI.
- No hacen el trabajo más rápido: hacen que **no bloquee** lo urgente. Son de las mejores herramientas para el INP en React.

### Carga diferida y Suspense
```tsx
const Graficos = lazy(() => import('./Graficos'));
<Suspense fallback={<EsqueletoGraficos />}><Graficos datos={datos} /></Suspense>
```
Lo que no se ve al principio no debería descargarse ni hidratarse al principio. `<Activity>` (React 19.2) permite ocultar partes de la UI conservando su estado y bajando su prioridad, útil para pestañas o pantallas que se vuelven a visitar.

### Otros consejos
- **Keys estables**: keys que cambian en cada render obligan a montar todo de nuevo.
- No crees componentes dentro de componentes.
- **Debounce** de entradas que disparan trabajo caro o peticiones.
- Imágenes con dimensiones y lazy fuera de pantalla.
- Mueve cálculos pesados (parsear, comprimir) a un **Web Worker**.

### Errores comunes
- Envolver todo en `memo` y `useCallback` sin medir.
- Optimizar renders cuando el problema es un script de terceros o el tamaño del bundle.
- Medir en modo desarrollo.
- Virtualizar una lista de 50 elementos.
- Un context con un objeto nuevo en cada render (`value={{ usuario, setUsuario }}` sin memorizar).

### En resumen
**Mide con el Profiler y CPU ralentizada; primero mueve estado y compón; luego memoriza (o deja que React Compiler lo haga); virtualiza listas enormes; y usa transiciones para que lo caro no bloquee lo urgente.**

## Subtemas relacionados (solo resumen; el cuerpo con leer_subtema)
- core-web-vitals: Core Web Vitals: LCP, INP y CLS — Las tres métricas de experiencia (umbrales en el percentil 75), qué las causa y cómo mejorarlas; INP sustituyó a FID en 2024. [secciones: Core Web Vitals: LCP, INP y CLS · Las tres métricas · LCP: descomponerlo para arreglarlo · INP: el hilo principal · CLS: reservar espacio · Laboratorio frente a campo · Medir en tu app · Errores comunes · En resumen]
- hooks-y-composicion: Hooks y composición de componentes — useRef, useReducer, useMemo, useCallback, custom hooks, children y composición, componentes compuestos y cuándo sobra memorizar. [secciones: Hooks y composición de componentes · Las reglas de los hooks · useRef: memoria que no re-renderiza · useReducer: lógica de estado en un sitio · useMemo y useCallback · useId, useContext y compañía · Custom hooks: reutilizar lógica, no estado · Composición: children y slots · Componentes compuestos · Controlado o no controlado · Errores comunes · En resumen]

## Glosario usado
- Cascada: Algoritmo de CSS que decide qué declaración gana cuando varias aplican: origen e importancia, capas, especificidad y orden.
- DOM: Árbol de objetos que representa la página y que JavaScript puede leer y modificar.
- Web Worker: Hilo aparte del navegador para ejecutar JavaScript pesado sin bloquear el hilo principal.
- Debounce: Esperar a que pare una ráfaga de eventos (p. ej. teclear) antes de ejecutar la acción.
- Paint: Fase en la que el navegador rellena los píxeles de cada caja (texto, colores, bordes, sombras).
- Inmutabilidad: No modificar un valor existente sino crear uno nuevo con los cambios; React depende de ello para detectar cambios.
- ESLint: Herramienta que analiza el código y avisa de errores probables y malas prácticas según reglas configurables.
- DevTools: Herramientas del navegador (F12) para inspeccionar el DOM y el CSS, la consola, la red, depurar y medir rendimiento.
- Componente: Pieza reutilizable de interfaz; en React, una función que recibe props y devuelve lo que se pinta.
- Hook: Función de React que empieza por use (useState, useEffect…) y solo se llama en el nivel superior del componente.
- INP: Latencia de las interacciones hasta el siguiente pintado durante toda la visita; bueno ≤ 200 ms. Sustituyó a FID en 2024.
- Props: Datos de solo lectura que un componente recibe de su padre.
- React: Librería para construir interfaces como funciones del estado, con componentes y reconciliación del DOM.
- Key: Identificador estable de cada elemento de una lista para que React conserve su estado entre renders.
- Re-render: Volver a ejecutar un componente para obtener la nueva descripción de la UI tras un cambio.
- useEffect: Hook de React para sincronizar un componente con un sistema externo, con dependencias y función de limpieza.
- Context: Mecanismo de React para pasar datos a muchos componentes sin pasarlos por props nivel a nivel.
- Tarea larga: Trabajo en el hilo principal de más de 50 ms que impide responder a la interacción.
- Virtualización: Renderizar solo los elementos visibles de una lista larga para ahorrar DOM y trabajo.
- Hidratación: Ejecutar en el navegador los componentes de un HTML renderizado en servidor para conectarles eventos y estado.
- React Compiler: Compilador que añade memorización automática a los componentes en el build si siguen las reglas de React.
- Cascada de peticiones: Peticiones que empiezan una tras otra porque cada una espera a que se renderice el componente anterior, sumando latencias.
- Store: Contenedor de estado de cliente compartido fuera del árbol de componentes (Zustand, Redux, Jotai).
- Profiler: Pestaña de React DevTools que graba renders, su duración y por qué se produjo cada uno.
- Suspense: Componente de React que muestra un fallback mientras su contenido espera (código diferido o datos).

## Preguntas sugeridas al alumno
- (aplicar) ¿Qué probarías antes que envolver componentes en memo?
- (por-que) ¿Por qué memo no sirve si pasas style={{ color: 'red' }} como prop?
- (comparar) Compara useTransition con aplicar debounce a un filtro de 10.000 filas.
- (que-pasa-si) ¿Qué pasa si virtualizas una lista y luego alguien usa Ctrl+F para buscar una fila?
- (por-que) ¿Qué hace React Compiler y qué exige de tu código?
- (error-comun) Error común: medir el rendimiento con la app en modo desarrollo.

## Simulaciones del subtema
- predecir-observar: ¿Se re-renderiza el hijo?

## Herramientas del curso en este subtema
- calculadora: Presupuesto de JavaScript para INP y LCP — Estima cuánto tarda un móvil en descargar, parsear y ejecutar tu JavaScript inicial, y si cabe en un presupuesto razonable.
