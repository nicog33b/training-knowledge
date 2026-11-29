---
title: Estado de la UI y datos del servidor
summary: Distinguir estado local, compartido y datos del servidor; caché, claves
  de consulta, revalidación, mutaciones e invalidación con TanStack Query.
order: 6
section: datos-y-calidad
status: done
requires:
  - efectos-y-sincronizacion
---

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
