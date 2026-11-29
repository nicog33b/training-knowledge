# Subtema: Cómo funciona la web y cómo pinta el navegador [frontend-junior/como-funciona-la-web]
De la URL a los píxeles: DNS, HTTP, el navegador construye DOM y CSSOM, layout, paint y composición; qué bloquea el renderizado y por qué importa.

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

## Glosario usado
- Latencia: Tiempo que tarda una petición en recibir respuesta.
- TTL: Time To Live. Duración tras la cual un dato guardado se considera vencido.
- HTTP: Protocolo de petición-respuesta de la web: el cliente envía un método (GET, POST…) a una URL y el servidor responde con un código de estado y un cuerpo.
- DOM: Árbol de objetos que representa la página y que JavaScript puede leer y modificar.
- Hilo principal: Hilo del navegador donde corre el JavaScript de la página y que además pinta y responde a la interacción.
- Código de estado: Número de tres cifras de una respuesta HTTP: 2xx éxito, 3xx redirección, 4xx error del cliente, 5xx error del servidor.
- DNS: Sistema que traduce un nombre de dominio (tienda.com) a la dirección IP del servidor; sus respuestas se cachean durante un TTL.
- TLS: Protocolo que cifra la conexión y verifica el certificado del servidor; es la "S" de HTTPS.
- CSSOM: Árbol con todas las reglas CSS que aplican a la página; el navegador lo necesita completo, junto al DOM, antes de pintar.
- Ruta crítica de renderizado: Pasos del navegador desde el HTML hasta los píxeles: DOM, CSSOM, render tree, layout, paint y composición.
- Layout thrashing: Alternar escrituras de estilo y lecturas de geometría (offsetHeight) en un bucle, obligando a recalcular el layout una y otra vez.
- Paint: Fase en la que el navegador rellena los píxeles de cada caja (texto, colores, bordes, sombras).
- Cookie: Dato pequeño que el navegador guarda por dominio y envía en cada petición a ese dominio; se usa sobre todo para la sesión.
- DevTools: Herramientas del navegador (F12) para inspeccionar el DOM y el CSS, la consola, la red, depurar y medir rendimiento.
- LCP: Tiempo hasta que se pinta el elemento más grande visible; bueno ≤ 2,5 s.
- Re-render: Volver a ejecutar un componente para obtener la nueva descripción de la UI tras un cambio.
- TTFB: Tiempo hasta que llega el primer byte de la respuesta del servidor.

## Preguntas sugeridas al alumno
- (por-que) ¿Por qué el CSS en el head bloquea el renderizado y un script con defer no?
- (que-pasa-si) ¿Qué pasa si animas la propiedad left de un elemento en lugar de transform?
- (comparar) Compara Cache-Control: max-age=31536000, immutable con Cache-Control: no-cache.
- (error-comun) Un compañero dice que puede ocultar una clave de API poniéndola en el JavaScript minificado. ¿Qué le respondes?
- (aplicar) ¿En qué fases se va el tiempo de una petición y cómo lo ves?
- (por-que) ¿Por qué el fragmento #reseñas de una URL no sirve para que el servidor sepa qué mostrar?

## Simulaciones del subtema
- clasificar: ¿Qué fases del renderizado dispara este cambio?
