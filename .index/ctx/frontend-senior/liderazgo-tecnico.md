# Subtema: Liderazgo técnico sin cargo [frontend-senior/liderazgo-tecnico]
Revisiones de código que enseñan, mentoría, estimación con incertidumbre, deuda técnica negociada y hacer crecer al equipo.

## Liderazgo técnico sin cargo

Ser senior no es solo entregar más código: es hacer que **el equipo** entregue mejor. Gran parte de ese trabajo no tiene cargo formal ni aparece en los tickets: revisar, enseñar, desatascar, estimar con honestidad, decir que no a tiempo y dejar el sistema mejor de lo que estaba.

### Revisiones de código que enseñan
- Prioriza **lógica, diseño y riesgos** sobre estilo (que lo resuelvan el linter y Prettier).
- Explica el **porqué** y distingue lo obligatorio de la sugerencia (`bloqueante:`, `sugerencia:`, `nit:`, `pregunta:`).
- Haz **preguntas** en vez de órdenes cuando el autor puede descubrirlo ("¿qué pasa si la lista llega vacía?").
- Revisa **pronto** (idealmente en horas): un PR esperando dos días bloquea a alguien y produce PRs más grandes.
- Para cambios grandes o polémicos, una conversación de 15 minutos vale más que 40 comentarios.
- **Reconoce lo bueno**; el feedback solo negativo enseña a esconder.
- Acepta que hay más de una forma correcta: no bloquees por preferencias.

### Mentoría
- Empareja en tareas **reales**: deja que la otra persona **conduzca** y tú guía.
- Ajusta la ayuda al nivel: **ejemplos resueltos** y pasos concretos para quien empieza; problemas abiertos y preguntas para quien ya sabe. Retira el andamiaje a medida que crece.
- Resiste la tentación de arreglarlo tú: es más rápido hoy y más lento siempre.
- Da **feedback** concreto, pronto y en privado si es negativo: situación, comportamiento, impacto ("en la revisión de ayer, el PR tenía 1.200 líneas; eso hizo que nadie lo revisara a fondo").
- Ayuda a cada persona a tener **objetivos de crecimiento** y oportunidades para practicarlos (liderar una feature, presentar un ADR).

### Estimar con incertidumbre
Las estimaciones son **rangos con supuestos**, no promesas:
> "3–6 días si la API de envíos ya devuelve los plazos; si hay que pedirle el cambio al equipo de logística, 2 semanas."
- Divide en partes pequeñas; las piezas de más de unos días esconden incógnitas.
- Identifica las **incógnitas** y reduce primero la mayor con un **spike** (investigación acotada en tiempo: "dos días para saber si la librería soporta X").
- Compara con trabajos parecidos que ya hicisteis (estimación por referencia) en lugar de imaginar desde cero.
- **Comunica pronto** cuando la realidad cambia: avisar el martes de que no llega el viernes es planificación; avisar el viernes es una sorpresa.
- Distingue estimación (lo que creemos), objetivo (lo que el negocio quiere) y compromiso (lo que prometemos).

### Alcance y "no"
Un senior protege al equipo de comprometerse con lo imposible:
- Ofrece **opciones**: "Para el viernes podemos tener el pago con tarjeta; PayPal, la semana siguiente."
- Recorta **alcance** antes que calidad (accesibilidad, tests, seguridad no son negociables).
- Explica costes ocultos: mantenimiento, soporte, rendimiento.

### Deuda técnica, comunicada
Hazla **visible** y conéctala con el negocio (ver "Migraciones incrementales y deuda técnica"): "este módulo provoca el 40 % de nuestros bugs" convence más que "el código es feo".

### Desatascar y coordinar
- Detecta **bloqueos** entre equipos y resuélvelos hablando con la persona adecuada, no con más tickets.
- Escribe: documentos de diseño, RFCs, resúmenes de decisiones. Escribir bien es una de las habilidades que más escala.
- Facilita reuniones técnicas con objetivo, agenda y decisión documentada.

### Incidentes
En un incidente, el liderazgo es calma y orden: alguien coordina, alguien investiga, alguien comunica. Primero **mitigar** (revertir, apagar el flag), después investigar. El **post-mortem sin culpables** busca causas del sistema (por qué fue posible y por qué no se detectó), no personas.

### Multiplicar
- Automatiza tareas repetitivas (scripts, generadores, plantillas de proyecto).
- Mejora el **onboarding**: que alguien nuevo haga su primer PR en el primer día.
- Escribe guías y ejemplos (cómo hacemos formularios, cómo añadimos una ruta).
- Comparte lo que aprendes (charlas internas cortas, notas).
- Si el equipo depende de ti para todo, aún no has terminado tu trabajo de senior: el objetivo es que puedan hacerlo sin ti.

### Errores comunes
- Ser el "héroe" que lo arregla todo de noche y crea dependencia.
- Revisiones que bloquean por preferencias personales.
- Estimaciones de un número sin supuestos.
- Decir que sí a todo y quemar al equipo.
- Feedback vago ("deberías ser más proactivo") que nadie sabe cómo aplicar.

### En resumen
**Revisa pronto y enseñando, mentoriza dejando conducir, estima en rangos con supuestos y reduce incógnitas con spikes, recorta alcance antes que calidad, coordina por escrito y mide tu impacto por lo que el equipo puede hacer sin ti.**

## Glosario usado
- API: Application Programming Interface. Contrato por el cual un programa expone funciones a otro.
- PR: Pull request: propuesta de cambio de código que otros revisan y prueban antes de integrarla a la rama principal.
- Promesa: Objeto que representa un valor futuro: pendiente, cumplida con un valor o rechazada con un error.
- ESLint: Herramienta que analiza el código y avisa de errores probables y malas prácticas según reglas configurables.
- Prettier: Formateador automático de código que deja el estilo igual para todo el equipo.
- Feature flag: Interruptor que activa o desactiva una funcionalidad en producción sin desplegar código.
- ADR: Documento corto que registra una decisión de arquitectura: contexto, opciones, decisión y consecuencias.
- Deuda técnica: Costo futuro de atajos o diseños que ya no encajan; se paga en lentitud y bugs hasta que se corrige.
- Spike: Investigación o prototipo acotado en el tiempo para reducir una incógnita antes de estimar o decidir.
- Post-mortem: Análisis sin culpables tras un incidente para entender causas del sistema y añadir lo que habría evitado o detectado el fallo.
- RFC: Documento que propone una decisión antes de tomarla para recoger comentarios de varios equipos con plazo.

## Preguntas sugeridas al alumno
- (por-que) ¿Por qué marcar los comentarios de revisión como «nit» u «opcional»?
- (aplicar) Da una estimación para una feature con una API que aún no existe.
- (comparar) Compara mentorizar dando la solución y guiando con preguntas.
- (que-pasa-si) ¿Qué pasa si presentas la deuda técnica como «el código es feo»?
- (por-que) ¿Por qué revisar PR pronto es parte del trabajo senior?
- (error-comun) Error común: ser el único que sabe cómo funciona una parte crítica.
- (por-que) ¿Por qué una estimación debe ser un rango con supuestos y no un número?
- (aplicar) Un compañero junior te pide que le arregles el bug porque tú lo harías en 10 minutos. ¿Qué haces?
