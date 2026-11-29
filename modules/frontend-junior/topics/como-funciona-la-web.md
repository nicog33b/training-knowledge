---
title: Cómo funciona la web y cómo pinta el navegador
summary: "De la URL a los píxeles: DNS, HTTP, el navegador construye DOM y
  CSSOM, layout, paint y composición; qué bloquea el renderizado y por qué
  importa."
order: 1
section: web-base
status: done
requires: []
---

## Cómo funciona la web y cómo pinta el navegador

Antes de escribir una línea de CSS conviene saber **qué pasa entre escribir una URL y ver píxeles**. Casi todos los problemas de rendimiento, de caché y de "en mi máquina funciona" se explican con este recorrido.

### De la URL a la respuesta
1. **URL**: `https://tienda.com/productos?page=2#reseñas` tiene esquema (`https`), host (`tienda.com`), ruta (`/productos`), query (`?page=2`) y fragmento (`#reseñas`, que **nunca llega al servidor**).
2. **DNS**: el navegador pregunta qué dirección IP tiene `tienda.com`. La respuesta se cachea un tiempo (TTL), por eso un cambio de DNS no se ve al instante.
3. **Conexión**: TCP (o QUIC en HTTP/3) y el **handshake TLS**, que cifra el tráfico y comprueba el certificado. Cada conexión nueva cuesta ida y vuelta de red; por eso importa la **latencia** más que el ancho de banda en páginas pequeñas.
4. **Petición HTTP**: `GET /productos?page=2` con cabeceras (idioma, cookies, caché).
5. **Respuesta**: código de estado, cabeceras (`Content-Type`, `Cache-Control`) y el cuerpo, normalmente HTML.

Mientras recibe el HTML, el navegador ya empieza a trabajar: no espera a tenerlo entero.

### Del HTML a los píxeles: la ruta crítica de renderizado
1. **Parseo del HTML → DOM**. El DOM es el árbol de objetos que representa la página.
2. **CSS → CSSOM**. El navegador necesita **todo el CSS** que aplica antes de pintar, por eso el CSS en `<head>` **bloquea el renderizado**.
3. **Scripts**. Un `<script>` normal **para el parseo** del HTML hasta descargarse y ejecutarse (puede cambiar el DOM). Con `defer` se descarga en paralelo y se ejecuta al terminar el parseo, en orden; con `async` se ejecuta en cuanto llega, sin orden; `type="module"` se comporta como `defer`.
4. **Render tree**: DOM + estilos calculados, sin los elementos ocultos (`display: none`).
5. **Layout** (o *reflow*): calcula tamaño y posición de cada caja.
6. **Paint**: rellena píxeles (texto, colores, bordes, sombras).
7. **Composición**: junta capas en la GPU. Animar `transform` y `opacity` solo necesita esta fase, por eso es lo más barato de animar.

```html
<head>
  <link rel="stylesheet" href="/app.css">      <!-- bloquea el pintado: mantenlo pequeño -->
  <script src="/app.js" defer></script>         <!-- no bloquea el parseo -->
</head>
```

### Por qué te importa
- Cambiar `width`, `top` o añadir elementos obliga a **layout + paint**; hacerlo en un bucle mientras lees `offsetHeight` provoca **layout thrashing** (el navegador recalcula una y otra vez).
- Si la imagen principal tarda, el usuario ve la página "vacía": eso es lo que mide **LCP** más adelante.
- Un script pesado ocupa el **hilo principal** y la página no responde a clics.

### Caché: la petición más rápida es la que no se hace
El servidor decide con `Cache-Control` cuánto puede reutilizar el navegador una respuesta:
- `Cache-Control: max-age=31536000, immutable` para archivos con **hash en el nombre** (`app.3f9a1c.js`): si cambia el contenido, cambia el nombre.
- `Cache-Control: no-cache` para el HTML: se puede guardar, pero hay que **revalidar** con el servidor antes de usarlo (respuesta `304 Not Modified` si no cambió).
Por eso tras un despliegue el HTML nuevo apunta a JS nuevo, y el viejo sigue en caché sin molestar.

### Cliente y servidor
El **frontend** corre en el navegador del usuario: no puedes confiar en nada de lo que ocurre ahí (el usuario puede editarlo todo con DevTools). La validación que importa, los permisos y los secretos viven en el **servidor**. En el cliente validas para dar buena experiencia, no para proteger.

### Errores comunes
- Creer que el fragmento `#…` o el código JavaScript esconde algo: todo lo que llega al navegador es público.
- Poner `<script>` sin `defer` en `<head>`: la página queda en blanco hasta que se descarga.
- Animar `left` o `height` en lugar de `transform`: provoca layout en cada fotograma.
- Culpar "al servidor" sin mirar la pestaña Network: casi siempre puedes ver si el tiempo se va en DNS, conexión, espera (TTFB) o descarga.

### En resumen
**URL → DNS → conexión TLS → HTTP → HTML → DOM + CSSOM → layout → paint → composición.** Cada paso cuesta tiempo, y tu trabajo como frontend es que el usuario vea algo útil lo antes posible y que la página responda siempre.
