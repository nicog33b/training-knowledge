---
title: "Entorno de trabajo: terminal, Node, npm y Vite"
summary: La terminal mínima, Node y npm, package.json, dependencias y lockfile,
  versionado semántico, scripts y un proyecto con Vite.
order: 15
section: oficio
status: done
requires: []
---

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
