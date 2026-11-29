---
title: Estrategia de calidad y testing a escala
summary: Qué probar en cada capa, tests de contrato, regresión visual, tests
  inestables, cobertura con criterio y cómo hacer que la CI sea rápida y fiable.
order: 8
section: produccion
status: done
requires: []
---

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
