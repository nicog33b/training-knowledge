# Subtema: Estado de la UI y datos del servidor [frontend-semi-senior/estado-y-datos-del-servidor]
Distinguir estado local, compartido y datos del servidor; caché, claves de consulta, revalidación, mutaciones e invalidación con TanStack Query.

## Estado de la UI y datos del servidor

No todo "estado" es igual. Meterlo todo en el mismo sitio (un store global gigante, o `useState` + `useEffect` por todas partes) es la causa de muchas aplicaciones difíciles de mantener. El primer paso de semi senior es **clasificar** cada dato antes de decidir dónde vive.

### Cinco tipos de estado
| Tipo | Ejemplos | Dónde vive |
|---|---|---|
| **Local de UI** | menú abierto, texto de un input, pestaña activa de un widget | `useState` en el componente |
| **Compartido de UI** | tema, usuario actual, carrito sin cuenta | context o un store pequeño (Zustand, Jotai) |
| **De la URL** | filtros, búsqueda, página, orden | parámetros de la URL |
| **De formulario** | valores, errores, campos tocados | el formulario (nativo o librería) |
| **Datos del servidor** | pedidos, productos, perfil | una **caché de datos del servidor** |

La herramienta "¿Dónde debería vivir este estado?" del curso guía esta decisión.

### Los datos del servidor no son tuyos
Una lista de pedidos en el cliente es una **copia en caché** de algo que vive en el servidor, puede cambiar sin que lo sepas y otras personas pueden modificar. Gestionarla bien exige:
- **Deduplicar**: tres componentes piden `/api/usuario` a la vez → una sola petición.
- **Cachear por clave**: volver a una pantalla muestra los datos al instante.
- Saber cuándo están **obsoletos** (*stale*) y **revalidar**: al volver a la pestaña, al reconectar, cada cierto tiempo.
- **Reintentos** con backoff en fallos transitorios.
- **Paginación** y scroll infinito.
- **Invalidar** tras una mutación.
- **Actualizaciones optimistas** con reversión.
Meter las respuestas en un store global "a mano" obliga a reinventar todo esto, y casi siempre mal. Librerías como **TanStack Query** o SWR, o los loaders y la caché de frameworks como Next.js y React Router, lo resuelven.

### TanStack Query en lo esencial
```tsx
function usePedidos(filtro: Filtro) {
  return useQuery({
    queryKey: ['pedidos', filtro],                  // clave = identidad de los datos
    queryFn: ({ signal }) => api.pedidos(filtro, { signal }),
    staleTime: 30_000,                              // 30 s se consideran frescos
  });
}

function Pedidos() {
  const [filtro] = useFiltroDeLaUrl();
  const { data, isPending, isError, error, isFetching, refetch } = usePedidos(filtro);
  if (isPending) return <EsqueletoTabla />;
  if (isError) return <ErrorConReintento error={error} onReintentar={refetch} />;
  return <TablaPedidos pedidos={data} actualizando={isFetching} />;
}
```
- La **clave de consulta** incluye todo lo que cambia el resultado (el filtro). Cambia la clave → otra entrada de caché.
- `staleTime` decide cuánto tiempo los datos se usan sin revalidar; `gcTime`, cuánto se guardan sin usar.
- `isPending` (no hay datos todavía) es distinto de `isFetching` (revalidando con datos ya visibles).
- La `signal` permite cancelar al cambiar de clave.

### Mutaciones e invalidación
```tsx
const qc = useQueryClient();
const cancelar = useMutation({
  mutationFn: (id: PedidoId) => api.cancelarPedido(id),
  onSuccess: () => qc.invalidateQueries({ queryKey: ['pedidos'] }),  // recarga todas las listas de pedidos
});
<button onClick={() => cancelar.mutate(pedido.id)} disabled={cancelar.isPending}>Cancelar</button>
```
Tras crear, editar o borrar: **invalida** las consultas afectadas (se recargan) o **escribe** el resultado en la caché con `setQueryData` si el servidor devuelve el objeto actualizado.

### Actualización optimista
Muestra el cambio **al instante** y lo revierte si el servidor falla:
1. Cancela las consultas en curso de esa clave.
2. Guarda una copia de los datos actuales.
3. Escribe el cambio en la caché.
4. Si falla, restaura la copia y avisa ("No se pudo marcar como leído").
5. Al terminar, invalida para sincronizar con la verdad del servidor.
Úsala en acciones **frecuentes y casi siempre exitosas** (me gusta, marcar como leído, reordenar). En pagos o acciones irreversibles, mejor esperar la confirmación. React 19 trae `useOptimistic` para el mismo patrón con acciones.

### Estados de carga sin parpadeos
- **Primera carga**: esqueleto con la forma del contenido (reduce la sensación de espera y evita CLS).
- **Revalidación**: muestra los datos viejos y un indicador discreto. Ocultarlos en cada revalidación hace parpadear la interfaz.
- **Cambio de filtro o página**: mantén los datos anteriores mientras llegan los nuevos (`placeholderData: keepPreviousData`).
- Evita **cascadas** (*waterfalls*): si el componente hijo empieza a pedir sus datos solo cuando el padre terminó, sumas latencias. Pide en paralelo o al nivel de la ruta.

### Estado global de cliente: menos de lo que crees
Una vez que los datos del servidor van a su caché, la URL guarda filtros y los formularios su propio estado, lo que queda verdaderamente global suele ser poco: tema, sesión, un carrito, preferencias. Para eso basta context o un store pequeño. Si usas context para algo que cambia a menudo, divídelo (un contexto por dato) o usa un store con **selectores** para que solo se re-renderice quien lee lo que cambió.

### Errores comunes
- Copiar la respuesta de la API a un `useState` y "sincronizarla" con efectos.
- Claves de consulta que no incluyen los parámetros (todos los filtros comparten caché).
- Olvidar invalidar tras una mutación: la lista muestra datos viejos.
- Un store global con todo, donde cualquier cambio re-renderiza media app.
- Spinners que tapan datos válidos en cada revalidación.

### En resumen
**Clasifica antes de guardar: local, compartido, URL, formulario o servidor.** Los datos del servidor son una caché con claves, frescura, revalidación e invalidación: usa una librería para eso, y deja el estado global solo para lo poco que lo es de verdad.

## Subtemas relacionados (solo resumen; el cuerpo con leer_subtema)
- efectos-y-sincronizacion: Efectos: sincronizar con el exterior — useEffect sirve para sincronizar con sistemas externos, no para derivar datos; dependencias, limpieza, condiciones de carrera y cuándo no necesitas un efecto. [secciones: Efectos: sincronizar con el exterior · Anatomía · Piensa en sincronizar, no en ciclo de vida · Las dependencias no se eligen · Cuándo NO necesitas un efecto · Cargar datos con un efecto (si no hay librería) · Efectos de layout · Señales de alarma · Errores comunes · En resumen]

## Glosario usado
- API: Application Programming Interface. Contrato por el cual un programa expone funciones a otro.
- Backoff: Esperar cada vez más entre reintentos (1 s, 2 s, 4 s…) para no saturar un servicio que está fallando.
- Componente: Pieza reutilizable de interfaz; en React, una función que recibe props y devuelve lo que se pinta.
- CLS: Medida de cuánto se mueve el contenido de forma inesperada; bueno ≤ 0,1.
- React: Librería para construir interfaces como funciones del estado, con componentes y reconciliación del DOM.
- useEffect: Hook de React para sincronizar un componente con un sistema externo, con dependencias y función de limpieza.
- Context: Mecanismo de React para pasar datos a muchos componentes sin pasarlos por props nivel a nivel.
- Datos del servidor: Copia en caché de datos que viven en el servidor: necesita revalidación, invalidación y deduplicación.
- Revalidación: Volver a pedir datos cacheados para comprobar si cambiaron, mostrando mientras tanto los anteriores.
- Actualización optimista: Mostrar el resultado de una acción antes de que el servidor confirme, revirtiendo si falla.
- TanStack Query: Librería de caché de datos del servidor con claves de consulta, revalidación, reintentos, mutaciones e invalidación.
- Clave de consulta: Identidad de unos datos en la caché; debe incluir todo lo que cambia el resultado (filtros, id).
- Invalidación: Marcar datos cacheados como obsoletos para que se vuelvan a pedir, por ejemplo tras una mutación.
- Mutación: Operación que cambia datos en el servidor (crear, editar, borrar), seguida de invalidar o actualizar la caché.
- Cascada de peticiones: Peticiones que empiezan una tras otra porque cada una espera a que se renderice el componente anterior, sumando latencias.
- Store: Contenedor de estado de cliente compartido fuera del árbol de componentes (Zustand, Redux, Jotai).
- Loader: Función de una ruta que carga sus datos al empezar la navegación, en paralelo con las rutas anidadas.

## Preguntas sugeridas al alumno
- (por-que) ¿Por qué los datos del servidor no deberían tratarse como estado de cliente normal?
- (comparar) Compara poner el filtro en useState o en la URL.
- (aplicar) Tras crear un pedido, la lista no muestra el nuevo. ¿Qué falta?
- (que-pasa-si) ¿Qué pasa si ocultas los datos con un spinner en cada revalidación?
- (aplicar) ¿Cuándo sí tiene sentido un store global?
- (error-comun) Error común: copiar en useEffect la respuesta de la API a un store global.
- (que-pasa-si) ¿Qué pasa si la clave de consulta es ['pedidos'] pero la petición depende del filtro?
- (comparar) Compara isPending e isFetching en TanStack Query.

## Herramientas del curso en este subtema
- decision: ¿Dónde debería vivir este estado? — Asistente para decidir entre estado local, padre común, URL, librería de datos del servidor o store global.
