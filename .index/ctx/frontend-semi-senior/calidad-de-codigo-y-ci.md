# Subtema: Calidad de código y CI [frontend-semi-senior/calidad-de-codigo-y-ci]
ESLint, Prettier, TypeScript estricto, hooks de pre-commit, pipeline de CI, entornos de preview y revisiones de código como semi senior.

## Calidad de código y CI

Un semi senior no solo escribe código correcto: deja el **sistema** del equipo preparado para que el código incorrecto no llegue a `main`. Eso se consigue automatizando todo lo que se pueda comprobar y reservando la revisión humana para lo que una máquina no ve.

### Capas de defensa, de la más barata a la más cara
1. **Editor**: TypeScript y ESLint marcan errores mientras escribes; Prettier formatea al guardar.
2. **Pre-commit**: comprobaciones rápidas solo sobre los archivos cambiados.
3. **CI** en cada PR: tipos, lint, tests, build, presupuestos.
4. **Revisión de código**: diseño, legibilidad, casos límite, producto.
5. **Preview** desplegada del PR: probar de verdad antes de integrar.
6. **Producción**: monitorización y despliegues graduales (curso senior).
Cuanto antes se detecta un error, más barato es arreglarlo.

### ESLint con criterio
```js
// eslint.config.js (formato "flat config")
import js from '@eslint/js';
import tseslint from 'typescript-eslint';
import reactHooks from 'eslint-plugin-react-hooks';
import jsxA11y from 'eslint-plugin-jsx-a11y';

export default tseslint.config(
  js.configs.recommended,
  tseslint.configs.recommendedTypeChecked,
  reactHooks.configs['recommended-latest'],
  jsxA11y.flatConfigs.recommended,
  { rules: { '@typescript-eslint/no-floating-promises': 'error' } },
);
```
- Reglas que **encuentran bugs**: dependencias de hooks, promesas sin manejar (`no-floating-promises`), variables sin usar, comparaciones peligrosas.
- `jsx-a11y` detecta errores de accesibilidad evidentes (imágenes sin alt, `onClick` en un `div` sin rol).
- Lo que es **estilo** no va en ESLint: eso es de Prettier.
- Pocas reglas, todas en modo **error**. Los avisos que nadie arregla se ignoran.
- Desactivar una regla en una línea exige un comentario con el porqué.

### Prettier: no discutir el formato
Formato automático e idéntico para todos. Se acabaron los comentarios de revisión sobre comillas, comas o saltos de línea. Configúralo una vez, aplícalo a todo el repo en un commit aparte, y que la CI falle si algo no está formateado (`prettier --check`). También existen alternativas más rápidas como Biome, que hace lint y formato en una sola herramienta.

### TypeScript en la CI
`tsc --noEmit` comprueba tipos de todo el proyecto (el bundler normalmente **no** comprueba tipos, solo los quita). Sin este paso, un error de tipos puede llegar a producción con la build en verde.

### Hooks de pre-commit
Con **husky** + **lint-staged** (o lefthook), al hacer commit se ejecutan lint y formato **solo sobre los archivos preparados**. Deben tardar segundos: si tardan un minuto, la gente los salta con `--no-verify`. Lo lento (tests completos, build) va a la CI.

### Un pipeline de CI para frontend
```yaml
# .github/workflows/ci.yml (esquema)
on: pull_request
jobs:
  calidad:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version-file: .nvmrc, cache: npm }
      - run: npm ci
      - run: npm run typecheck
      - run: npm run lint
      - run: npm test -- --coverage
      - run: npm run build
      - run: npm run size        # presupuesto de bundle
  e2e:
    needs: calidad
    steps: [ … playwright contra la preview … ]
```
- `npm ci` instala **exactamente** el lockfile.
- **Caché** de dependencias para que tarde minutos, no diez.
- Pasos en **paralelo** cuando no dependen entre sí.
- Comprobaciones **obligatorias** para poder hacer merge (protección de rama).
- Resultado en menos de ~10 minutos: si tarda más, la gente deja de esperar y amontona cambios.

### Entornos de preview
Cada PR despliega su propia versión (Vercel, Netlify, Cloudflare Pages o tu infraestructura) con una URL. Diseño, producto y QA prueban **antes** de integrar; los e2e pueden correr contra ella; y la revisión incluye "lo he probado en la preview".

### Revisar código como semi senior
Lo que la máquina no ve:
- ¿Resuelve **el problema correcto**? ¿Coincide con la tarea?
- ¿Es **simple**? ¿Hay una forma más corta o una pieza existente que ya lo hace?
- **Casos límite**: vacío, error, lento, sin permisos, textos largos, otro idioma.
- **Accesibilidad**: teclado, nombres, foco.
- **Rendimiento**: dependencias nuevas pesadas, renders en bucle, peticiones en cascada.
- **Seguridad**: `dangerouslySetInnerHTML`, datos del usuario en URLs, secretos.
- **Tests** que prueban comportamiento.
Distingue **bloqueante** de sugerencia ("nit:"), explica el porqué, ofrece alternativas y reconoce lo bueno. Revisa **pronto**: un PR esperando dos días bloquea a una persona.

### Mantener las dependencias al día
Renovate o Dependabot abren PRs de actualización automáticamente. Agrupa los parches, revisa las versiones mayores con calma y deja que la CI decida. Actualizar poco a poco es mucho más barato que una migración enorme cada dos años.

### Errores comunes
- Reglas de ESLint de estilo que pelean con Prettier.
- CI que tarda 40 minutos.
- Hooks de pre-commit lentos que todos saltan.
- No comprobar tipos en la CI porque "el build pasa".
- Revisiones que solo comentan nombres de variables y nunca el comportamiento.

### En resumen
**Automatiza lo comprobable (tipos, lint, formato, tests, build, peso), rápido y obligatorio; despliega una preview por PR; y dedica la revisión humana a diseño, casos límite, accesibilidad, rendimiento y seguridad.**

## Glosario usado
- Repositorio: Carpeta de un proyecto bajo control de versiones (normalmente Git) con todo su historial de cambios.
- CI: Integración continua: cada cambio se construye y se prueba automáticamente en un servidor antes de integrarlo.
- PR: Pull request: propuesta de cambio de código que otros revisan y prueban antes de integrarla a la rama principal.
- Cascada: Algoritmo de CSS que decide qué declaración gana cuando varias aplican: origen e importancia, capas, especificidad y orden.
- Promesa: Objeto que representa un valor futuro: pendiente, cumplida con un valor o rechazada con un error.
- Commit: Instantánea de cambios en Git con autor, fecha y mensaje.
- Foco: Indicador del elemento que recibe la entrada del teclado; debe verse siempre.
- Lockfile: Archivo que fija la versión exacta de cada dependencia instalada para que todos instalen lo mismo; se sube al repositorio.
- ESLint: Herramienta que analiza el código y avisa de errores probables y malas prácticas según reglas configurables.
- Prettier: Formateador automático de código que deja el estilo igual para todo el equipo.
- Merge: Unir la historia de dos ramas, normalmente con un commit de unión que conserva lo ocurrido.
- Hook: Función de React que empieza por use (useState, useEffect…) y solo se llama en el nivel superior del componente.
- TypeScript: Superconjunto de JavaScript con tipos estáticos que se comprueban al compilar y desaparecen en ejecución.
- Test de extremo a extremo: Prueba que recorre un flujo completo en un navegador real (Playwright, Cypress).
- Bundler: Herramienta que transforma, resuelve y empaqueta módulos para el navegador (Vite, Rollup, esbuild, webpack).
- Hook de pre-commit: Script que se ejecuta al hacer commit para formatear y revisar solo los archivos preparados; debe tardar segundos.
- Entorno de preview: Despliegue automático de cada PR con su propia URL para probarlo antes de integrarlo.
- Protección de rama: Regla del repositorio que exige comprobaciones de CI y revisiones aprobadas para poder hacer merge.
- Dependabot: Bots que abren PRs para actualizar dependencias y avisar de vulnerabilidades.

## Preguntas sugeridas al alumno
- (por-que) ¿Por qué la CI debe ejecutar tsc --noEmit si el build ya pasa?
- (comparar) Compara lo que debe hacer ESLint y lo que debe hacer Prettier.
- (que-pasa-si) ¿Qué pasa si los hooks de pre-commit tardan un minuto?
- (por-que) ¿Qué aporta un entorno de preview por PR?
- (aplicar) En una revisión, ¿qué deberías mirar que una herramienta automática no ve?
- (error-comun) Error común: una CI que tarda 40 minutos.

## Herramientas del curso en este subtema
- checklist: Revisión de PR de semi senior — Lo que una revisión humana debe mirar que la CI no ve.
