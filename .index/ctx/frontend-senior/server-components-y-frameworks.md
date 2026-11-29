# Subtema: Server Components, Server Actions y meta-frameworks [frontend-senior/server-components-y-frameworks]
Frontera servidor/cliente, qué se serializa, Server Actions, caché y revalidación, y cómo elegir entre Next.js, React Router, Astro y una SPA.

## Server Components, Server Actions y meta-frameworks

Los **React Server Components** (RSC) cambian dónde se ejecuta cada parte de la interfaz: algunos componentes corren **solo en el servidor**, acceden a datos directamente y no envían su código al navegador. Bien usados reducen mucho el JavaScript; mal entendidos, crean fugas de datos y cachés imposibles de razonar. Este subtema es el modelo mental, con ejemplos al estilo del App Router de Next.js, la implementación más extendida.

### Dos tipos de componentes
| | Server Component (por defecto) | Client Component (`'use client'`) |
|---|---|---|
| Dónde corre | servidor (en build o por petición) | servidor (SSR) **y** navegador (hidratación) |
| Estado, efectos, eventos | no | sí |
| Acceso a BD, secretos, sistema de archivos | sí | no |
| Su código llega al cliente | **no** | sí |
| Puede ser `async` | sí | no |

```tsx
// app/pedidos/page.tsx — Server Component
import { db } from '@/servidor/db';
import { FiltroPedidos } from './FiltroPedidos';      // Client Component

export default async function Pedidos({ searchParams }) {
  const { estado } = await searchParams;
  const pedidos = await db.pedidos.listar({ estado });  // consulta directa, sin API intermedia
  return (
    <>
      <FiltroPedidos estadoActual={estado} />
      <TablaPedidos pedidos={pedidos} />               {/* también de servidor: su JS no se envía */}
    </>
  );
}
```

### La frontera servidor/cliente
- `'use client'` marca un archivo como **punto de entrada** al cliente: ese componente y todo lo que **importa** van al bundle del navegador.
- Un Server Component puede renderizar Client Components y pasarles **props serializables**: datos planos, fechas, promesas, JSX ya renderizado. **No** funciones (salvo Server Actions), ni clases, ni instancias.
- Un Client Component **no puede importar** un Server Component, pero sí recibirlo como `children` o prop: así una zona interactiva (un panel desplegable) puede envolver contenido renderizado en servidor.
- Pon la frontera **lo más abajo posible**: el botón de "me gusta" es cliente; el artículo entero, no.

### Qué cruza la frontera (y qué no debería)
Todo lo que pasas como prop a un Client Component **se serializa y llega al navegador**, aunque no lo pintes. Pasar `usuario` completo de la base de datos puede filtrar el hash de la contraseña o datos internos. Reglas:
- Pasa **solo los campos** necesarios (crea objetos de transferencia pequeños).
- Marca los módulos de servidor con `import 'server-only'`: si alguien los importa desde cliente, el build falla.
- Los secretos solo en variables de entorno **no públicas**.

### Server Actions
```tsx
// app/pedidos/acciones.ts
'use server';
export async function cancelarPedido(formData: FormData) {
  const sesion = await requerirSesion();                       // ¡autenticar SIEMPRE!
  const id = PedidoId.parse(formData.get('id'));               // ¡validar SIEMPRE!
  await autorizar(sesion, 'pedidos:cancelar', id);
  await db.pedidos.cancelar(id);
  revalidatePath('/pedidos');                                  // refrescar lo afectado
}
// En un componente:
<form action={cancelarPedido}><input type="hidden" name="id" value={p.id} /><button>Cancelar</button></form>
```
- Una **Server Action** es una función del servidor que el cliente puede llamar; el framework crea un **endpoint público** por debajo. Trátala como cualquier API: **autentica, valida la entrada y autoriza** dentro de la acción. Que el botón solo se muestre a administradores no protege nada.
- Funciona con `<form action>` incluso **sin JavaScript** cargado (mejora progresiva), y en el cliente con `useActionState`, `useFormStatus` y `useOptimistic`.
- Tras mutar, **revalida** las rutas o etiquetas de caché afectadas.

### Caché y revalidación
Los meta-frameworks cachean en varias capas: resultados de peticiones de datos, el resultado del render de una ruta (HTML + payload RSC) en el servidor, y la caché de rutas visitadas en el cliente. Lo importante, sea cual sea la versión:
- Saber **qué es estático y qué es dinámico** en cada ruta (leer cookies, cabeceras o `searchParams` suele volverla dinámica).
- **Revalidar por tiempo** (cada N segundos) o **bajo demanda** por ruta o **etiqueta** (`revalidateTag('pedidos')`) tras una mutación.
- Comprobar en el build qué rutas quedaron estáticas y por qué.
Los valores por defecto han cambiado entre versiones de Next.js: lee la documentación de **tu** versión antes de asumir. El curso "Caché de Next.js" de esta plataforma profundiza en sus capas.

### Streaming y Suspense con RSC
Cada Server Component `async` puede envolverse en `<Suspense>` para transmitirse cuando termine; `loading.tsx` define el fallback de una ruta entera. Cuidado con las **cascadas en servidor**: si un componente espera datos y su hijo espera otros que no dependen de los primeros, lanza ambas peticiones a la vez (`Promise.all` o empezar la promesa arriba y pasarla).

### Elegir meta-framework
| Opción | Brilla en | A tener en cuenta |
|---|---|---|
| **Next.js** (App Router) | RSC completos, ISR, ecosistema enorme, despliegue integrado en Vercel y adaptadores para otros | modelo de caché complejo; ligado a decisiones del framework |
| **React Router** (modo framework, sucesor de Remix) | loaders/actions sobre estándares web (Request/Response, formularios), mejora progresiva | RSC en evolución; menos "magia" de caché |
| **Astro** | sitios de contenido con islas, poquísimo JS, mezcla de frameworks | apps muy interactivas se complican |
| **SPA con Vite** | apps tras login muy interactivas, despliegue estático, simplicidad | sin SSR: LCP y SEO dependen del cliente |
| TanStack Start, SvelteKit, Nuxt | alternativas con modelos propios | evalúa madurez y equipo |

Criterios: tipo de contenido (público o tras login), necesidad de SEO, experiencia del equipo, dónde desplegarás (servidor, serverless, edge, estático) y cuánto **acoplamiento** al proveedor aceptas. Documenta la elección en un **ADR**.

### Errores comunes
- `'use client'` en el layout raíz "para que funcione": todo vuelve a ser cliente.
- Pasar objetos completos de la base de datos a Client Components.
- Server Actions sin autenticación ni validación.
- No saber si una ruta es estática o dinámica y sorprenderse por datos viejos (o por costes de servidor).
- Cascadas de `await` en Server Components anidados.

### En resumen
**Servidor por defecto, cliente solo donde hay interacción, frontera lo más abajo posible; todo lo que cruza se serializa y es público; las Server Actions son endpoints que autentican, validan y revalidan; y la caché se razona por ruta (estática o dinámica) y por etiqueta.** Elige framework por tipo de producto y documenta por qué.

## Subtemas relacionados (solo resumen; el cuerpo con leer_subtema)
- estrategias-de-renderizado: Estrategias de renderizado — CSR, SSR, SSG, ISR, streaming, hidratación, islas y Server Components: qué gana y qué cuesta cada una, y cómo elegir por página. [secciones: Estrategias de renderizado · Las opciones · Hidratación y su coste · Streaming en la práctica · Cachear lo que se renderiza · Cómo elegir, página a página · Medir, no suponer · Errores comunes · En resumen]

## Glosario usado
- API: Application Programming Interface. Contrato por el cual un programa expone funciones a otro.
- Promesa: Objeto que representa un valor futuro: pendiente, cumplida con un valor o rechazada con un error.
- SEO: Optimización para buscadores: que las páginas se entiendan e indexen bien.
- Mejora progresiva: Construir primero lo que funciona en todas partes y añadir mejoras donde el navegador las soporta.
- Cookie: Dato pequeño que el navegador guarda por dominio y envía en cada petición a ese dominio; se usa sobre todo para la sesión.
- Vite: Herramienta de desarrollo y build que sirve módulos ES en desarrollo con recarga instantánea y genera un build optimizado.
- Variable de entorno: Valor de configuración que se pasa al programa desde fuera del código; los secretos nunca van en .env subido al repo.
- Componente: Pieza reutilizable de interfaz; en React, una función que recibe props y devuelve lo que se pinta.
- JSX: Sintaxis parecida a HTML dentro de JavaScript que React convierte en llamadas que describen la interfaz.
- LCP: Tiempo hasta que se pinta el elemento más grande visible; bueno ≤ 2,5 s.
- Props: Datos de solo lectura que un componente recibe de su padre.
- React: Librería para construir interfaces como funciones del estado, con componentes y reconciliación del DOM.
- Re-render: Volver a ejecutar un componente para obtener la nueva descripción de la UI tras un cambio.
- useEffect: Hook de React para sincronizar un componente con un sistema externo, con dependencias y función de limpieza.
- Revalidación: Volver a pedir datos cacheados para comprobar si cambiaron, mostrando mientras tanto los anteriores.
- SPA: Aplicación que cambia de vista en el navegador sin recargar la página completa.
- Server Components: Componentes que se ejecutan solo en el servidor y no envían su JavaScript al cliente.
- Hidratación: Ejecutar en el navegador los componentes de un HTML renderizado en servidor para conectarles eventos y estado.
- Mutación: Operación que cambia datos en el servidor (crear, editar, borrar), seguida de invalidar o actualizar la caché.
- Cascada de peticiones: Peticiones que empiezan una tras otra porque cada una espera a que se renderice el componente anterior, sumando latencias.
- Server Action: Función marcada para ejecutarse en el servidor que se puede llamar desde un formulario o el cliente.
- Loader: Función de una ruta que carga sus datos al empezar la navegación, en paralelo con las rutas anidadas.
- Suspense: Componente de React que muestra un fallback mientras su contenido espera (código diferido o datos).
- SSR: Renderizado en el servidor: el HTML se genera en cada petición con los datos del momento.
- ISR: Páginas estáticas que se regeneran periódicamente o bajo demanda para mantenerse frescas.
- Islas: Página mayormente estática en la que solo se hidratan los componentes interactivos.
- ADR: Documento corto que registra una decisión de arquitectura: contexto, opciones, decisión y consecuencias.
- 'use client': Directiva que marca un archivo como entrada al cliente; ese componente y lo que importa van al bundle del navegador.
- Meta-framework: Framework sobre una librería de UI que añade rutas, renderizado en servidor, datos y build (Next.js, React Router, Astro).
- Edge: Código que se ejecuta en los puntos de presencia de la CDN, cerca del usuario, con un entorno reducido.
- Serverless: Funciones que la plataforma arranca y escala bajo demanda; pueden sufrir arranques en frío.

## Preguntas sugeridas al alumno
- (por-que) ¿Por qué pasar el objeto usuario completo de la base de datos a un Client Component es peligroso?
- (error-comun) Una Server Action solo se muestra en un botón para administradores. ¿Está protegida?
- (que-pasa-si) ¿Qué pasa si pones 'use client' en el layout raíz?
- (comparar) Compara Next.js App Router, React Router en modo framework y Astro para un sitio de documentación con un buscador.
- (aplicar) Tras cancelar un pedido con una Server Action, la lista sigue mostrando el pedido como activo. ¿Qué falta?
- (por-que) ¿Cómo un Client Component puede contener contenido renderizado en servidor si no puede importar Server Components?

## Simulaciones del subtema
- clasificar: ¿Server o Client Component?

## Herramientas del curso en este subtema
- comparador: Comparador de estrategias de renderizado — CSR, SSR, SSG, ISR e islas lado a lado.
- decision: ¿Qué estrategia de renderizado para esta página? — Asistente para elegir CSR, SSR, SSG/ISR o islas según SEO, frescura, personalización e interactividad.
