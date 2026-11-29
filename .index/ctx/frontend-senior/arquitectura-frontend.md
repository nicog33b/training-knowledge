# Subtema: Arquitectura frontend a escala [frontend-senior/arquitectura-frontend]
Organizar por dominio, límites entre módulos, monorepos, contratos y cuándo (casi nunca) compensan los microfrontends.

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

## Glosario usado
- API: Application Programming Interface. Contrato por el cual un programa expone funciones a otro.
- CI: Integración continua: cada cambio se construye y se prueba automáticamente en un servidor antes de integrarlo.
- PR: Pull request: propuesta de cambio de código que otros revisan y prueban antes de integrarla a la rama principal.
- Conflicto: Situación en la que dos ramas cambian las mismas líneas y Git necesita que una persona decida el resultado.
- npm: Gestor de paquetes de JavaScript; instala dependencias en node_modules y ejecuta los scripts del package.json.
- ESLint: Herramienta que analiza el código y avisa de errores probables y malas prácticas según reglas configurables.
- Merge: Unir la historia de dos ramas, normalmente con un commit de unión que conserva lo ocurrido.
- Componente: Pieza reutilizable de interfaz; en React, una función que recibe props y devuelve lo que se pinta.
- TypeScript: Superconjunto de JavaScript con tipos estáticos que se comprueban al compilar y desaparecen en ejecución.
- Genérico: Tipo o función con parámetros de tipo (T) que permite reutilizarla sin perder información de tipos.
- zod: Librería para declarar esquemas que validan datos en ejecución y de los que se deriva el tipo de TypeScript.
- Datos del servidor: Copia en caché de datos que viven en el servidor: necesita revalidación, invalidación y deduplicación.
- Design system: Conjunto de tokens, componentes, patrones y documentación que hace consistente la interfaz de un producto.
- Invalidación: Marcar datos cacheados como obsoletos para que se vuelvan a pedir, por ejemplo tras una mutación.
- Mutación: Operación que cambia datos en el servidor (crear, editar, borrar), seguida de invalidar o actualizar la caché.
- GraphQL: Lenguaje de consultas en el que el cliente pide exactamente los campos que necesita a un endpoint con esquema tipado.
- OpenAPI: Especificación que describe una API REST; de ella se generan tipos y clientes para el frontend.
- BFF: Backend propio del frontend que agrega APIs, gestiona la sesión y entrega datos con la forma que necesitan las pantallas.
- Monolito modular: Una sola aplicación desplegable organizada en módulos con límites y APIs internas claras.
- Microfrontends: Dividir una aplicación frontend en partes desplegables por separado por equipos distintos.
- ADR: Documento corto que registra una decisión de arquitectura: contexto, opciones, decisión y consecuencias.
- Monorepo: Un repositorio con varios paquetes o apps que comparten herramientas y permiten cambios atómicos entre ellos.
- Polyrepo: Un repositorio por paquete o app, con dependencias versionadas entre ellos.
- Turborepo: Orquestadores de monorepo que ejecutan solo las tareas afectadas y cachean sus resultados local y remotamente.
- Module Federation: Técnica para cargar en tiempo de ejecución módulos de aplicaciones desplegadas por separado (microfrontends).

## Preguntas sugeridas al alumno
- (por-que) ¿Por qué organizar por dominio y no por tipo técnico?
- (que-pasa-si) ¿Qué pasa si cualquier módulo puede importar los internos de otro?
- (comparar) Compara un monolito modular con microfrontends.
- (aplicar) ¿Cómo detectas antes del despliegue que la API cambió un campo?
- (por-que) ¿Por qué un monorepo necesita CI que construya «solo lo afectado»?
- (error-comun) Error común: adoptar microfrontends con un solo equipo para «estar preparados».
- (por-que) ¿Por qué las reglas de dependencia deben comprobarlas herramientas y no un documento?
- (aplicar) Tres equipos trabajan en una app y proponen microfrontends. ¿Qué preguntas harías antes?
