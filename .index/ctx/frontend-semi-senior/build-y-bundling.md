# Subtema: Build, bundling y módulos [frontend-semi-senior/build-y-bundling]
Qué hace el bundler (Vite, esbuild, Rollup): módulos ES, tree shaking, code splitting, carga diferida, variables de entorno y medir el peso del bundle.

## Build, bundling y módulos

El navegador entiende HTML, CSS y JavaScript. Todo lo demás (TypeScript, JSX, imports de paquetes, CSS Modules, imágenes importadas desde JS) pasa por una **herramienta de build** antes de llegar al usuario. Entender qué hace te permite diagnosticar por qué la app pesa 2 MB o por qué en producción falla lo que en desarrollo iba bien.

### Qué hace un bundler
1. **Resuelve módulos**: sigue los `import` desde el punto de entrada y construye el **grafo de dependencias**.
2. **Transforma**: TypeScript y JSX a JavaScript; sintaxis moderna a la que soportan tus navegadores objetivo (definidos con *browserslist* o `build.target`).
3. **Empaqueta** en archivos (*bundles* o *chunks*) y los **minifica**.
4. Pone **hash en los nombres** (`index-3f9a1c.js`) para cachearlos para siempre: si cambia el contenido, cambia el nombre.
5. Procesa CSS, imágenes y fuentes (optimiza, copia, genera URLs).
En desarrollo, **Vite** sirve los módulos casi sin transformar (módulos ES nativos) con recarga en caliente; para producción genera un build optimizado. Herramientas como **esbuild** y **SWC** (escritas en Go y Rust) hacen la transformación decenas de veces más rápido que las de JavaScript, y Vite está migrando su empaquetado a **Rolldown** (Rust).

### Módulos ES y tree shaking
Con `import`/`export` **estáticos**, el bundler sabe qué se usa sin ejecutar el código. El **tree shaking** elimina los exports que nadie importa.
Para que funcione:
- Paquetes publicados como **módulos ES** (no CommonJS con `require`).
- Sin **efectos secundarios** al importar (el paquete lo declara con `"sideEffects": false`).
- Imports concretos: `import { debounce } from 'lodash-es'` en lugar de `import _ from 'lodash'`.
- Cuidado con los archivos *barrel* (`index.ts` que reexporta todo): pueden arrastrar módulos enteros y ralentizar el desarrollo.

### Code splitting
No mandes toda la app en el primer archivo:
```tsx
const Editor = lazy(() => import('./Editor'));          // chunk aparte
<Suspense fallback={<EsqueletoEditor />}><Editor /></Suspense>

boton.onclick = async () => {
  const { exportarPdf } = await import('./exportar-pdf'); // se descarga al usarlo
  exportarPdf(datos);
};
```
- El bundler crea un **chunk** por cada `import()` dinámico y uno por ruta si el router lo soporta.
- Divide por **rutas** primero (lo más rentable), luego por **funciones pesadas poco usadas** (editores, gráficos, exportar).
- Las dependencias comunes a varios chunks se extraen a un chunk compartido (*vendor*).
- No partas en mil trozos diminutos: cada uno es una petición y un nivel más de espera.
- Precarga lo que es probable (`<link rel="modulepreload">`, prefetch al pasar el ratón).

### Variables de entorno
```ts
const api = import.meta.env.VITE_API_URL;   // Vite: solo las que empiezan por VITE_
```
Las variables se **incrustan en el bundle** al compilar: **todo lo que llega al cliente es público**. Nunca pongas secretos en variables expuestas (`VITE_`, `NEXT_PUBLIC_`). Si cambian por entorno sin recompilar, sirve un `config.json` en ejecución.

### Medir el peso
- **Analizador de bundle** (`rollup-plugin-visualizer`, `vite-bundle-visualizer`): un *treemap* muestra qué ocupa más. Casi siempre aparece una dependencia enorme (fechas con todos los idiomas, iconos completos, gráficos, polyfills innecesarios).
- Mira el tamaño **comprimido** (gzip o brotli), que es lo que viaja, pero recuerda que el navegador **parsea y ejecuta** el tamaño descomprimido.
- **Presupuestos** en CI que fallen si un chunk crece más de lo acordado (la herramienta "Presupuesto de JavaScript para INP y LCP" del curso ayuda a fijarlos).
- El coste no es solo descargar: en un móvil de gama media, ejecutar 1 MB de JavaScript puede bloquear el hilo principal durante segundos, lo que empeora **INP** y **LCP**.

### Reducir peso: lista de comprobación
1. ¿Hay una alternativa nativa? (`Intl` en lugar de librerías de fechas o números para formatear, `structuredClone`, `fetch`).
2. ¿Importo solo lo que uso? (iconos uno a uno).
3. ¿Esta dependencia debería cargarse solo en la ruta que la usa?
4. ¿Estoy enviando polyfills para navegadores que ya no soporto?
5. ¿Hay dos versiones de la misma librería en el bundle (por dependencias)?

### Source maps
Relacionan el código minificado con el original, para depurar y para que las herramientas de errores muestren tu línea real. Genéralos en producción y **súbelos a tu herramienta de errores**; decide si los publicas (exponen tu código fuente, aunque el JS ya es público).

### Desarrollo y producción no son lo mismo
En desarrollo no hay minificación, el código se sirve por módulos y React incluye avisos extra. Por eso **prueba el build de producción** (`vite build && vite preview`) antes de dar algo por bueno: errores de rutas, variables de entorno o código que solo falla minificado aparecen ahí.

### Errores comunes
- Importar librerías enteras por una función.
- Secretos en variables de entorno del cliente.
- Un solo bundle de 2 MB para toda la app.
- No mirar nunca el analizador de bundle.
- Medir solo el tamaño comprimido y olvidar el coste de ejecución.

### En resumen
**El bundler resuelve, transforma, empaqueta y pone hash. Módulos ES + imports concretos = tree shaking; `import()` dinámico = code splitting por rutas y funciones pesadas; mide con el analizador y protege el peso con presupuestos en CI.**

## Glosario usado
- CI: Integración continua: cada cambio se construye y se prueba automáticamente en un servidor antes de integrarlo.
- Hilo principal: Hilo del navegador donde corre el JavaScript de la página y que además pinta y responde a la interacción.
- Vite: Herramienta de desarrollo y build que sirve módulos ES en desarrollo con recarga instantánea y genera un build optimizado.
- Variable de entorno: Valor de configuración que se pasa al programa desde fuera del código; los secretos nunca van en .env subido al repo.
- JSX: Sintaxis parecida a HTML dentro de JavaScript que React convierte en llamadas que describen la interfaz.
- INP: Latencia de las interacciones hasta el siguiente pintado durante toda la visita; bueno ≤ 200 ms. Sustituyó a FID en 2024.
- LCP: Tiempo hasta que se pinta el elemento más grande visible; bueno ≤ 2,5 s.
- Módulos ES: Sistema estándar de módulos de JavaScript con import/export estáticos.
- Source map: Archivo que relaciona el código generado con el original para depurar y leer errores.
- React: Librería para construir interfaces como funciones del estado, con componentes y reconciliación del DOM.
- useEffect: Hook de React para sincronizar un componente con un sistema externo, con dependencias y función de limpieza.
- TypeScript: Superconjunto de JavaScript con tipos estáticos que se comprueban al compilar y desaparecen en ejecución.
- Bundler: Herramienta que transforma, resuelve y empaqueta módulos para el navegador (Vite, Rollup, esbuild, webpack).
- Tree shaking: Eliminar del bundle los exports que nadie importa, posible gracias a los módulos ES estáticos.
- Code splitting: Dividir el JavaScript en partes que se cargan cuando se necesitan (por ruta o con import dinámico).
- CSS Modules: Archivos CSS cuyas clases el build convierte en nombres únicos por componente para aislar estilos.
- Chunk: Archivo JavaScript separado que genera el bundler, por ejemplo uno por ruta o por cada import() dinámico.
- Barrel: Archivo index que reexporta todo un directorio; puede arrastrar módulos de más al bundle y ralentizar el desarrollo.
- Minificación: Reducir el tamaño del código quitando espacios, acortando nombres y eliminando lo innecesario.
- Analizador de bundle: Herramienta que muestra qué módulos y dependencias ocupan cada parte del bundle.

## Preguntas sugeridas al alumno
- (por-que) ¿Por qué el tree shaking necesita módulos ES?
- (comparar) Compara importar todo lodash y `import { debounce } from 'lodash-es'`.
- (aplicar) Tu editor de texto enriquecido pesa 300 KB y solo se usa en una página. ¿Qué haces?
- (que-pasa-si) ¿Qué pasa con INP si mandas 1 MB de JavaScript a un móvil de gama baja?
- (por-que) ¿Para qué sirven los nombres de archivo con hash?
- (error-comun) Error común: añadir una dependencia enorme para una función pequeña sin mirar el peso.
- (por-que) ¿Por qué no debes poner una clave secreta en una variable VITE_ o NEXT_PUBLIC_?
- (aplicar) El analizador de bundle muestra que una librería de fechas ocupa el 30 %. ¿Qué opciones tienes?

## Herramientas del curso en este subtema
- calculadora: Presupuesto de JavaScript para INP y LCP — Estima cuánto tarda un móvil en descargar, parsear y ejecutar tu JavaScript inicial, y si cabe en un presupuesto razonable.
