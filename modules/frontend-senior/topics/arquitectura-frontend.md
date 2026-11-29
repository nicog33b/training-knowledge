---
title: Arquitectura frontend a escala
summary: Organizar por dominio, límites entre módulos, monorepos, contratos y
  cuándo (casi nunca) compensan los microfrontends.
order: 3
section: arquitectura
status: done
requires: []
---

## Arquitectura frontend a escala

Con cinco personas cualquier estructura funciona. Con cincuenta y tres años de historia, la arquitectura decide si los equipos avanzan en paralelo o se pisan en cada PR. La arquitectura frontend trata de **límites**: qué puede depender de qué, quién es dueño de cada parte y cómo se cambia sin miedo.

### Organizar por dominio
Agrupa por **funcionalidad de negocio** más que por tipo técnico:
```
src/
  features/
    checkout/      components/ hooks/ api.ts estado.ts index.ts  checkout.test.tsx
    catalogo/
    cuenta/
  shared/
    ui/            (o el paquete del design system)
    lib/           cliente HTTP, fechas, analítica
  app/             rutas, layouts, providers
```
- Cada dominio contiene sus componentes, estado, llamadas a API y tests: un cambio de checkout toca **una carpeta**.
- `components/`, `hooks/`, `utils/` globales con 300 archivos cada uno obligan a saltar por todo el árbol para cualquier cambio.
- Lo verdaderamente compartido vive en **shared** o en paquetes comunes, y debe ser **genérico** (sin conocimiento de checkout).

### Límites explícitos y comprobados
- Cada módulo expone una **API pública** (`index.ts`) y oculta su interior. Importar `features/cuenta/components/AvatarInterno` desde checkout está prohibido.
- **Dependencias en una sola dirección**: `app → features → shared`. `shared` nunca importa de `features`; una feature no importa de otra salvo por su API pública (o se comunican a través de la app, eventos o la URL).
- Que lo comprueben **herramientas**, no la buena voluntad: reglas de ESLint (`no-restricted-imports`, `eslint-plugin-boundaries`), dependency-cruiser, o los límites de Nx. Una regla en un documento se incumple en un mes.
- **Propiedad**: un archivo `CODEOWNERS` asigna cada carpeta a un equipo que revisa sus cambios.

### Monorepos
Un **monorepo** con workspaces (pnpm, npm, yarn) y un orquestador (Turborepo, Nx) permite:
- **Cambios atómicos** entre paquetes (cambias el design system y sus usos en el mismo PR).
- Compartir configuración (TypeScript, ESLint) y herramientas.
- CI que construye y prueba **solo lo afectado** por el cambio, con caché local y remota de resultados.
Costes: herramientas, tiempos de CI si no se cachea, y disciplina de límites (sin ella, un monorepo es un monolito enredado con más pasos). Alternativa: **polyrepo** con paquetes versionados; más independencia, más fricción para cambios transversales.

### Contratos entre equipos y con el backend
- Tipos generados desde el esquema de la API (OpenAPI, GraphQL) o esquemas compartidos (zod): el frontend se entera **al compilar** de que la API cambió.
- Entre features: la API pública es un contrato; cambiarla se trata como un cambio de librería (avisar, deprecar, migrar).
- **BFF** (*backend for frontend*): un servicio propio del frontend que agrega APIs y da a las pantallas los datos con la forma que necesitan.

### Monolito modular frente a microfrontends
Los **microfrontends** dividen la app en partes **desplegables por separado** por equipos distintos (por ruta, o componiendo en la misma página con Module Federation, iframes o web components).
- Resuelven un problema **organizativo**: muchos equipos autónomos que no pueden coordinar despliegues ni compartir un ciclo de release.
- Costes: dependencias duplicadas (dos Reacts), consistencia visual, rendimiento, enrutado, estado y autenticación compartidos, y depuración entre partes.
- Con pocos equipos, un **monolito modular** (una app, un despliegue, límites internos estrictos) da casi toda la autonomía con una fracción del coste.
- Si los adoptas, empieza por la división más barata: **por ruta** (cada equipo es dueño de rutas completas), con el design system y la autenticación como piezas comunes.

### Estado y datos en una app grande
- Datos del servidor en una caché con **claves por dominio** (cada feature define sus consultas).
- Estado global mínimo y con dueño (sesión, preferencias).
- Comunicación entre features mediante la **URL**, la caché de datos (invalidar la clave de otro dominio tras una mutación) o eventos tipados, no importando sus stores internos.

### Evolucionar la arquitectura
- Documenta las reglas y su porqué en **ADRs**.
- Mide señales: tamaño de PRs, archivos tocados por cambio, tiempo de CI, conflictos de merge, ciclos de dependencias.
- Cambia por pasos (mover una feature a la vez) y con la comprobación automática activada desde el primer módulo migrado.

### Señales de que la arquitectura falla
- Cambios pequeños que tocan muchos módulos.
- Miedo a borrar código porque no se sabe quién lo usa.
- Builds y tests lentos para todos por cualquier cambio.
- Conflictos constantes entre equipos en los mismos archivos.
- Una carpeta `utils` que todos importan y nadie posee.

### En resumen
**Organiza por dominio, expón APIs públicas, haz que las dependencias vayan en una dirección y que una herramienta lo compruebe, asigna dueños, y prefiere un monolito modular a microfrontends salvo que el problema sea de coordinación entre muchos equipos.**
