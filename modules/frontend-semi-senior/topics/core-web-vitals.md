---
title: "Core Web Vitals: LCP, INP y CLS"
summary: Las tres métricas de experiencia (umbrales en el percentil 75), qué las
  causa y cómo mejorarlas; INP sustituyó a FID en 2024.
order: 14
section: rendimiento-y-seguridad
status: done
requires: []
---

## Core Web Vitals: LCP, INP y CLS

Google define tres **Core Web Vitals** para medir la experiencia real de carga, respuesta y estabilidad. Se evalúan con datos **de campo** (usuarios reales en sus dispositivos) en el **percentil 75**: para aprobar, el 75 % de las visitas debe estar en "bueno". Influyen en el posicionamiento, pero sobre todo se correlacionan con conversión y abandono.

### Las tres métricas
| Métrica | Mide | Bueno | Malo |
|---|---|---|---|
| **LCP** (*Largest Contentful Paint*) | cuándo se pinta el **elemento más grande** visible (imagen principal, titular, vídeo) | ≤ 2,5 s | > 4 s |
| **INP** (*Interaction to Next Paint*) | latencia de las **interacciones** (clic, tecla, toque) hasta el siguiente pintado, durante toda la visita | ≤ 200 ms | > 500 ms |
| **CLS** (*Cumulative Layout Shift*) | cuánto **se mueve** el contenido de forma inesperada | ≤ 0,1 | > 0,25 |

**INP sustituyó a FID el 12 de marzo de 2024**. FID medía solo el **retraso** de la **primera** interacción; INP mide la latencia completa (retraso + procesamiento + pintado) y toma una de las peores de toda la visita.

### LCP: descomponerlo para arreglarlo
El LCP se reparte en cuatro tramos; mide cuál domina antes de optimizar:
1. **TTFB**: hasta que llega el primer byte del HTML (servidor, red, redirecciones).
2. **Retraso de carga del recurso**: desde el TTFB hasta que el navegador **empieza** a descargar la imagen LCP. Si la imagen la inserta JavaScript o es un fondo CSS, se descubre tarde.
3. **Duración de la carga** del recurso (peso, formato, CDN).
4. **Retraso de renderizado**: desde que llega hasta que se pinta (CSS o JS que bloquean, fuentes).
Arreglos por tramo:
- TTFB: caché en CDN, HTML estático o con streaming, menos redirecciones.
- Descubrimiento: la imagen LCP en el **HTML inicial** como `<img>`, con **`fetchpriority="high"`** y **sin `loading="lazy"`**; `<link rel="preload">` si es un fondo.
- Carga: AVIF/WebP, `srcset` con tamaño justo, CDN de imágenes.
- Renderizado: CSS crítico pequeño, scripts con `defer`, nada que esconda el contenido hasta que cargue JS (como un *spinner* de página completa en una SPA).

### INP: el hilo principal
Una interacción tiene tres fases: **retraso de entrada** (el hilo estaba ocupado con otra cosa), **procesamiento** (tus manejadores) y **presentación** (render, estilos, layout, paint).
- Las **tareas largas** (más de 50 ms) bloquean el hilo: si el usuario hace clic durante una, espera.
- Causas típicas: hidratación pesada, scripts de terceros (analítica, chat, anuncios), manejadores que hacen todo de golpe, re-renders de media aplicación, layouts enormes del DOM.
Arreglos:
- **Feedback inmediato y luego el trabajo**: pinta el cambio visible (botón pulsado, spinner) y aplaza lo pesado (`await scheduler.yield()` o `setTimeout`) para que el navegador pinte entre medias.
- **Dividir tareas largas** cediendo el control cada pocos milisegundos.
- **Menos JavaScript**: code splitting, quitar dependencias, retrasar terceros.
- Mover cálculos a un **Web Worker**.
- En React: `useTransition` para actualizaciones no urgentes, evitar re-renders masivos, virtualizar listas largas.
- DOM más pequeño y `content-visibility: auto` en secciones fuera de pantalla.

### CLS: reservar espacio
Un desplazamiento cuenta cuando un elemento visible cambia de posición **sin que el usuario lo provoque** (los que ocurren hasta 500 ms después de una interacción no cuentan).
- Imágenes, vídeos e iframes con **`width`/`height`** o `aspect-ratio`.
- **Espacio reservado** para anuncios, banners de cookies y contenido que llega después (esqueletos con la altura real).
- No insertar contenido **encima** de lo que el usuario está leyendo; si llega algo nuevo, ofrécelo con un botón ("3 publicaciones nuevas").
- Fuentes: `font-display: swap` con una fuente de respaldo con **métricas ajustadas** (`size-adjust`) para que el cambio no mueva el texto.
- Animaciones con `transform`, no con `top` o `height`.

### Laboratorio frente a campo
| | Laboratorio | Campo |
|---|---|---|
| Herramientas | Lighthouse, pestaña Performance, WebPageTest | CrUX, librería `web-vitals` en tu RUM |
| Datos | una carga simulada en un dispositivo y red concretos | usuarios reales, dispositivos y redes reales |
| INP | no lo mide (no hay interacciones reales); usa TBT como aproximación | sí |
| Para | **depurar** por qué | saber **cómo va** de verdad |

Un 95 en Lighthouse en tu portátil no significa que tus usuarios con móviles de gama media tengan buen INP. Mide en campo para decidir; usa el laboratorio para investigar.

### Medir en tu app
```ts
import { onLCP, onINP, onCLS } from 'web-vitals/attribution';
function enviar(m) {
  navigator.sendBeacon('/rum', JSON.stringify({ nombre: m.name, valor: m.value, ruta: location.pathname, detalle: m.attribution }));
}
onLCP(enviar); onINP(enviar); onCLS(enviar);
```
La versión con **attribution** te dice qué elemento fue el LCP, qué interacción fue lenta y qué se desplazó: datos accionables, no solo números. Segmenta por ruta y tipo de dispositivo.

### Errores comunes
- `loading="lazy"` en la imagen principal.
- Optimizar a ciegas sin saber qué tramo del LCP domina.
- Medir solo en laboratorio y en un portátil potente.
- Añadir scripts de terceros sin medir su coste en INP.
- Pensar que un buen promedio basta: lo que cuenta es el **p75**.

### En resumen
**LCP ≤ 2,5 s, INP ≤ 200 ms, CLS ≤ 0,1, en el p75 de usuarios reales.** Descompón el LCP para saber qué arreglar, libera el hilo principal para el INP y reserva espacio para evitar CLS. Campo para decidir, laboratorio para depurar.
