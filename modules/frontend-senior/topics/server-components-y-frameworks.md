---
title: Server Components, Server Actions y meta-frameworks
summary: Frontera servidor/cliente, qué se serializa, Server Actions, caché y
  revalidación, y cómo elegir entre Next.js, React Router, Astro y una SPA.
order: 2
section: arquitectura
status: done
requires:
  - estrategias-de-renderizado
---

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
