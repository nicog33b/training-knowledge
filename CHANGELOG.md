# Changelog

Cambios visibles de la plataforma y los cursos. El detalle de tareas está en `tasks.md`; el porqué de cada decisión, en `research/decisions/`.

## 2026-11-29 — Cursos de frontend completos

### Mejorado
- **Ruta Frontend de junior a senior**, de 27 a **53 subtemas** y de unas 8.200 a unas **46.000 palabras**. Cada subtema ahora tiene ejemplos de código, tablas de comparación, errores comunes y un resumen final.
  - **Junior (20)**: nuevos *Cómo funciona la web y cómo pinta el navegador*, *Formularios HTML*, *Imágenes, fuentes y multimedia*, *CSS moderno*, *Objetos, arrays y funciones*, *Almacenamiento en el navegador*, *Terminal, Node, npm y Vite*, *Depurar con DevTools*, *React: primeros pasos* y un **proyecto guiado** completo (buscador de películas).
  - **Semi Senior (18)**: nuevos *TypeScript avanzado*, *Hooks y composición*, *Formularios en React*, *Routing y navegación*, *Consumir APIs: REST, GraphQL y contratos*, *Estilos a escala*, *Calidad de código y CI*, *Rendimiento en React* e *Internacionalización*.
  - **Senior (15)**: nuevos *Server Components, Server Actions y meta-frameworks*, *Tiempo real, offline y sincronización*, *Estrategia de calidad y testing a escala*, *Entrega continua y despliegue*, *Seguridad a escala (OAuth/OIDC, CSP, cadena de suministro)*, *Migraciones incrementales y deuda técnica* y *System design: casos resueltos* (autocompletar, feed infinito, editor colaborativo).
- **Laboratorio**: de 162 a **372 preguntas** con respuesta modelo y de 5 a **21 simulaciones** (p. ej. «¿Qué regla gana?» de especificidad, rangos de semver, «¿Se re-renderiza el hijo?», «¿Necesita un efecto?», «¿Server o Client Component?», canal de tiempo real).
- **Herramientas nuevas**: «¿Dónde guardo este dato en el navegador?», «Depurar paso a paso», «¿Necesito un useEffect?», «Revisión de PR de semi senior», «¿Qué técnica de tiempo real necesito?» y «Checklist de system design frontend»; las existentes aparecen también en los subtemas nuevos relacionados.
- **Glosario**: de 117 a **330 términos** en los tres cursos.

## 2026-11-26 — Plataforma de estudio y 6 cursos nuevos

### Nuevo
- **Herramientas por curso** con constructores comunes (`calculadora`, `decision`, `checklist`, `comparador`, `plantilla`): cada curso declara las suyas en `modules/<id>/tools/*.yaml`; `pnpm tk tool list|new|import`. 20 herramientas en los cursos nuevos y 4 en AWS e inglés.
- **Estudiar como…** en cada subtema de cualquier curso: esquema, mapa (Mermaid) + «Haz tu mapa», tarjetas, completar huecos, «Explícalo» y pregunta previa. Mapa del curso en `/<curso>/mapa/`.
- **Repaso espaciado** (`/<curso>/repaso/`) y **tarjetas** (`/<curso>/tarjetas/`) alimentados por las marcas del lab y las tarjetas propias.
- **Rutas de aprendizaje** (`paths/*.yaml`, `/rutas/`) y nivel por curso.
- **Entrar, registro y perfil** (vista previa sin servidor; los datos quedan en el navegador).
- **Cursos**: IA dentro de aplicaciones, RAG, Ingeniería de software con IA · nivel pro, Frontend Junior, Semi Senior y Senior (60 subtemas, 360 preguntas, 12 simulaciones).

### Mejorado
- **Accesibilidad**: panel con perfiles (Dislexia, Baja visión, Concentración), ancho de línea, alto contraste, modo foco, reducir movimiento, glosario discreto, interfaz grande y lectura en voz alta. Sin filtros de color ni «lectura biónica» (sin evidencia).
- **Menú de selección**: barra minimalista con iconos, definición del glosario, crear tarjeta, escuchar, copiar con fuente y «Hazlo diagrama».
- **Chat**: dibuja diagramas Mermaid.
- **Evidencia**: 19 fuentes y 6 decisiones nuevas en `research/`.

### Corregido
- Los tooltips del glosario ensanchaban la página en móvil (scroll horizontal).
