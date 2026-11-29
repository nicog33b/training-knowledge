# Subtema: Rendimiento a escala [frontend-senior/rendimiento-a-escala]
Presupuestos de rendimiento, RUM, perfilado del hilo principal, caché y CDN, y una cultura que evita que la web se degrade con cada release.

## Rendimiento a escala

El rendimiento no se arregla una vez: **se degrada con cada release** si nadie lo vigila. Un script de analítica por aquí, una librería de gráficos por allá, un banner nuevo… y en seis meses el INP se ha duplicado sin que ningún PR concreto pareciera culpable. A escala, el rendimiento es un problema de **proceso y cultura**, además de técnica.

### Presupuestos de rendimiento
Un **presupuesto** fija límites medibles y acordados:
| Tipo | Ejemplo |
|---|---|
| Peso | ≤ 170 KB de JS comprimido en la ruta inicial; ≤ 50 KB por chunk de ruta |
| Métricas de laboratorio | Lighthouse ≥ 90 en las 5 páginas clave; TBT ≤ 200 ms en perfil móvil |
| Métricas de campo | LCP ≤ 2,5 s e INP ≤ 200 ms en el p75 móvil |
| Cantidad | ≤ 3 dominios de terceros en la carga inicial |

- Se comprueban en **CI** (tamaño de bundle por ruta, Lighthouse CI en páginas clave) y en **producción** (RUM con alertas).
- Un PR que rompe el presupuesto **no se integra** sin una justificación explícita y un plan (o compensando: quitar otra cosa).
- Pon los números a partir de tu situación real y de lo que necesitan tus usuarios (dispositivos y redes), no copiados. La herramienta "Presupuesto de JavaScript para INP y LCP" del curso semi senior ayuda a estimarlos.

### RUM: medir a los usuarios de verdad
**RUM** (*Real User Monitoring*) envía las métricas de visitas reales:
- **Core Web Vitals** con **atribución** (qué elemento fue el LCP, qué interacción fue lenta y qué script la causó, qué se desplazó).
- **Dimensiones**: ruta, tipo de dispositivo, conexión, país, navegador, **versión desplegada**, feature flags activas, usuario nuevo o recurrente.
- **Percentiles** (p75, p95), nunca solo medias.
Así ves **regresiones por release** ("el INP de /checkout subió un 40 % con la versión 3.12") y priorizas donde están los usuarios, no tu portátil. CrUX da una vista pública agregada, pero con retraso y sin tus dimensiones: tu propio RUM es imprescindible a escala.

### Perfilar lo que importa
1. Del RUM: qué ruta y qué interacción van peor, en qué dispositivos.
2. Reproduce en laboratorio con **CPU y red ralentizadas** a ese perfil.
3. Panel **Performance**: tareas largas del hilo principal, scripting frente a estilos/layout/paint, de quién es cada tarea (tu código, React, un tercero).
4. **Long Animation Frames** (LoAF) en campo: qué scripts contribuyeron a los fotogramas lentos.
5. Profiler de React si el coste es de renderizado.
Optimiza lo que **el perfil** señala, no lo que intuyes.

### Palancas grandes, por orden de impacto típico
1. **Enviar menos JavaScript**: code splitting por ruta, eliminar dependencias, Server Components o islas para contenido, no hidratar lo que no es interactivo.
2. **Terceros**: analítica, chats, A/B testing, anuncios y etiquetas de marketing suelen ser lo más pesado y lo que nadie posee. **Inventaríalos** con dueño y coste, cárgalos diferidos o tras la interacción, usa *facades* (una imagen del chat que carga el widget real al pulsar) y evalúa moverlos a un worker.
3. **Caché y CDN**: estáticos con hash y `max-age` de un año e `immutable`; HTML cacheado en el borde cuando sea igual para todos; `stale-while-revalidate`; compresión Brotli; HTTP/2 o HTTP/3.
4. **Imágenes y fuentes**: CDN de imágenes con formato y tamaño automáticos, prioridad para la imagen LCP, subconjuntos de fuentes y `font-display`.
5. **Servidor**: TTFB bajo con caché, streaming y datos cerca del usuario.
6. **Navegación**: precarga de la siguiente ruta probable (*prefetch*, **Speculation Rules** para prerenderizar), y *bfcache* (no lo rompas con `unload` o `Cache-Control: no-store` innecesario).

### Rendimiento en el ciclo de desarrollo
- **Revisión de rendimiento** en features grandes: ¿qué JS añade?, ¿en qué ruta?, ¿qué peticiones nuevas?
- Toda dependencia nueva muestra su coste en el PR (bot de tamaño).
- Experimentos A/B que miden también el impacto en Web Vitals, no solo en conversión.
- Pruebas con dispositivos **de gama media** reales del mercado de tus usuarios.

### Cultura
- **Paneles visibles** por ruta y release, revisados en las reuniones del equipo.
- **Un responsable** por métrica y por presupuesto (si es de todos, no es de nadie).
- Conectar con el negocio: estudios propios de correlación entre velocidad y conversión, o experimentos que ralentizan a propósito una muestra, convencen más que "Google lo pide".
- Celebrar mejoras y hacer post-mortem de regresiones grandes como de cualquier incidente.

### Errores comunes
- Optimizar una vez, en un "sprint de rendimiento", y no poner guardas.
- Medir solo con Lighthouse en el portátil del equipo.
- Mirar medias en lugar de percentiles.
- Dejar que marketing añada etiquetas sin pasar por ningún control.
- Presupuestos que nadie hace cumplir.

### En resumen
**Presupuestos acordados y comprobados en CI y en producción, RUM con atribución y versión para ver regresiones por release, perfilar antes de optimizar, atacar primero el JavaScript y los terceros, y una cultura con dueños, paneles y consecuencias.**

## Glosario usado
- HTTP: Protocolo de petición-respuesta de la web: el cliente envía un método (GET, POST…) a una URL y el servidor responde con un código de estado y un cuerpo.
- CI: Integración continua: cada cambio se construye y se prueba automáticamente en un servidor antes de integrarlo.
- PR: Pull request: propuesta de cambio de código que otros revisan y prueban antes de integrarla a la rama principal.
- Hilo principal: Hilo del navegador donde corre el JavaScript de la página y que además pinta y responde a la interacción.
- Web Worker: Hilo aparte del navegador para ejecutar JavaScript pesado sin bloquear el hilo principal.
- Paint: Fase en la que el navegador rellena los píxeles de cada caja (texto, colores, bordes, sombras).
- INP: Latencia de las interacciones hasta el siguiente pintado durante toda la visita; bueno ≤ 200 ms. Sustituyó a FID en 2024.
- LCP: Tiempo hasta que se pinta el elemento más grande visible; bueno ≤ 2,5 s.
- Lighthouse: Herramienta de laboratorio que audita rendimiento, accesibilidad y buenas prácticas de una página.
- React: Librería para construir interfaces como funciones del estado, con componentes y reconciliación del DOM.
- Re-render: Volver a ejecutar un componente para obtener la nueva descripción de la UI tras un cambio.
- TTFB: Tiempo hasta que llega el primer byte de la respuesta del servidor.
- Code splitting: Dividir el JavaScript en partes que se cargan cuando se necesitan (por ruta o con import dinámico).
- Core Web Vitals: Métricas de experiencia de Google: LCP (carga), INP (respuesta) y CLS (estabilidad), medidas en campo al percentil 75.
- Percentil 75: Valor por debajo del cual está el 75 % de las mediciones; umbral usado en Core Web Vitals.
- Tarea larga: Trabajo en el hilo principal de más de 50 ms que impide responder a la interacción.
- CrUX: Conjunto público de datos de campo de usuarios de Chrome sobre Core Web Vitals.
- Server Components: Componentes que se ejecutan solo en el servidor y no envían su JavaScript al cliente.
- Hidratación: Ejecutar en el navegador los componentes de un HTML renderizado en servidor para conectarles eventos y estado.
- CDN: Red de servidores repartidos geográficamente que sirve contenido desde el punto más cercano al usuario.
- Chunk: Archivo JavaScript separado que genera el bundler, por ejemplo uno por ruta o por cada import() dinámico.
- TBT: Tiempo total bloqueado por tareas largas durante la carga en laboratorio; aproximación de laboratorio para el INP.
- Profiler: Pestaña de React DevTools que graba renders, su duración y por qué se produjo cada uno.
- Islas: Página mayormente estática en la que solo se hidratan los componentes interactivos.
- Presupuesto de rendimiento: Límites medibles (KB de JS, LCP, INP) que un cambio no debe superar, comprobados en CI y producción.
- RUM: Medición del rendimiento y los errores en los navegadores de usuarios reales.
- Feature flag: Interruptor que activa o desactiva una funcionalidad en producción sin desplegar código.
- Long Animation Frames: API que informa de los fotogramas lentos y de qué scripts contribuyeron, útil para atribuir el INP en campo.
- Speculation Rules: API para indicar al navegador qué páginas precargar o prerenderizar antes de que el usuario navegue.
- bfcache: Caché del navegador que restaura al instante una página al ir atrás o adelante; se rompe con unload o no-store innecesario.
- Post-mortem: Análisis sin culpables tras un incidente para entender causas del sistema y añadir lo que habría evitado o detectado el fallo.

## Preguntas sugeridas al alumno
- (por-que) ¿Por qué el rendimiento empeora solo si nadie lo vigila?
- (aplicar) Define un presupuesto de rendimiento para la página de producto.
- (comparar) Compara optimizar por intuición y optimizar por perfil.
- (que-pasa-si) ¿Qué pasa si añades un chat de soporte de terceros a todas las páginas?
- (por-que) ¿Por qué el RUM debe registrar la versión desplegada?
- (error-comun) Error común: confiar en que «el CDN lo hace rápido».
- (por-que) ¿Por qué los scripts de terceros suelen ser la palanca de rendimiento más grande y la más descuidada?
- (aplicar) El INP de /checkout subió un 40 % y nadie sabe por qué. ¿Cómo lo investigas?

## Herramientas del curso en este subtema
- checklist: Checklist de lanzamiento seguro en frontend — Antes de abrir una funcionalidad importante a todos los usuarios.
