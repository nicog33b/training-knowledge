# Subtema: Decisiones técnicas y ADR [frontend-senior/decisiones-y-adr]
Cómo decidir con compromisos explícitos, documentar en Architecture Decision Records y revisar decisiones cuando cambia el contexto.

## Decisiones técnicas y ADR

Un senior se distingue menos por saber la respuesta correcta y más por **decidir bien con información incompleta**, hacer visibles los compromisos y **dejar el porqué por escrito**. Las decisiones mal documentadas se vuelven a discutir cada seis meses, o se mantienen por inercia cuando el contexto ya cambió.

### Decidir con compromisos explícitos
1. **Contexto y problema**: qué necesitamos y qué restricciones hay (plazo, equipo, presupuesto, requisitos no funcionales como rendimiento, accesibilidad, seguridad).
2. **Opciones reales**: al menos dos, incluida "no hacer nada" o "lo más simple que podría funcionar".
3. **Criterios ponderados**: rendimiento, coste, complejidad operativa, curva de aprendizaje, madurez y comunidad, encaje con lo existente, **reversibilidad**, riesgo.
4. **Evidencia**: prototipo, medición, experiencia de otros equipos, documentación.
5. **Decisión y consecuencias**: lo que ganamos y lo que **aceptamos perder**.
Una tabla con las opciones en columnas y los criterios en filas ayuda a que la discusión sea sobre criterios y pesos, no sobre preferencias.

### Reversibles e irreversibles
- **Reversibles** ("puertas de doble sentido": una librería de utilidades, la estructura de una carpeta): decide rápido, con poca gente, y aprende.
- **Irreversibles o caras de revertir** (framework principal, modelo de autenticación, arquitectura de microfrontends, formato de datos persistidos): más análisis, prototipo, opinión de más gente y plan de salida.
Tratar todas las decisiones como irreversibles paraliza; tratarlas todas como reversibles acumula costes enormes.

### ADR
Un **Architecture Decision Record** es un documento corto (una o dos páginas) por decisión importante. Estructura habitual:
```md
# ADR-014: Usar TanStack Query para datos del servidor
- Estado: aceptada · Fecha: 2026-11-29 · Autores: equipo web
## Contexto
Cada pantalla gestiona carga, caché y errores con useEffect; hay datos duplicados y bugs de sincronización…
## Decisión
Adoptamos TanStack Query para todos los datos del servidor nuevos; migración progresiva de los existentes.
## Alternativas consideradas
- SWR: más ligera, menos funciones de mutación e invalidación.
- Store global propio: reinventar caché, deduplicación y revalidación.
## Consecuencias
+ Menos código y estados de carga consistentes. − Una dependencia más y conceptos que aprender (claves, staleTime).
Revisar si migramos a Server Components en las rutas públicas.
```
- Se guarda en el **repositorio** (`docs/adr/`) junto al código y se revisa como un PR: la discusión queda enlazada.
- **No se edita para cambiar la historia**: si la decisión cambia, se escribe un ADR nuevo que **reemplaza** al anterior (estado: reemplazada por ADR-031).
- Responde a la pregunta de todo recién llegado: "¿por qué está hecho así?".
La herramienta "Plantilla de ADR" del curso genera esta estructura.

### RFC: decidir en grupo
Para decisiones que afectan a varios equipos, un **RFC** (*request for comments*) se escribe **antes** de decidir: problema, propuesta, alternativas, preguntas abiertas y fecha límite para comentarios. Al cerrarse, la decisión se resume en un ADR. Ventajas: participación asíncrona, menos reuniones, más voces (no solo las de quien habla más alto).

### Evidencia y prototipos
Un prototipo de dos días o un **benchmark** con datos reales puede ahorrar meses. Cita las fuentes (documentación, artículos, datos propios) y su fiabilidad: un post de blog con un caso de juguete no pesa lo mismo que una medición en tu aplicación. Desconfía de la evidencia que solo confirma lo que ya querías.

### Sesgos frecuentes
- **Novedad**: lo nuevo parece mejor porque es nuevo.
- **Currículum**: elegir lo que queremos aprender en lugar de lo que necesita el producto.
- **Coste hundido**: seguir con una decisión porque ya invertimos mucho.
- **Autoridad**: "Google lo hace así" (con otro problema, otra escala y otro equipo).
Nombrarlos en la discusión ayuda a corregirlos.

### Revisar decisiones
Pon **fecha o condición de revisión** ("si superamos 1 M de usuarios", "en 6 meses", "si la versión 2 de la librería no sale este año"). Cambiar una decisión cuando cambia el contexto no es un fracaso; mantenerla por inercia, sí. Y "en desacuerdo, pero me comprometo" (*disagree and commit*) es sano una vez decidido: se ejecuta bien, y se revisa con datos.

### Errores comunes
- Decisiones en reuniones sin rastro escrito.
- ADR que solo describen la opción elegida, sin alternativas ni costes.
- Editar ADR antiguos en lugar de reemplazarlos.
- Análisis interminable para decisiones reversibles.
- "Lo decidimos así porque sí" seis meses después, cuando ya nadie recuerda el motivo.

### En resumen
**Contexto, opciones reales, criterios, evidencia, decisión y consecuencias, en un ADR corto en el repositorio.** Rápido en lo reversible, cuidadoso en lo irreversible, RFC cuando afecta a varios equipos, y fecha de revisión para no decidir por inercia.

## Glosario usado
- Repositorio: Carpeta de un proyecto bajo control de versiones (normalmente Git) con todo su historial de cambios.
- PR: Pull request: propuesta de cambio de código que otros revisan y prueban antes de integrarla a la rama principal.
- Commit: Instantánea de cambios en Git con autor, fecha y mensaje.
- Microfrontends: Dividir una aplicación frontend en partes desplegables por separado por equipos distintos.
- ADR: Documento corto que registra una decisión de arquitectura: contexto, opciones, decisión y consecuencias.
- RFC: Documento que propone una decisión antes de tomarla para recoger comentarios de varios equipos con plazo.
- Decisión reversible: Decisión barata de deshacer; se toma rápido y con poca gente, al contrario que las irreversibles.

## Preguntas sugeridas al alumno
- (aplicar) ¿Qué secciones tiene un ADR?
- (por-que) ¿Por qué no se edita un ADR cuando la decisión cambia?
- (comparar) Compara decisiones reversibles e irreversibles.
- (que-pasa-si) ¿Qué pasa si una decisión técnica se toma en una reunión sin dejar registro?
- (por-que) ¿Por qué incluir «no hacer nada» como opción?
- (error-comun) Error común: elegir tecnología por popularidad sin criterios.
- (por-que) ¿Por qué no se edita un ADR antiguo cuando cambia la decisión?
- (comparar) Compara un RFC y un ADR.

## Herramientas del curso en este subtema
- plantilla: Plantilla de ADR — Escribe un Architecture Decision Record de una página: contexto, opciones, decisión y consecuencias, listo para guardar en el repositorio.
