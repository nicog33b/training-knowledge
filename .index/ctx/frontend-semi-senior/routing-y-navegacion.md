# Subtema: Routing y navegación en una SPA [frontend-semi-senior/routing-y-navegacion]
La URL como estado, rutas anidadas y layouts, loaders, división de código por ruta, foco y scroll al navegar, y rutas protegidas.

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

## Subtemas relacionados (solo resumen; el cuerpo con leer_subtema)
- estado-y-datos-del-servidor: Estado de la UI y datos del servidor — Distinguir estado local, compartido y datos del servidor; caché, claves de consulta, revalidación, mutaciones e invalidación con TanStack Query. [secciones: Estado de la UI y datos del servidor · Cinco tipos de estado · Los datos del servidor no son tuyos · TanStack Query en lo esencial · Mutaciones e invalidación · Actualización optimista · Estados de carga sin parpadeos · Estado global de cliente: menos de lo que crees · Errores comunes · En resumen]

## Glosario usado
- API: Application Programming Interface. Contrato por el cual un programa expone funciones a otro.
- Lector de pantalla: Software que lee en voz alta (o en braille) la interfaz usando el árbol de accesibilidad: NVDA, JAWS, VoiceOver, TalkBack.
- Cascada: Algoritmo de CSS que decide qué declaración gana cuando varias aplican: origen e importancia, capas, especificidad y orden.
- Foco: Indicador del elemento que recibe la entrada del teclado; debe verse siempre.
- Componente: Pieza reutilizable de interfaz; en React, una función que recibe props y devuelve lo que se pinta.
- Región live: Zona cuyo cambio de contenido anuncia el lector de pantalla sin mover el foco.
- React: Librería para construir interfaces como funciones del estado, con componentes y reconciliación del DOM.
- useEffect: Hook de React para sincronizar un componente con un sistema externo, con dependencias y función de limpieza.
- SPA: Aplicación que cambia de vista en el navegador sin recargar la página completa.
- Error boundary: Componente que captura errores de sus hijos al renderizar y muestra una alternativa en lugar de romper toda la página.
- TanStack Query: Librería de caché de datos del servidor con claves de consulta, revalidación, reintentos, mutaciones e invalidación.
- Cascada de peticiones: Peticiones que empiezan una tras otra porque cada una espera a que se renderice el componente anterior, sumando latencias.
- Loader: Función de una ruta que carga sus datos al empezar la navegación, en paralelo con las rutas anidadas.
- Ruta anidada: Ruta hija que se pinta dentro del layout de su ruta padre (en un Outlet), que se conserva al navegar entre hijas.

## Preguntas sugeridas al alumno
- (por-que) ¿Por qué hay que mover el foco al título tras navegar en una SPA?
- (comparar) ¿Qué ventaja tienen los loaders de ruta frente a cargar datos en efectos de cada componente?
- (que-pasa-si) ¿Qué pasa si los filtros de un listado solo viven en un useState?
- (aplicar) ¿Cuándo usarías navigate con replace: true?
- (error-comun) Una ruta protegida en el cliente redirige al login si no hay sesión. ¿Está protegida la información?
- (por-que) ¿Por qué la navegación debe hacerse con Link (un a href) y no con un div con onClick?

## Simulaciones del subtema
- clasificar: ¿En la URL o en estado de React?

## Herramientas del curso en este subtema
- decision: ¿Dónde debería vivir este estado? — Asistente para decidir entre estado local, padre común, URL, librería de datos del servidor o store global.
