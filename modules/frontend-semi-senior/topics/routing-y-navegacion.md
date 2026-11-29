---
title: Routing y navegación en una SPA
summary: La URL como estado, rutas anidadas y layouts, loaders, división de
  código por ruta, foco y scroll al navegar, y rutas protegidas.
order: 8
section: datos-y-calidad
status: done
requires:
  - estado-y-datos-del-servidor
---

## Routing y navegación en una SPA

En una **SPA** el navegador no carga una página nueva en cada clic: JavaScript cambia la URL y pinta otra vista. Eso da transiciones rápidas, pero obliga a **reimplementar** lo que el navegador hacía gratis: historial, scroll, foco, títulos y anuncio del cambio. El router se ocupa de parte; el resto es tuyo.

### La URL es estado
La URL debe reflejar **dónde está el usuario y qué está viendo**:
- **Ruta**: `/pedidos/42` (qué recurso).
- **Query**: `?estado=pendiente&orden=fecha&page=2` (cómo se ve: filtros, orden, página, pestaña).
- **Fragmento**: `#comentarios` (posición dentro de la página).
Si recargar o compartir el enlace pierde lo que el usuario estaba viendo, la URL está incompleta. Regla: **lo que el usuario esperaría recuperar con atrás o al compartir, va en la URL**.

### Rutas anidadas y layouts
```tsx
// React Router (modo datos)
const router = createBrowserRouter([
  {
    path: '/', element: <LayoutApp />, errorElement: <ErrorGlobal />,
    children: [
      { index: true, element: <Inicio /> },
      { path: 'pedidos', element: <LayoutPedidos />, children: [
        { index: true, element: <ListaPedidos />, loader: cargarPedidos },
        { path: ':id', element: <DetallePedido />, loader: cargarPedido },
      ]},
    ],
  },
]);
// En LayoutApp: <Cabecera /><main><Outlet /></main>
```
- Cada nivel de la URL corresponde a un **layout** que pinta un `<Outlet />` para sus hijos. Al navegar entre hijos, el layout **no se desmonta** (conserva estado y no repinta la cabecera).
- **Rutas dinámicas** (`:id`) leen el parámetro con `useParams`.
- Cada ruta puede tener su **error boundary**: si falla el detalle, el resto de la app sigue usable.
Frameworks como Next.js hacen lo mismo con **carpetas** (`app/pedidos/[id]/page.tsx`, `layout.tsx`).

### Cargar datos por ruta, no por componente
Si cada componente pide sus datos en un efecto al montarse, se forma una **cascada**: el layout pide, renderiza, el hijo pide, renderiza, el nieto pide… Los **loaders** de la ruta empiezan a pedir **en cuanto empieza la navegación**, en paralelo para todas las rutas anidadas, antes de renderizar. Con TanStack Query puedes precargar desde el loader (`queryClient.ensureQueryData`) y leer en el componente.
También puedes **precargar al pasar el ratón** o al enfocar un enlace (`prefetch`), para que la navegación parezca instantánea.

### División de código por ruta
```tsx
{ path: 'informes', lazy: () => import('./rutas/informes') }   // React Router
const Editor = lazy(() => import('./Editor'));                   // React.lazy + <Suspense>
```
La ruta de informes, con su librería de gráficos, no se descarga hasta que alguien entra. Es la división de código más rentable: la portada carga menos JavaScript.

### Lo que el navegador hacía y ahora haces tú
1. **Título del documento**: cámbialo en cada ruta (`<title>` en React 19 se puede poner dentro del componente). Es lo primero que anuncia un lector de pantalla.
2. **Foco**: tras navegar, mueve el foco al `<h1>` de la nueva vista (con `tabIndex={-1}`) o al `main`. Si no, el foco se queda en el enlace pulsado (que quizá ya no existe) y quien usa teclado o lector se pierde.
3. **Anuncio**: el lector no sabe que "cambió la página"; mover el foco al título lo resuelve, o una región live que diga "Pedido 42".
4. **Scroll**: al ir a una ruta nueva, arriba del todo; al volver con atrás, **restaurar** donde estaba (`<ScrollRestoration />` en React Router).
5. **Enlaces de verdad**: `<Link>` genera un `<a href>`: se puede abrir en otra pestaña, copiar o leer en la barra de estado. Nunca navegues con un `div` con `onClick`.
6. **Estado de carga**: una barra de progreso o indicador mientras el loader trabaja (`useNavigation().state`).
7. **404**: una ruta comodín con una página útil (buscar, ir al inicio).

### Navegar desde código
```tsx
const navigate = useNavigate();
navigate(`/pedidos/${nuevo.id}`);                  // tras crear
navigate('/login', { replace: true, state: { desde: location.pathname } });
```
`replace` evita que el botón atrás vuelva a una pantalla que ya no tiene sentido (el formulario recién enviado, la redirección al login). Para cambiar filtros, actualiza los **search params** (`setSearchParams`) en vez de guardar en estado.

### Rutas protegidas
```tsx
function RequiereSesion({ children }) {
  const { usuario, cargando } = useSesion();
  const location = useLocation();
  if (cargando) return <PantallaCarga />;
  if (!usuario) return <Navigate to="/login" replace state={{ desde: location }} />;
  return children;
}
```
- Tras el login, devuelve al usuario adonde iba.
- **Proteger en el cliente es experiencia, no seguridad**: esconder la ruta no impide llamar a la API. El servidor debe comprobar permisos en cada petición.

### Errores comunes
- Filtros y pestañas solo en memoria: recargar los pierde.
- No mover el foco ni cambiar el título al navegar.
- Cascadas de peticiones por cargar datos en efectos de componentes anidados.
- `onClick={() => navigate(...)}` en elementos que deberían ser enlaces.
- Pensar que una ruta protegida en el cliente protege los datos.

### En resumen
**La URL es estado compartible; layouts anidados conservan lo común; los datos se piden por ruta y en paralelo; cada ruta se carga cuando se necesita; y tras cada navegación gestionas título, foco y scroll.** La seguridad, siempre en el servidor.
