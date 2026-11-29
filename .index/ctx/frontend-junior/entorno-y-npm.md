# Subtema: Entorno de trabajo: terminal, Node, npm y Vite [frontend-junior/entorno-y-npm]
La terminal mínima, Node y npm, package.json, dependencias y lockfile, versionado semántico, scripts y un proyecto con Vite.

## Entorno de trabajo: terminal, Node, npm y Vite

El primer día en un equipo casi siempre empieza igual: "clona el repo, instala y arranca". Este subtema es lo que hay detrás de esas tres palabras, para que no dependas de copiar comandos sin entenderlos.

### La terminal mínima
| Comando | Hace |
|---|---|
| `pwd` | dónde estoy |
| `ls` (o `dir` en Windows) | qué hay aquí |
| `cd carpeta` / `cd ..` | entrar / subir |
| `mkdir nombre` | crear carpeta |
| `cat archivo` | ver un archivo |
| `rm archivo` | borrar (**sin papelera**) |
| ↑ y Tab | repetir comandos y autocompletar rutas |
| `Ctrl+C` | parar el proceso en marcha |

Las **variables de entorno** (`PORT=3000 npm run dev`) configuran programas sin tocar el código. El archivo `.env` las guarda en local y **nunca se sube** al repositorio si contiene secretos.

### Node.js y npm
- **Node.js** ejecuta JavaScript fuera del navegador. En frontend lo usas para **herramientas**: servidor de desarrollo, bundler, tests, linters.
- **npm** es el gestor de paquetes que viene con Node. Alternativas habituales: **pnpm** (más rápido y ahorra disco) y **yarn**. Un proyecto usa **uno**: el que corresponda a su lockfile.
- Usa la versión de Node que pide el proyecto (archivo `.nvmrc` o campo `engines`). Un gestor de versiones como `nvm` o `fnm` te deja tener varias.

### package.json
```json
{
  "name": "mi-app",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "test": "vitest",
    "lint": "eslint ."
  },
  "dependencies": { "react": "^19.0.0" },
  "devDependencies": { "vite": "^7.0.0", "vitest": "^3.0.0" }
}
```
- **`scripts`**: comandos del proyecto. `npm run dev`, `npm run build`, `npm test`. Léelos al llegar a un proyecto: son su manual de uso.
- **`dependencies`**: lo que necesita la app para funcionar. **`devDependencies`**: herramientas de desarrollo (bundler, tests).
- `"type": "module"` hace que los `.js` sean módulos ES (`import`/`export`).

### Instalar dependencias
- `npm install` (o `npm ci` en CI): instala todo lo del `package.json` en **`node_modules`**. Esa carpeta **no se sube** al repo (está en `.gitignore`).
- `npm install paquete` añade una dependencia; `npm install -D paquete`, una de desarrollo.
- `npx herramienta` ejecuta un paquete sin instalarlo globalmente.

### Versionado semántico (semver)
Las versiones son `MAYOR.MENOR.PARCHE`:
- **PARCHE** (`1.4.2 → 1.4.3`): corrige errores, compatible.
- **MENOR** (`1.4.2 → 1.5.0`): añade cosas, compatible.
- **MAYOR** (`1.4.2 → 2.0.0`): **rompe** compatibilidad. Lee las notas de migración.
En `package.json`, `^1.4.2` acepta cualquier `1.x.x` ≥ 1.4.2; `~1.4.2`, solo parches; `1.4.2`, exactamente esa.

### El lockfile
`package-lock.json` (o `pnpm-lock.yaml`, `yarn.lock`) apunta la **versión exacta** de cada dependencia y sub-dependencia instalada. Garantiza que todo el equipo y la CI instalan **lo mismo**.
- **Súbelo siempre** al repositorio.
- No lo borres para "arreglar" un error: cambiarías cientos de versiones a la vez.
- Si dos ramas lo modifican y hay conflicto, regenera con el gestor (`npm install`) en lugar de editarlo a mano.

### Dependencias con criterio
Cada paquete es código de un tercero que corre en tu app (y a veces en tu máquina al instalarse). Antes de añadir uno:
- ¿Lo puedo hacer con la plataforma en pocas líneas? (formatear fechas → `Intl.DateTimeFormat`).
- ¿Está mantenido? ¿Cuánto pesa en el bundle?
- `npm audit` avisa de vulnerabilidades conocidas.
- Desconfía de nombres parecidos a paquetes populares (*typosquatting*).

### Vite: un proyecto en un minuto
```bash
npm create vite@latest mi-app -- --template react-ts
cd mi-app
npm install
npm run dev
```
**Vite** levanta un servidor de desarrollo que sirve tu código como **módulos ES** y recarga al instante lo que cambias (HMR: *hot module replacement*). `npm run build` genera la carpeta `dist/` con archivos optimizados (minificados, con hash en el nombre) listos para subir a un hosting estático. `npm run preview` sirve ese build en local para comprobarlo.

### Módulos ES: import y export
```js
// precio.js
export function formatearPrecio(c) { return (c / 100).toFixed(2) + ' €'; }
export default function Carrito() { /* … */ }

// app.js
import Carrito, { formatearPrecio } from './precio.js';
import { useState } from 'react';            // desde node_modules
const { grafico } = await import('./grafico.js'); // carga diferida
```
- Exportaciones **con nombre** (varias por archivo) y **por defecto** (una).
- Cada archivo tiene su propio ámbito: nada se filtra a global.
- `import()` dinámico carga un módulo **cuando hace falta**; el bundler lo separa en otro archivo.

### Herramientas que verás en cualquier proyecto
- **ESLint**: detecta errores y malas prácticas.
- **Prettier**: formatea el código igual para todos (no se discute el estilo en las revisiones).
- **TypeScript**: tipos (lo verás a fondo en semi senior).
- **Vitest/Jest**: tests.
Configura tu editor para formatear al guardar y mostrar los errores del linter.

### Errores comunes
- Subir `node_modules` o `.env` al repositorio.
- Mezclar `npm` y `pnpm` en el mismo proyecto (dos lockfiles).
- Instalar paquetes globales para lo que el proyecto ya tiene como script.
- Actualizar una versión mayor sin leer las notas.
- Borrar el lockfile ante cualquier error.

### En resumen
**`git clone` → `npm install` (según el lockfile) → `npm run dev`.** Lee los `scripts` del `package.json`, respeta el semver, sube siempre el lockfile y piensa dos veces antes de añadir una dependencia.

## Glosario usado
- Repositorio: Carpeta de un proyecto bajo control de versiones (normalmente Git) con todo su historial de cambios.
- CI: Integración continua: cada cambio se construye y se prueba automáticamente en un servidor antes de integrarlo.
- Ámbito: Zona del código donde una variable existe y es accesible.
- Rama: Línea de desarrollo independiente en Git que luego se integra en otra.
- Conflicto: Situación en la que dos ramas cambian las mismas líneas y Git necesita que una persona decida el resultado.
- Node.js: Entorno que ejecuta JavaScript fuera del navegador; en frontend se usa para herramientas (servidor de desarrollo, build, tests).
- npm: Gestor de paquetes de JavaScript; instala dependencias en node_modules y ejecuta los scripts del package.json.
- package.json: Archivo de un proyecto JavaScript con su nombre, scripts y dependencias con sus rangos de versión.
- Lockfile: Archivo que fija la versión exacta de cada dependencia instalada para que todos instalen lo mismo; se sube al repositorio.
- Vite: Herramienta de desarrollo y build que sirve módulos ES en desarrollo con recarga instantánea y genera un build optimizado.
- HMR: Reemplazo en caliente de módulos; actualiza en el navegador el código que cambias sin recargar la página entera.
- Variable de entorno: Valor de configuración que se pasa al programa desde fuera del código; los secretos nunca van en .env subido al repo.
- Typosquatting: Publicar paquetes con nombres casi iguales a los populares para que alguien los instale por error.
- ESLint: Herramienta que analiza el código y avisa de errores probables y malas prácticas según reglas configurables.
- Prettier: Formateador automático de código que deja el estilo igual para todo el equipo.
- DevTools: Herramientas del navegador (F12) para inspeccionar el DOM y el CSS, la consola, la red, depurar y medir rendimiento.
- Módulos ES: Sistema estándar de módulos de JavaScript con import/export estáticos.
- Versionado semántico: Esquema MAYOR.MENOR.PARCHE: cambios incompatibles suben MAYOR, nuevas funciones MENOR y correcciones PARCHE.

## Preguntas sugeridas al alumno
- (por-que) ¿Por qué se sube el lockfile al repositorio pero no node_modules?
- (comparar) Compara dependencies y devDependencies.
- (aplicar) Tu package.json dice react ^18.2.0. ¿Se instalará React 19 al hacer npm install?
- (que-pasa-si) ¿Qué pasa si borras el lockfile para arreglar un error de instalación?
- (aplicar) ¿Qué miras antes de añadir una dependencia nueva?
- (error-comun) Error común: mezclar npm install y pnpm install en el mismo proyecto.

## Simulaciones del subtema
- predecir-observar: ¿Acepta este rango la versión nueva?
