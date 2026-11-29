# Subtema: Estrategia de calidad y testing a escala [frontend-senior/estrategia-de-calidad]
Qué probar en cada capa, tests de contrato, regresión visual, tests inestables, cobertura con criterio y cómo hacer que la CI sea rápida y fiable.

## Estrategia de calidad y testing a escala

En un equipo pequeño, "escribir tests" basta. A escala, la pregunta es otra: **¿qué combinación de comprobaciones nos da la confianza suficiente para desplegar varias veces al día, sin que la CI tarde una hora ni falle al azar?** Eso es una estrategia, y diseñarla es trabajo de senior.

### Pensar en riesgo, no en cobertura
Empieza por **qué no puede romperse**: pago, registro, login, flujos legales, accesibilidad de las tareas principales. Para cada flujo crítico, decide en qué capa se protege mejor:
| Capa | Protege | Velocidad | Fragilidad |
|---|---|---|---|
| Tipos y lint | erratas, contratos, malas prácticas | instantáneo | nula |
| Unitarios | lógica pura y casos límite | ms | baja |
| Componente/integración | comportamiento de pantallas con red simulada | s | baja si se consulta por rol |
| Contrato | que frontend y API coinciden | s | baja |
| Regresión visual | cambios de aspecto no deseados | s–min | media (ruido) |
| E2E | flujos críticos completos en navegador real | min | media-alta |
| Monitorización sintética | que producción funciona ahora | continuo | media |

La mayor parte del esfuerzo en frontend rinde en **integración**; los e2e, pocos y dedicados a los flujos que valen dinero o reputación.

### Tests de contrato
El frontend simula la API con MSW, el backend tiene sus tests… y aun así se rompen al integrarse porque cada uno asumió algo distinto. Soluciones:
- **Tipos generados** del esquema (OpenAPI, GraphQL) en ambos lados: el build falla si divergen.
- **Contratos dirigidos por el consumidor** (Pact y similares): el frontend publica lo que espera de cada endpoint y la CI del backend verifica que lo cumple antes de desplegar.
- Los **mocks de MSW se generan** desde el esquema o se validan contra él, para que no se queden obsoletos.

### Regresión visual sin ruido
- Capturas de **componentes en Storybook** (cada estado y tema) y de unas pocas **páginas clave**.
- Entorno determinista: fuentes cargadas, animaciones desactivadas, datos fijos, fecha congelada, mismo navegador y sistema (en contenedor).
- Umbral de diferencia y revisión humana de los cambios aceptados; si nadie revisa las diferencias, la herramienta no sirve.

### Tests inestables: una política
Un test **inestable** (*flaky*) que falla una de cada veinte veces con 300 tests hace que casi todas las ejecuciones fallen y enseña al equipo a pulsar "reintentar" sin mirar. Política sana:
1. **Detectar**: la CI registra tests que pasan tras reintento.
2. **Cuarentena** con dueño y plazo (no se borran ni se ignoran en silencio).
3. **Arreglar la causa**: esperas fijas, datos compartidos entre tests, dependencia del orden, de la hora, de animaciones o de servicios externos reales.
4. Métrica visible: tasa de inestabilidad por suite.

### Que la CI sea rápida
- **Solo lo afectado**: en un monorepo, ejecutar tests de los paquetes que cambian y de sus dependientes (Nx, Turborepo).
- **Caché** de resultados de tareas (local y remota): un paquete sin cambios no se vuelve a probar.
- **Paralelizar** y repartir (*sharding*) los e2e entre máquinas.
- Separar el carril rápido obligatorio (minutos) de suites largas nocturnas o previas a la release.
- Objetivo: feedback principal en menos de unos 10 minutos.

### Cobertura con criterio
La cobertura de líneas dice qué código **no** se ejecuta en ningún test (útil), pero no si las aserciones valen algo. Úsala para **encontrar huecos en código crítico**, no como objetivo global ("80 % o no se integra" produce tests que no comprueban nada). Los **tests de mutación** (Stryker) miden mejor si los tests detectan cambios en la lógica, en módulos donde importa.

### Accesibilidad en la estrategia
- axe automático en tests de componentes y en e2e de páginas clave.
- Tests de **teclado** en componentes interactivos del design system.
- Auditorías manuales periódicas con lector de pantalla de los flujos principales, y personas usuarias de tecnologías de apoyo cuando sea posible.

### Probar en producción (con cuidado)
- **Monitorización sintética**: un e2e mínimo contra producción cada pocos minutos (puede alguien entrar, buscar y llegar al pago).
- **Despliegues graduales** con comparación automática de métricas (canary analysis).
- **Feature flags** para probar con usuarios internos antes que con todos.

### Calidad es más que tests
- **Definición de hecho** compartida (tests, accesibilidad, analítica, documentación, flag).
- Revisión de código centrada en riesgos.
- **Post-mortems** que añaden la guarda que faltaba.
- Datos: tasa de fallos en producción por despliegue, tiempo de recuperación, defectos escapados por área. Mejora donde duele.

### Errores comunes
- Pirámide invertida: cientos de e2e lentos y frágiles, casi ninguna integración.
- Mocks escritos a mano que ya no se parecen a la API real.
- Cobertura como objetivo.
- Tolerar tests inestables "porque con reintentar pasa".
- Una CI de 45 minutos que todo el mundo intenta saltarse.

### En resumen
**Parte del riesgo de cada flujo, protege cada uno en la capa más barata que lo detecte, añade contratos y regresión visual deterministas, ten una política contra tests inestables, haz la CI rápida con caché y solo lo afectado, y usa la cobertura para encontrar huecos, no como meta.**

## Glosario usado
- API: Application Programming Interface. Contrato por el cual un programa expone funciones a otro.
- CI: Integración continua: cada cambio se construye y se prueba automáticamente en un servidor antes de integrarlo.
- Lector de pantalla: Software que lee en voz alta (o en braille) la interfaz usando el árbol de accesibilidad: NVDA, JAWS, VoiceOver, TalkBack.
- Componente: Pieza reutilizable de interfaz; en React, una función que recibe props y devuelve lo que se pinta.
- Test de extremo a extremo: Prueba que recorre un flujo completo en un navegador real (Playwright, Cypress).
- MSW: Herramienta que intercepta peticiones de red para simular la API en tests y desarrollo.
- Regresión visual: Test que compara capturas de la interfaz con una referencia para detectar cambios visuales no deseados.
- Design system: Conjunto de tokens, componentes, patrones y documentación que hace consistente la interfaz de un producto.
- GraphQL: Lenguaje de consultas en el que el cliente pide exactamente los campos que necesita a un endpoint con esquema tipado.
- OpenAPI: Especificación que describe una API REST; de ella se generan tipos y clientes para el frontend.
- Feature flag: Interruptor que activa o desactiva una funcionalidad en producción sin desplegar código.
- Monorepo: Un repositorio con varios paquetes o apps que comparten herramientas y permiten cambios atómicos entre ellos.
- Turborepo: Orquestadores de monorepo que ejecutan solo las tareas afectadas y cachean sus resultados local y remotamente.
- Storybook: Catálogo vivo y entorno aislado para desarrollar, documentar y probar componentes en todos sus estados.
- Canary: Desplegar a un porcentaje pequeño y comparar sus métricas con la versión estable antes de ampliar.
- Post-mortem: Análisis sin culpables tras un incidente para entender causas del sistema y añadir lo que habría evitado o detectado el fallo.
- Monitorización sintética: Pruebas automáticas que recorren flujos críticos contra producción cada pocos minutos.
- Test de contrato: Test que verifica que cliente y API siguen de acuerdo sobre la forma de peticiones y respuestas.
- Test de mutación: Introduce cambios en el código para comprobar si los tests los detectan; mide la calidad de las aserciones.
- Test inestable: Test que a veces pasa y a veces falla sin cambios en el código; erosiona la confianza en la CI.
- Sharding: Repartir una suite de tests entre varias máquinas para que termine antes.

## Preguntas sugeridas al alumno
- (por-que) ¿Por qué la cobertura del 80 % como requisito para integrar suele salir mal?
- (aplicar) Frontend y backend tienen tests en verde, pero la integración se rompe al desplegar. ¿Qué añadirías?
- (comparar) Compara un test e2e y un test de integración con MSW para el formulario de registro.
- (que-pasa-si) ¿Qué pasa si toleráis tests inestables porque 'con reintentar pasa'?
- (aplicar) ¿Cómo haces que una CI de 45 minutos baje a menos de 10?
- (error-comun) ¿Qué hace falta para que la regresión visual no sea puro ruido?

## Simulaciones del subtema
- clasificar: ¿En qué capa lo proteges?
