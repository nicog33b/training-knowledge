# Subtema: Imágenes, fuentes y multimedia [frontend-junior/imagenes-y-multimedia]
Formatos (AVIF, WebP, SVG), srcset y sizes, width/height contra saltos de diseño, lazy loading, fuentes web con font-display y vídeo accesible.

## Imágenes, fuentes y multimedia

Las imágenes y las fuentes suelen ser **la mayor parte del peso** de una página y la causa típica de que el contenido "salte" al cargar. Bien servidas, la página carga rápido y es accesible.

### Elegir formato
| Formato | Para qué |
|---|---|
| **AVIF / WebP** | Fotos e imágenes complejas: mucho menos peso que JPEG con calidad similar. Soporte amplio en navegadores actuales. |
| **JPEG** | Fotos, como respaldo. |
| **PNG** | Gráficos con transparencia o píxeles exactos (capturas). |
| **SVG** | Iconos, logos, ilustraciones vectoriales: escalan sin perder calidad y pesan poco. |

Ofrecer varios formatos con `<picture>`:
```html
<picture>
  <source srcset="/hero.avif" type="image/avif">
  <source srcset="/hero.webp" type="image/webp">
  <img src="/hero.jpg" alt="Equipo revisando un diseño en una pizarra" width="1200" height="600">
</picture>
```

### Texto alternativo
- **`alt`** describe la **función o el contenido** de la imagen en su contexto: "Gráfico: las ventas subieron un 20 % en marzo".
- Imagen decorativa: **`alt=""`** (vacío, no ausente) para que el lector la ignore.
- Imagen que es un enlace o botón: el alt describe **la acción** ("Ir al inicio").
- Sin `alt`, el lector puede leer el nombre del archivo: "IMG guion bajo 2384 punto jpg".

### Imágenes responsive: srcset y sizes
```html
<img
  src="/foto-800.jpg"
  srcset="/foto-400.jpg 400w, /foto-800.jpg 800w, /foto-1600.jpg 1600w"
  sizes="(min-width: 60rem) 50vw, 100vw"
  alt="…" width="800" height="533">
```
- **`srcset`** lista versiones con su ancho real (`w`).
- **`sizes`** dice cuánto ocupará la imagen en pantalla; con eso el navegador elige la versión justa según el tamaño y la densidad de la pantalla.
- Así un móvil no descarga la imagen de 1600 px.

### width y height: contra los saltos de diseño
Pon siempre **`width` y `height`** (o `aspect-ratio` en CSS). El navegador reserva el hueco antes de descargar la imagen y el contenido no salta: eso evita **CLS**. Con CSS `img { max-width: 100%; height: auto; }` la imagen sigue siendo flexible.

### Carga diferida y prioridad
- **`loading="lazy"`** en imágenes que están **fuera de la primera pantalla**: no se descargan hasta acercarse.
- **Nunca** pongas lazy en la imagen principal (hero): retrasa lo que el usuario ve primero. A esa, al contrario, dale **`fetchpriority="high"`**.
- `decoding="async"` deja decodificar sin bloquear.

### Fuentes web
```css
@font-face {
  font-family: "Inter";
  src: url("/fonts/inter.woff2") format("woff2");
  font-display: swap;
}
```
- Formato **WOFF2**, y solo los pesos y caracteres que uses (subsetting).
- **`font-display: swap`** muestra el texto con una fuente del sistema mientras carga la web: el texto nunca queda invisible.
- `<link rel="preload" href="/fonts/inter.woff2" as="font" type="font/woff2" crossorigin>` para la fuente del texto principal.
- Considera **fuentes del sistema** (`font-family: system-ui, sans-serif`): peso cero.

### Vídeo y audio
```html
<video controls width="640" poster="/portada.jpg" preload="metadata">
  <source src="/demo.webm" type="video/webm">
  <source src="/demo.mp4" type="video/mp4">
  <track kind="captions" src="/demo.es.vtt" srclang="es" label="Español" default>
</video>
```
- **Subtítulos** (`track kind="captions"`) para personas sordas o sin sonido, y transcripción para audio.
- Nada de **autoplay con sonido**. Un vídeo decorativo en bucle: `autoplay muted loop playsinline` y un botón para pausarlo.

### Iconos
Un icono SVG decorativo junto a texto: `aria-hidden="true"`. Un botón solo con icono necesita nombre: `<button aria-label="Cerrar">` o texto visualmente oculto.

### Errores comunes
- Servir una foto de 4000 px y 3 MB para un hueco de 300 px.
- Olvidar `width`/`height` y provocar saltos.
- `loading="lazy"` en la imagen principal.
- Texto dentro de imágenes (no se traduce, no escala y no lo lee nadie).

### En resumen
**Formato moderno, tamaño justo con srcset/sizes, dimensiones reservadas, lazy solo fuera de la primera pantalla, alt con intención y fuentes con swap.** Es la mejora de rendimiento más barata que existe.

## Glosario usado
- srcset: Atributos de img que ofrecen varias resoluciones para que el navegador descargue la adecuada.
- AVIF: Formatos modernos de imagen (AVIF y WebP) que pesan bastante menos que JPEG o PNG con calidad parecida.
- CLS: Medida de cuánto se mueve el contenido de forma inesperada; bueno ≤ 0,1.

## Preguntas sugeridas al alumno
- (por-que) ¿Por qué no se pone loading="lazy" en la imagen principal de la página?
- (que-pasa-si) ¿Qué pasa si una imagen no tiene width y height ni aspect-ratio?
- (comparar) Compara alt="" con no poner el atributo alt.
- (aplicar) Tienes una foto que ocupa todo el ancho en móvil y la mitad en escritorio. ¿Cómo la sirves?
- (por-que) ¿Qué hace font-display: swap y qué problema evita?
- (error-comun) Un vídeo de fondo empieza solo con sonido. ¿Qué está mal?
