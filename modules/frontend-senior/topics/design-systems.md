---
title: Design systems
summary: "Tokens, componentes accesibles, documentación, versionado y gobierno:
  el producto interno que hace consistente y rápido a todo el equipo."
order: 4
section: arquitectura
status: done
requires: []
---

## Design systems

Un **design system** es un **producto interno**: tokens, componentes, patrones y documentación que hacen que toda la interfaz sea consistente, accesible y rápida de construir. Como cualquier producto, tiene usuarios (los equipos), versiones, roadmap y métricas de adopción. Y como cualquier producto, fracasa si nadie lo usa.

### Capas
1. **Tokens de diseño**: decisiones con nombre (color, espaciado, tipografía, radios, sombras, movimiento, puntos de quiebre).
2. **Componentes**: botón, campo, diálogo, tabla, menú… **accesibles por defecto** y con una API pequeña y coherente.
3. **Patrones**: cómo se combinan (formularios, estados vacíos, errores, navegación, tablas con filtros).
4. **Documentación**: cuándo usar cada cosa y cuándo **no**, ejemplos vivos, guías de accesibilidad y de contenido (tono, mensajes de error).

### Tokens en tres niveles
```json
{
  "color": {
    "azul": { "600": { "$value": "#2952cc" } },
    "accion": { "fondo": { "$value": "{color.azul.600}" } }
  },
  "boton": { "primario": { "fondo": { "$value": "{color.accion.fondo}" } } }
}
```
- **Primitivos**: la paleta y la escala (`azul-600`, `espacio-4`). No se usan directamente en componentes.
- **Semánticos**: la intención (`color-accion-fondo`, `color-texto-error`, `espacio-seccion`). Es lo que usan los componentes.
- **De componente** (opcional): `boton-primario-fondo`, para ajustar uno sin tocar el resto.
Cambiar de tema (oscuro, alto contraste) o de marca = cambiar el mapa de semánticos. Los tokens se guardan en un formato neutro (JSON, siguiendo el formato del grupo W3C de tokens de diseño) y una herramienta (Style Dictionary o similar) genera CSS custom properties, constantes para TypeScript, iOS y Android. **Diseño y código comparten la misma fuente.**

### Componentes que escalan
- **Accesibles por defecto**: teclado, foco, ARIA y contraste correctos sin que el equipo de producto tenga que acordarse. Es la mayor palanca de accesibilidad de toda la empresa: arreglas el combobox una vez y queda bien en 40 pantallas.
- Construir sobre primitivas **headless** probadas (React Aria, Radix, Ariakit) para el comportamiento difícil, con tu estilo encima.
- **API pequeña y coherente**: los mismos nombres en todos (`variante`, `tamano`, `disabled`), props nativas heredadas (`ComponentProps<'button'>`), `ref` reenviado, y **composición** (componentes compuestos, slots) en lugar de una prop booleana por caso.
- **Controlado y no controlado** en los componentes con estado.
- Sin márgenes externos propios: el espaciado lo decide el layout que lo usa.

### Ingeniería del sistema
- **Storybook** (o similar) como catálogo vivo y entorno de desarrollo aislado, con los estados de cada componente.
- **Tests** de interacción y de accesibilidad automáticos (axe) y **regresión visual** en cada componente y tema.
- **Versionado semántico** y changelog: un cambio que rompe la API es una versión mayor.
- **Deprecaciones** con tiempo: aviso en consola y en la documentación, alternativa clara, fecha de eliminación y un **codemod** que migra automáticamente la mayoría de usos.
- Distribución como paquete (o en el monorepo) con tree shaking: importar un botón no debe traer la tabla.

### Medir la adopción
- Qué equipos usan qué versión (y cuántos van muy atrasados).
- Cuántos componentes **duplicados** hay fuera del sistema (escanear el código buscando `<button` con estilos propios, colores sueltos).
- Tiempo para construir una pantalla nueva, defectos de accesibilidad por equipo.
- Encuestas a los equipos: ¿qué les falta?, ¿qué les frena?
La adopción no se impone: se gana con componentes mejores, documentación útil y soporte rápido.

### Gobierno
Sin un modelo de contribución, el sistema se vuelve **cuello de botella** (todo pasa por un equipo saturado) o se **fragmenta** (cada equipo hace su versión). Lo que suele funcionar:
- Un **equipo núcleo** pequeño, dueño de la calidad, la arquitectura y la hoja de ruta.
- **Contribuciones** de los equipos de producto con revisión del núcleo y guías claras.
- Un proceso para **proponer** componentes basado en **necesidades repetidas** (tres equipos lo necesitan), no en un caso único.
- Componentes "de producto" que viven en la feature hasta que demuestran ser genéricos.

### Errores típicos
- "Prop soup": componentes con decenas de props para cubrir cada caso.
- Copiar el sistema de otra empresa sin las necesidades propias.
- Diseño y código desincronizados (el Figma dice una cosa, el código otra): los tokens deben ser la **fuente común**.
- Romper la API sin versión mayor ni guía de migración.
- Medir el éxito por número de componentes en lugar de por adopción y calidad.

### En resumen
**Tokens en niveles (primitivos → semánticos) compartidos con diseño, componentes accesibles por defecto sobre primitivas probadas y con API componible, catálogo vivo con tests visuales y de accesibilidad, versionado con codemods, y un gobierno que mide adopción y acepta contribuciones.**
