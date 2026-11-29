---
title: "Efectos: sincronizar con el exterior"
summary: useEffect sirve para sincronizar con sistemas externos, no para derivar
  datos; dependencias, limpieza, condiciones de carrera y cuándo no necesitas un
  efecto.
order: 5
section: lenguaje-y-modelo
status: done
requires:
  - react-modelo-mental
---

## Efectos: sincronizar con el exterior

`useEffect` sirve para **sincronizar** un componente con algo **externo a React**: una suscripción, un temporizador, una conexión, un widget no-React, el título del documento. No es "código que se ejecuta después de renderizar para lo que sea". Usarlo de más es la fuente número uno de bugs en código React.

### Anatomía
```jsx
useEffect(() => {
  const conexion = crearConexion(salaId);   // sincroniza con la sala actual
  conexion.conectar();
  return () => conexion.desconectar();      // limpieza
}, [salaId]);                               // dependencias
```
- Se ejecuta **después del commit** (tras pintar) y cada vez que cambia alguna **dependencia**.
- La **limpieza** corre antes del siguiente efecto y al desmontar.
- Sin array de dependencias, corre tras **cada** render; con `[]`, solo al montar.

### Piensa en sincronizar, no en ciclo de vida
No pienses "al montar haz X, al desmontar Y". Piensa: **"mientras `salaId` sea esto, debe haber una conexión a esa sala"**. React empieza y detiene la sincronización tantas veces como haga falta. Por eso, en desarrollo, `StrictMode` **monta, desmonta y vuelve a montar** cada componente: si tu efecto no tiene limpieza correcta, lo verás (dos conexiones, dos suscripciones).

### Las dependencias no se eligen
Deben incluir **todo valor reactivo** (props, estado, valores calculados de ellos) que el efecto lee. Omitir uno produce una **closure obsoleta**: el efecto sigue viendo el valor viejo.
```jsx
useEffect(() => {
  const id = setInterval(() => setN(n + 1), 1000);   // ❌ n siempre vale el del primer render
  return () => clearInterval(id);
}, []);
// ✅ no depender de n:
useEffect(() => {
  const id = setInterval(() => setN((x) => x + 1), 1000);
  return () => clearInterval(id);
}, []);
```
Si una dependencia cambia demasiado (un objeto u función creada en cada render), no la quites del array: **mueve** su creación dentro del efecto, fuera del componente, o usa la forma con función del setter.
**`useEffectEvent`** (React 19.2) extrae lógica que necesita leer el valor más reciente **sin** que el efecto se vuelva a ejecutar por ella (por ejemplo, el tema actual al mostrar una notificación de conexión).

### Cuándo NO necesitas un efecto
| Quieres | En lugar de un efecto |
|---|---|
| Derivar datos (`filtrados`, `total`) | Calcúlalo en el render (`useMemo` si es caro) |
| Reaccionar a un clic o envío | Pon la lógica en el **manejador del evento** |
| Resetear estado al cambiar una prop | Cambia la `key` del componente |
| Ajustar estado cuando cambia una prop | Calcúlalo en el render a partir de la prop |
| Avisar al padre de un cambio | Llama a su callback en el mismo manejador |
| Cargar datos | Una librería de datos del servidor o el framework |
| Suscribirte a una fuente externa | `useSyncExternalStore` |

Ejemplo típico de efecto innecesario:
```jsx
// ❌ dos renders y riesgo de desincronizar
const [completo, setCompleto] = useState('');
useEffect(() => setCompleto(`${nombre} ${apellido}`), [nombre, apellido]);
// ✅
const completo = `${nombre} ${apellido}`;
```
Pregunta clave: **¿este código corre porque el componente se mostró, o porque el usuario hizo algo?** Si es lo segundo, va en el manejador.

### Cargar datos con un efecto (si no hay librería)
```jsx
useEffect(() => {
  const ctrl = new AbortController();
  setEstado({ tipo: 'cargando' });
  fetch(`/api/pedidos?filtro=${filtro}`, { signal: ctrl.signal })
    .then((r) => (r.ok ? r.json() : Promise.reject(new Error(r.status))))
    .then((datos) => setEstado({ tipo: 'ok', datos }))
    .catch((e) => { if (e.name !== 'AbortError') setEstado({ tipo: 'error', mensaje: e.message }); });
  return () => ctrl.abort();
}, [filtro]);
```
- La **limpieza aborta** la petición anterior: evita la **condición de carrera** (una respuesta vieja que llega después y pisa a la nueva) y actualizar estado de un componente desmontado.
- Aun así te faltan caché, deduplicación, reintentos y revalidación: por eso en proyectos reales se usa TanStack Query o lo que ofrezca el framework.

### Efectos de layout
`useLayoutEffect` corre **antes de pintar**: úsalo solo para medir el DOM y ajustar algo que, si no, se vería saltar (posicionar un tooltip). Bloquea el pintado, así que con moderación.

### Señales de alarma
- **Cadenas de efectos**: un efecto cambia un estado que dispara otro efecto que cambia otro… Renders extra y bugs difíciles. Casi siempre se puede calcular durante el render o hacer en el evento.
- Un efecto que **desactiva la regla de ESLint** de dependencias.
- Efectos que hacen `setState` sin condición: bucle infinito.
- Lógica de negocio (enviar analítica de compra, llamar a la API de pago) dentro de un efecto que depende de un estado.

### Errores comunes
- Usar efectos para derivar datos o responder a eventos.
- Omitir dependencias para "que solo se ejecute una vez".
- Olvidar la limpieza de suscripciones, intervalos y peticiones.
- Interpretar el doble montaje de StrictMode como un bug de React.

### En resumen
**Un efecto sincroniza con algo externo mientras se cumplan sus dependencias, siempre con limpieza.** Si no hay sistema externo, probablemente no necesitas un efecto: calcula en el render o actúa en el manejador del evento.
