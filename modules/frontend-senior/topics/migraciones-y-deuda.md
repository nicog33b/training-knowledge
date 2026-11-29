---
title: Migraciones incrementales y deuda técnica
summary: Strangler fig, codemods, migrar JS a TS o un framework por partes,
  medir la deuda y negociar tiempo para pagarla.
order: 12
section: liderazgo
status: done
requires:
  - decisiones-y-adr
---

## Migraciones incrementales y deuda técnica

Toda aplicación que dura acaba migrando: de JavaScript a TypeScript, de una librería abandonada a otra, de una SPA a un meta-framework, de un sistema de estilos a otro. Las reescrituras completas ("lo hacemos de cero en seis meses") tienen un historial pésimo: el producto viejo sigue cambiando, la versión nueva nunca alcanza a la vieja y el negocio pierde la paciencia. Un senior sabe **migrar por partes** sin parar la entrega.

### Strangler fig: estrangular, no reescribir
El patrón **strangler fig** (higuera estranguladora) reemplaza un sistema **trozo a trozo** mientras ambos conviven:
1. Pon una **capa de enrutado** delante (proxy, CDN o el propio router) que decide qué sirve lo viejo y qué lo nuevo.
2. Elige una **primera ruta** pequeña pero real (con tráfico, no un prototipo).
3. Constrúyela en la plataforma nueva y desvía el tráfico de esa ruta (con flag o porcentaje).
4. Repite ruta a ruta, de menor a mayor riesgo.
5. Cuando lo viejo ya no sirve nada, **retíralo**.
Cada paso entrega valor y se puede revertir. Claves: compartir lo transversal (autenticación, design system, analítica) entre ambos mundos, y no dejar la migración a medias años (la convivencia tiene coste).

### Migrar JavaScript a TypeScript
1. `tsconfig` con `allowJs` y `checkJs: false`: conviven `.js` y `.ts`.
2. Activa `strict` desde el principio **para los archivos nuevos y convertidos** (o por carpetas).
3. Convierte primero las **hojas** (utilidades sin dependencias) y los **bordes** (cliente de API con tipos generados), luego hacia el centro.
4. Permite `any` explícito y temporal con comentario, y **mide**: número de archivos `.js`, número de `any`, errores con `strict`. Que el número solo pueda bajar (una comprobación en CI).
5. Ninguna feature nueva en JavaScript.

### Migrar un framework o librería
- **Adaptador**: envuelve la librería vieja detrás de una interfaz propia (`useFecha`, `<Grafico>`); cambia la implementación detrás de la interfaz sin tocar cien pantallas.
- **Codemods**: scripts que transforman el código automáticamente (con jscodeshift, ts-morph o las herramientas de cada framework). Una migración de 2.000 usos se convierte en un PR revisable más los casos raros a mano.
- **Coexistencia**: React permite montar partes nuevas dentro de páginas viejas (y viceversa); de Pages Router a App Router de Next.js se puede ir ruta a ruta.
- **Paridad medible**: tests de e2e y regresión visual sobre ambas versiones, y comparar métricas (errores, Web Vitals, conversión) al desviar tráfico.

### Qué es deuda técnica (y qué no)
**Deuda técnica** es el coste futuro de una solución que facilita hoy pero frena mañana. No todo código feo es deuda que pagar:
- **Deliberada y prudente**: "lanzamos con esto y lo arreglamos tras validar el producto". Sana si se apunta.
- **Accidental**: aprendimos después que había una forma mejor.
- **Por entropía**: dependencias que envejecen, patrones que el equipo ya no usa.
Lo que importa es el **interés**: cuánto frena **hoy**. Código feo que nadie toca no cobra intereses; un módulo que se cambia cada semana y rompe en cada cambio, sí.

### Medir la deuda
- **Puntos calientes**: archivos que más cambian (`git log`) cruzados con complejidad y defectos. Ahí está el interés.
- Tiempo de ciclo de cambios en esa zona frente a otras.
- Bugs por módulo, incidentes, tiempo de CI y de build.
- Dependencias atrasadas o sin mantenimiento, avisos de seguridad.
- Encuestas al equipo: ¿qué te frena más?

### Negociar tiempo para pagarla
Traduce a lenguaje de negocio:
- ✗ "El código de pagos es un desastre."
- ✓ "El módulo de pagos causa el 40 % de los incidentes del trimestre y cada cambio tarda tres veces más. Con dos semanas reducimos ambos; el siguiente proyecto de pagos se entregaría antes."
Modelos que funcionan:
- Un **porcentaje fijo** de la capacidad (por ejemplo 15–20 %) para mejoras, decidido por el equipo.
- **Pagar al pasar**: mejorar la zona que tocas por una feature (regla del boy scout), con alcance acotado.
- Proyectos explícitos con objetivo medible para la deuda grande.
- Registro visible de deuda (con interés estimado) priorizado como el resto del backlog.

### Mantener la migración viva
- Un **responsable** y un panel de progreso (rutas migradas, archivos `.js` restantes).
- Guardas en CI para que **no crezca lo viejo** (prohibido importar la librería antigua en código nuevo).
- Fecha objetivo para retirar lo viejo y celebrar cuando ocurre.
- Documenta la decisión y el plan en un ADR.

### Errores comunes
- La gran reescritura que congela el producto.
- Migraciones que empiezan con entusiasmo y quedan al 60 % para siempre.
- Cambiar de framework para arreglar problemas que son de arquitectura o de proceso.
- Hablar de deuda en términos estéticos en vez de coste.
- Pagar deuda en código que nadie toca.

### En resumen
**Migra por partes con strangler fig, adaptadores y codemods, con guardas en CI para que lo viejo no crezca y métricas de avance.** Mide la deuda por su interés (cambios, defectos, tiempo) y negóciala en lenguaje de negocio con un porcentaje continuo de capacidad.
