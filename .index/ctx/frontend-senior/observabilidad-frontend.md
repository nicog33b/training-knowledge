# Subtema: Observabilidad en el frontend [frontend-senior/observabilidad-frontend]
Errores con contexto y source maps, RUM, logs de eventos, feature flags y lanzamientos graduales para detectar y revertir problemas rápido.

## Observabilidad en el frontend

Cuando algo falla en producción, el frontend es una **caja negra** que corre en miles de dispositivos, navegadores, extensiones y redes distintas. La observabilidad es poder responder **"¿qué les pasa a los usuarios ahora, y por qué?"** sin tener que reproducirlo en tu máquina.

### Las señales
1. **Errores**: excepciones, promesas rechazadas, fallos de carga de recursos y de chunks.
2. **Rendimiento**: Web Vitals y tiempos propios (RUM).
3. **Peticiones**: latencia y tasa de error de las APIs vistas **desde el cliente** (incluye la red del usuario).
4. **Eventos de producto**: pasos de embudos y uso de funcionalidades.
5. **Trazas**: una petición seguida desde el clic hasta la base de datos.

### Errores con contexto
```ts
Sentry.init({
  dsn, release: import.meta.env.VITE_RELEASE, environment: 'production',
  tracesSampleRate: 0.1,
  beforeSend(evento) { return limpiarDatosPersonales(evento); },
});
```
- Captura de **errores no controlados** (`error`, `unhandledrejection`) y de los que capturas tú pero importan.
- **Source maps** subidos a la herramienta en cada build (y asociados a la **release**), para ver tu código original y la línea exacta.
- **Contexto**: versión, ruta, navegador y sistema, acciones previas (**breadcrumbs**: clics, navegaciones, peticiones), id de usuario **seudonimizado**, feature flags activas.
- **Agrupación** inteligente y alertas por **tasa** (errores por sesión, usuarios afectados) o por error **nuevo** tras un despliegue, no por cada aparición.
- Filtra el ruido: extensiones del navegador, bots, `ResizeObserver loop` y errores de scripts de terceros sin información (`Script error.`, por CORS).

### Error boundaries
```tsx
<ErrorBoundary fallback={<PanelNoDisponible onReintentar={reset} />} onError={(e, info) => reportar(e, info)}>
  <PanelRecomendaciones />
</ErrorBoundary>
```
Un **error boundary** captura errores de render de su subárbol: un widget roto muestra un mensaje y una opción de reintentar en lugar de **dejar la página en blanco**, y queda registrado. Colócalos por zonas independientes (por ruta, por panel), no uno solo en la raíz. No capturan errores de manejadores de eventos ni asíncronos: esos se reportan aparte.

### Fallos típicos del frontend que hay que vigilar
- **Chunks que no cargan** tras un despliegue (`ChunkLoadError`): el usuario con la pestaña abierta pide un archivo de la versión anterior que ya no existe. Mantén los archivos de versiones anteriores un tiempo y, si falla la carga, recarga la página una vez.
- **Errores de hidratación** (HTML distinto en servidor y cliente).
- Peticiones que fallan **solo en ciertas redes** o países (bloqueos, proxies).
- **Fallos silenciosos**: nada lanza error, pero la conversión cae ("el botón de pagar está tapado por un banner en Safari iOS").

### Métricas de producto como alarma
Los errores no lo ven todo. Vigila también **eventos de negocio**: inicios y finalizaciones de checkout, registros, búsquedas sin resultados. Una caída brusca del ratio "pago iniciado → pago completado" tras un despliegue es un incidente aunque no haya ni un error.

### Trazas de punta a punta
Propaga un **id de traza** (cabecera `traceparent` de W3C Trace Context, con OpenTelemetry) desde el navegador en cada petición. Así, ante "el checkout tarda 8 s", ves si el tiempo se va en la red del usuario, en la API, en un servicio interno o en la base de datos.

### Lanzar con red de seguridad
- **Feature flags**: desplegar código **apagado** y encenderlo por porcentaje, país, tipo de usuario o equipo interno. Separan **desplegar** (técnico) de **lanzar** (producto).
- **Despliegue gradual** (*canary*): 1 % → 10 % → 50 % → 100 %, comparando errores y métricas de la versión nueva con la anterior. Si empeora, **revertir** apagando el flag o volviendo a la versión previa en minutos.
- **Limpieza de flags**: cada flag tiene dueño y fecha de retirada. Un código lleno de flags viejos es deuda y una fuente de combinaciones nunca probadas.
- **Compatibilidad entre versiones**: un usuario con la pestaña abierta puede tener el **JS viejo** contra la **API nueva** durante horas. Cambios de API compatibles hacia atrás, o detecta la versión y pide recargar.
La herramienta "Checklist de lanzamiento seguro en frontend" del curso recoge estos puntos.

### Privacidad y coste
- No registres datos personales, contenido de formularios ni tokens (que suelen aparecer en URLs y breadcrumbs). Limpia en `beforeSend`.
- En grabaciones de sesión, **enmascara** todo el texto e inputs por defecto.
- Respeta el **consentimiento** y la normativa aplicable.
- **Muestrea**: no necesitas el 100 % de las trazas ni de los eventos de rendimiento; sí casi todos los errores.

### Responder a un incidente
1. **Detectar** (alerta) y **evaluar** impacto: cuántos usuarios, qué rutas, desde qué versión.
2. **Mitigar** primero: apagar el flag, revertir el despliegue. Arreglar viene después.
3. **Comunicar** el estado.
4. **Post-mortem sin culpables**: qué pasó, por qué no se detectó antes y qué cambia (test, alerta, guarda en CI).

### Lo que cambia ser senior
No solo arreglas el bug: preguntas **por qué no se detectó antes** y añades la alerta, el test o el panel que lo habría detectado, y diseñas los lanzamientos para que revertir sea trivial.

### En resumen
**Errores con source maps, release y breadcrumbs; error boundaries por zona; RUM y métricas de producto como alarmas; trazas de punta a punta; feature flags y despliegues graduales para revertir en minutos; y privacidad por defecto.**

## Glosario usado
- API: Application Programming Interface. Contrato por el cual un programa expone funciones a otro.
- Latencia: Tiempo que tarda una petición en recibir respuesta.
- CI: Integración continua: cada cambio se construye y se prueba automáticamente en un servidor antes de integrarlo.
- Promesa: Objeto que representa un valor futuro: pendiente, cumplida con un valor o rechazada con un error.
- CORS: Mecanismo por el que un servidor permite, con cabeceras, que páginas de otro origen lean sus respuestas.
- Source map: Archivo que relaciona el código generado con el original para depurar y leer errores.
- Context: Mecanismo de React para pasar datos a muchos componentes sin pasarlos por props nivel a nivel.
- Error boundary: Componente que captura errores de sus hijos al renderizar y muestra una alternativa en lugar de romper toda la página.
- Chunk: Archivo JavaScript separado que genera el bundler, por ejemplo uno por ruta o por cada import() dinámico.
- RUM: Medición del rendimiento y los errores en los navegadores de usuarios reales.
- Breadcrumbs: Registro de las acciones previas del usuario que acompaña a un informe de error.
- Feature flag: Interruptor que activa o desactiva una funcionalidad en producción sin desplegar código.
- Despliegue gradual: Activar un cambio para un porcentaje creciente de usuarios vigilando métricas para revertir a tiempo.
- Error de hidratación: Fallo cuando el HTML del servidor no coincide con lo que renderiza el cliente al hidratar (fechas, random, window).
- Canary: Desplegar a un porcentaje pequeño y comparar sus métricas con la versión estable antes de ampliar.
- Post-mortem: Análisis sin culpables tras un incidente para entender causas del sistema y añadir lo que habría evitado o detectado el fallo.
- Traza distribuida: Seguimiento de una petición desde el navegador hasta la base de datos con un id propagado en cabeceras.

## Preguntas sugeridas al alumno
- (por-que) ¿Por qué los errores del frontend necesitan source maps?
- (comparar) Compara feature flags y ramas largas para lanzar una funcionalidad.
- (aplicar) Planifica el lanzamiento de un nuevo checkout.
- (que-pasa-si) ¿Qué pasa con usuarios que tienen la pestaña abierta cuando despliegas una API incompatible?
- (por-que) ¿Por qué medir eventos de producto además de errores?
- (error-comun) Error común: registrar el contenido de los formularios para depurar.
- (aplicar) Tras un despliegue aparecen muchos ChunkLoadError. ¿Qué está pasando y cómo lo mitigas?
- (por-que) ¿Por qué alertar por tasa de errores y no por cada error?

## Herramientas del curso en este subtema
- checklist: Checklist de lanzamiento seguro en frontend — Antes de abrir una funcionalidad importante a todos los usuarios.
