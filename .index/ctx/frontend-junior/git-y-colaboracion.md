# Subtema: Git y colaboración [frontend-junior/git-y-colaboracion]
Commits pequeños con buenos mensajes, ramas, pull requests, rebase frente a merge, resolver conflictos y revisar código de otros.

## Git y colaboración

**Git** guarda la historia del proyecto como una serie de **commits**: fotos del código con autor, fecha y mensaje. Saber usarlo bien, y colaborar con pull requests, es de lo que más se nota de un junior en un equipo.

### Las tres zonas
- **Directorio de trabajo**: tus archivos tal como están.
- **Staging** (área de preparación): lo que entrará en el próximo commit (`git add`).
- **Repositorio**: la historia de commits.
```bash
git status                 # qué cambió y qué está preparado
git diff                   # cambios sin preparar
git add src/Carrito.jsx    # preparar un archivo (o git add -p para elegir trozos)
git diff --staged          # lo que vas a commitear
git commit -m "Evita el doble envío del pago al pulsar Enter"
```

### Buenos commits
- **Pequeños y con un solo propósito**: más fáciles de revisar, revertir y entender. "Renombrar variables" y "arreglar el bug" van en commits distintos.
- **Mensaje** con un título corto en imperativo y, si hace falta, un cuerpo con el **porqué**: "Corrige el doble envío del formulario de pago al pulsar Enter" mejor que "fix".
- Muchos equipos usan **Conventional Commits**: `feat: …`, `fix: …`, `docs: …`, `refactor: …`.
- Revisa con `git diff --staged` antes de cada commit: no subas archivos que no tocaste, `console.log`, secretos ni archivos generados. `.gitignore` excluye `node_modules`, `dist`, `.env`.

### Ramas
```bash
git switch main && git pull            # parte de la principal actualizada
git switch -c fix/doble-envio-pago     # una rama por tarea
git push -u origin fix/doble-envio-pago
```
Una **rama** es un puntero a un commit. Trabaja siempre en una rama por tarea, nunca directamente en `main`.

### Merge frente a rebase
Para traer los cambios de `main` a tu rama:
- **`git merge main`**: crea un commit de unión. Conserva la historia tal cual pasó.
- **`git rebase main`**: reaplica tus commits encima del `main` actual. Historia lineal y limpia.
Regla de oro: **no reescribas (rebase, `push --force`) la historia de ramas que otros usan**. En tu propia rama, antes de que alguien la use, el rebase está bien; si ya la compartiste, usa `--force-with-lease` y avisa. Sigue la convención de tu equipo.

### Pull requests
Un **pull request** (PR) propone integrar tu rama y es donde se revisa el código.
- Ábrelo **pronto** (como borrador si no está listo) para recibir feedback antes.
- **Descripción**: qué cambia, por qué (enlace a la tarea), cómo probarlo, capturas o vídeo si hay interfaz, y qué te gustaría que revisen.
- **Pequeño**: idealmente menos de unos cientos de líneas. Los PR enormes se revisan peor.
- Que pase la **CI** (tests, linter, build) antes de pedir revisión.
- Integra `main` a menudo para que los conflictos sean pequeños.

### Conflictos
Ocurren cuando dos ramas cambian **las mismas líneas**. Git marca ambas versiones:
```
<<<<<<< HEAD
const IVA = 0.21;
=======
const IVA = obtenerIva(pais);
>>>>>>> main
```
1. **Entiende los dos cambios** (mira el commit del otro lado o pregunta a su autor).
2. Escribe el resultado correcto, que puede combinar ambos.
3. Quita las marcas, compila, **ejecuta los tests** y prueba.
4. `git add` y continúa (`git commit` o `git rebase --continue`).
Nunca resuelvas quedándote con "lo mío" por defecto: puedes borrar el trabajo de otra persona.

### Deshacer sin miedo
| Situación | Comando |
|---|---|
| Descartar cambios locales de un archivo | `git restore archivo` |
| Sacar algo del staging | `git restore --staged archivo` |
| Guardar cambios a medias para cambiar de rama | `git stash` / `git stash pop` |
| Corregir el último commit (aún no subido) | `git commit --amend` |
| Deshacer un commit ya compartido | `git revert <hash>` (crea un commit inverso) |
| "Perdí" un commit | `git reflog` (Git casi nunca borra nada) |
| ¿Qué commit rompió esto? | `git bisect` |

### Revisar y ser revisado
- **Al pedir revisión**: PR pequeño, contexto claro, tests incluidos, sin cambios no relacionados. Revisa tú primero tu propio diff.
- **Al recibir comentarios**: no es personal, es sobre el código. Pregunta lo que no entiendas, responde a cada punto (aunque sea "hecho") y no resuelvas conversaciones que abrió otra persona sin que esté de acuerdo.
- **Al revisar**: busca errores de lógica, casos límite, nombres confusos, falta de tests y accesibilidad. Sé concreto y amable, y distingue lo **bloqueante** de lo opcional ("nit: …"). Pregunta en lugar de ordenar: "¿qué pasa si la lista está vacía?".

### Errores comunes
- Commits gigantes con mensaje "cambios".
- Trabajar en `main` o en una rama vieja sin actualizar.
- `git push --force` sobre una rama compartida.
- Subir `.env` con claves (si pasa, **rota la clave**: borrarla del repo no basta, sigue en la historia).
- Resolver conflictos sin probar.

### En resumen
**Rama por tarea, commits pequeños con buen mensaje, PR pronto y pequeño, integrar `main` a menudo y no reescribir historia compartida.** Con `git reflog` y `git revert` casi todo tiene arreglo.

## Glosario usado
- Repositorio: Carpeta de un proyecto bajo control de versiones (normalmente Git) con todo su historial de cambios.
- CI: Integración continua: cada cambio se construye y se prueba automáticamente en un servidor antes de integrarlo.
- PR: Pull request: propuesta de cambio de código que otros revisan y prueban antes de integrarla a la rama principal.
- Git: Sistema de control de versiones distribuido que guarda la historia de un proyecto como commits.
- Commit: Instantánea de cambios en Git con autor, fecha y mensaje.
- Rama: Línea de desarrollo independiente en Git que luego se integra en otra.
- Conflicto: Situación en la que dos ramas cambian las mismas líneas y Git necesita que una persona decida el resultado.
- ESLint: Herramienta que analiza el código y avisa de errores probables y malas prácticas según reglas configurables.
- Staging: Zona intermedia de Git donde se prepara lo que entrará en el siguiente commit.
- Rebase: Reaplicar los commits de una rama encima de otra para obtener una historia lineal; cambia los hashes de esos commits.
- Merge: Unir la historia de dos ramas, normalmente con un commit de unión que conserva lo ocurrido.
- Conventional Commits: Convención de mensajes de commit con prefijo de tipo: feat, fix, docs, refactor…

## Preguntas sugeridas al alumno
- (por-que) ¿Por qué el mensaje de commit debe explicar el porqué?
- (comparar) Compara git revert y git reset en una rama compartida.
- (aplicar) Te sale un conflicto en un archivo. ¿Cómo lo resuelves?
- (que-pasa-si) ¿Qué pasa si trabajas dos semanas en una rama sin integrar la principal?
- (aplicar) ¿Qué debe incluir la descripción de un pull request?
- (error-comun) Error común: hacer git add . sin revisar.
- (comparar) Compara git merge main y git rebase main en tu rama.
- (aplicar) Subiste por error un .env con una clave al repositorio. ¿Qué haces?

## Herramientas del curso en este subtema
- checklist: Checklist antes de pedir revisión de tu PR — Lo que un buen junior revisa en su propio cambio antes de pedir a otros que lo miren.
