---
title: Estrategias de renderizado
summary: "CSR, SSR, SSG, ISR, streaming, hidratación, islas y Server Components:
  qué gana y qué cuesta cada una, y cómo elegir por página."
order: 1
section: arquitectura
status: done
requires: []
---

## Estrategias de renderizado

Dónde y cuándo se genera el HTML decide la velocidad percibida, el coste de servidor, el SEO, la resiliencia y la complejidad del equipo. Un senior elige **por página** (o por zona de la página), con datos, no por moda ni por lo que trae el framework por defecto.

### Las opciones
| Estrategia | Cuándo se genera el HTML | Gana | Cuesta |
|---|---|---|---|
| **CSR** | en el navegador, con JS | despliegue estático simple, transiciones rápidas tras cargar | LCP lento en móviles, SEO peor, pantalla en blanco si falla el JS |
| **SSR** | en el servidor, **en cada petición** | contenido visible pronto, datos frescos y personalizados | servidor siempre activo; TTFB = lo que tarden tus datos |
| **SSG** | **al construir** | rapidísimo y barato (CDN), resiliente | datos de la última build; builds largas con muchas páginas |
| **ISR / revalidación** | estático que se **regenera** cada X tiempo o bajo demanda | casi la velocidad del SSG con frescura acotada | contenido algo viejo durante la ventana; invalidar bien |
| **Streaming SSR** | en el servidor, **por partes** | lo rápido llega primero; lo lento después sin bloquear | complejidad de Suspense; cabeceras ya enviadas |
| **Islas** | HTML estático + componentes interactivos sueltos | muy poco JS, ideal para contenido | interacción entre islas más difícil |
| **Server Components** | componentes que se ejecutan solo en el servidor | su JS no llega al cliente; acceso directo a datos | modelo mental nuevo, frontera servidor/cliente |

La herramienta "Comparador de estrategias de renderizado" del curso resume esta tabla, y "¿Qué estrategia de renderizado para esta página?" te guía con preguntas.

### Hidratación y su coste
Con SSR o SSG en apps de JavaScript, el navegador debe **hidratar**: descargar el JS, volver a ejecutar los componentes para reconstruir su estado y conectar los eventos. Hasta entonces la página **se ve pero no responde**: un clic durante la hidratación espera, y eso empeora el **INP**. Además, el servidor y el cliente deben producir **el mismo HTML**; si no (fechas con otra zona horaria, `Math.random`, datos de `window`), hay errores de hidratación y la página parpadea.
Formas de reducir el coste:
- **Hidratación selectiva** (React 18+ con Suspense): hidrata por partes, y prioriza la zona donde el usuario interactúa.
- **Islas** (Astro y otros): solo se hidratan los componentes interactivos; el resto es HTML sin JS.
- **Server Components**: los componentes de servidor no envían su código al cliente; solo se hidratan los marcados como cliente.
- **Resumabilidad** (Qwik): el cliente retoma el estado serializado sin volver a ejecutar los componentes.

### Streaming en la práctica
```tsx
export default function PaginaProducto({ id }) {
  return (
    <>
      <InfoProducto id={id} />                        {/* datos rápidos: llega en el primer trozo */}
      <Suspense fallback={<EsqueletoResenas />}>
        <Resenas id={id} />                           {/* datos lentos: llegan después */}
      </Suspense>
    </>
  );
}
```
El servidor envía la cabecera y la información del producto en cuanto la tiene; las reseñas se transmiten por la misma respuesta cuando terminan. El TTFB deja de depender de la consulta más lenta. Ojo: una vez enviado el primer trozo, ya no puedes cambiar el **código de estado** ni las cabeceras (un 404 tardío llega como contenido).

### Cachear lo que se renderiza
La estrategia y la caché van juntas:
- **SSG/ISR**: HTML en la CDN; invalidación por tiempo o **bajo demanda** (al publicar un artículo, revalidar esa ruta).
- **SSR**: caché en el borde de páginas **iguales para todos** (`Cache-Control: s-maxage=60, stale-while-revalidate=300`); personaliza solo los trozos que lo necesitan (cargar el carrito en el cliente o en un trozo aparte).
- Nunca caches en una capa compartida HTML con datos de un usuario.

### Cómo elegir, página a página
1. ¿El contenido es **igual para todos**? → SSG/ISR (o SSR cacheado en el borde).
2. ¿Necesita **SEO** y primer pintado rápido? → servidor (SSG, ISR o SSR), no CSR.
3. ¿Es **personalizado** o cambia a cada segundo? → SSR con streaming, o estático + datos en el cliente.
4. ¿Es muy **interactivo** y tras login (editor, panel)? → CSR o SSR ligero; el SEO no importa.
5. ¿Es mayoritariamente **contenido** con poca interacción? → islas o Server Components para enviar poco JS.
Una misma app suele mezclar: marketing en SSG, catálogo en ISR, carrito y checkout en SSR, panel de administración en CSR.

### Medir, no suponer
Antes y después de cambiar la estrategia, mide con **datos de campo** (LCP, INP, CLS en el p75, por tipo de dispositivo) y coste de infraestructura. Pasar de CSR a SSR puede mejorar el LCP y **empeorar el INP** si la hidratación es pesada; las islas pueden mejorar ambos pero complicar la interacción entre partes. La estrategia "moderna" no garantiza mejores números.

### Errores comunes
- Elegir una estrategia para toda la app.
- SSR de páginas que podrían ser estáticas (coste y TTFB sin ganancia).
- Ignorar el coste de hidratación al medir solo el LCP.
- HTML distinto en servidor y cliente (errores de hidratación).
- Cachear en la CDN páginas con datos personales.

### En resumen
**CSR, SSR, SSG, ISR, streaming, islas y Server Components son herramientas con costes distintos de LCP, INP, servidor y complejidad.** Elige por página según si el contenido es común o personal, si importa el SEO y cuánta interacción hay; cachea lo que puedas y mide en campo.
