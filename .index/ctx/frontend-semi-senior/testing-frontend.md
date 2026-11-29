# Subtema: Testing en frontend [frontend-semi-senior/testing-frontend]
Probar comportamiento como lo usa una persona (Testing Library), qué cubrir con unitarios, integración y extremo a extremo, mocks de red y tests que no se rompen al refactorizar.

## Testing en frontend

El objetivo de los tests es poder **cambiar el código con confianza**. Un test que se rompe cada vez que refactorizas sin cambiar el comportamiento es un **costo**, no una red de seguridad. La pregunta que guía todo: **¿este test falla cuando el usuario notaría un fallo, y solo entonces?**

### Probar como una persona
**Testing Library** propone buscar elementos como lo haría quien usa la app:
| Prioridad | Consulta | Ejemplo |
|---|---|---|
| 1 | Por **rol y nombre accesible** | `getByRole('button', { name: 'Comprar' })` |
| 2 | Por label | `getByLabelText('Correo')` |
| 3 | Por texto visible | `getByText('Tu carrito está vacío')` |
| último | Por `data-testid` | cuando no hay otra forma |

Nunca por clases CSS ni por estructura interna. Así los tests **sobreviven a refactorizaciones** y, de paso, comprueban la **accesibilidad**: si no encuentras el botón por su rol y nombre, un lector de pantalla tampoco.

### Un test de componente completo
```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { http, HttpResponse } from 'msw';
import { server } from '../test/server';

test('muestra el error del servidor si el correo ya existe', async () => {
  server.use(http.post('/api/registro', () =>
    HttpResponse.json({ errors: { email: 'Ya existe una cuenta con ese correo' } }, { status: 422 })));
  const user = userEvent.setup();
  render(<Registro />);

  await user.type(screen.getByLabelText('Correo'), 'ana@ejemplo.com');
  await user.type(screen.getByLabelText('Contraseña'), 'una-clave-larga-123');
  await user.click(screen.getByRole('button', { name: 'Crear cuenta' }));

  expect(await screen.findByText('Ya existe una cuenta con ese correo')).toBeInTheDocument();
  expect(screen.getByLabelText('Correo')).toHaveAttribute('aria-invalid', 'true');
});
```
Estructura **Preparar → Actuar → Comprobar**. `userEvent` simula interacciones reales (foco, teclas, clic) mejor que `fireEvent`. `findBy…` **espera** a que aparezca algo asíncrono; nunca uses esperas fijas (`setTimeout`).

### Simular la red, no tus módulos
**MSW** (*Mock Service Worker*) intercepta las peticiones a nivel de red: el componente, su hook de datos y su capa de API se ejecutan **de verdad**, solo la respuesta es falsa. Si mockeas tu propio `usePedidos` o `api.ts`, el test pasa aunque la integración esté rota. Los mismos handlers de MSW sirven para desarrollo, Storybook y tests.

### Qué tipo de test para qué
- **Análisis estático** (TypeScript, ESLint): la base; atrapa erratas y tipos sin ejecutar nada.
- **Unitarios**: lógica pura (formatear, calcular impuestos, reducers, validaciones). Muy rápidos; prueba muchos casos límite.
- **Integración / componente**: una pantalla o componente con sus hijos reales y la red simulada. Aquí está **la mayor parte del valor** en frontend.
- **Extremo a extremo** (Playwright, Cypress): flujos críticos en un navegador real contra un entorno real o casi (registro, login, pago). Lentos y más frágiles: **pocos y bien elegidos**.
Muchos equipos lo dibujan como un **trofeo**: mucho estático, algo de unitario, **mucha integración** y una punta de e2e. La herramienta "Comparador de tipos de test" del curso resume los compromisos.

### Un e2e que no sea frágil
```ts
test('compra con tarjeta', async ({ page }) => {
  await page.goto('/producto/teclado');
  await page.getByRole('button', { name: 'Añadir al carrito' }).click();
  await page.getByRole('link', { name: 'Carrito (1)' }).click();
  await page.getByRole('button', { name: 'Pagar' }).click();
  await expect(page.getByRole('heading', { name: 'Pedido confirmado' })).toBeVisible();
});
```
- Selectores por rol (Playwright también los tiene) y **esperas automáticas** de `expect`, no `waitForTimeout`.
- **Datos aislados**: cada test crea lo que necesita (usuario de prueba vía API) y no depende de otros tests.
- Autenticación preparada una vez y reutilizada (estado guardado) para no hacer login por la UI en cada test.

### Accesibilidad en los tests
- Consultar por rol ya valida mucho.
- `jest-axe`/`vitest-axe` o `@axe-core/playwright` detectan errores automáticos en cada pantalla.
- Prueba el **teclado** en componentes interactivos: `await user.tab()`, `await user.keyboard('{Escape}')`, y comprueba dónde queda el foco.

### Buenas prácticas
- Un test = **un comportamiento** con un nombre que lo describa ("deshabilita el botón mientras envía").
- Prueba también los **estados**: vacío, error, cargando, sin permisos.
- No pruebes detalles de implementación (estado interno, número de renders, nombres de funciones privadas).
- Evita **snapshots** grandes de HTML: cambian con cualquier cosa y nadie los revisa.
- Los tests son código: legibles, sin duplicación excesiva (helpers como `renderConProviders`).
- Un test que falla **a veces** (inestable) es peor que no tenerlo: arréglalo o quítalo y apúntalo.

### Lo que no cubren estos tests
- **Diseño visual**: regresión visual (capturas comparadas en Storybook o Playwright) para componentes clave.
- **Rendimiento**: Lighthouse en CI, presupuestos de bundle y RUM.
- **Compatibilidad**: e2e en varios navegadores (Chromium, Firefox, WebKit) en los flujos críticos.

### Errores comunes
- `getByTestId` en todas partes.
- Mockear el hook propio en lugar de la red.
- Esperas fijas que hacen los tests lentos e inestables.
- Probar que se llamó a `setState` en lugar de lo que ve el usuario.
- 100 % de cobertura como objetivo en sí.

### En resumen
**Consulta como una persona (rol y nombre), simula la red con MSW, invierte sobre todo en tests de integración, pocos e2e de flujos críticos, y nunca pruebes detalles de implementación.** Un buen test falla cuando el usuario notaría el fallo.

## Glosario usado
- API: Application Programming Interface. Contrato por el cual un programa expone funciones a otro.
- CI: Integración continua: cada cambio se construye y se prueba automáticamente en un servidor antes de integrarlo.
- Lector de pantalla: Software que lee en voz alta (o en braille) la interfaz usando el árbol de accesibilidad: NVDA, JAWS, VoiceOver, TalkBack.
- Foco: Indicador del elemento que recibe la entrada del teclado; debe verse siempre.
- ESLint: Herramienta que analiza el código y avisa de errores probables y malas prácticas según reglas configurables.
- Nombre accesible: Texto con el que las tecnologías de apoyo anuncian un elemento (de su label, contenido, alt o aria-label).
- Componente: Pieza reutilizable de interfaz; en React, una función que recibe props y devuelve lo que se pinta.
- Hook: Función de React que empieza por use (useState, useEffect…) y solo se llama en el nivel superior del componente.
- Lighthouse: Herramienta de laboratorio que audita rendimiento, accesibilidad y buenas prácticas de una página.
- TypeScript: Superconjunto de JavaScript con tipos estáticos que se comprueban al compilar y desaparecen en ejecución.
- Testing Library: Familia de librerías para probar componentes buscando elementos como un usuario: por rol, label o texto.
- Test de extremo a extremo: Prueba que recorre un flujo completo en un navegador real (Playwright, Cypress).
- MSW: Herramienta que intercepta peticiones de red para simular la API en tests y desarrollo.
- Regresión visual: Test que compara capturas de la interfaz con una referencia para detectar cambios visuales no deseados.
- Custom hook: Función propia que empieza por use y llama a otros hooks para reutilizar lógica; cada uso tiene su propio estado.

## Preguntas sugeridas al alumno
- (por-que) ¿Por qué buscar elementos por rol y nombre en lugar de por clase CSS?
- (comparar) Compara tests unitarios, de integración y e2e en frontend.
- (que-pasa-si) ¿Qué pasa si tus tests dependen de detalles internos del componente?
- (aplicar) Escribe los casos de test para un formulario de registro.
- (por-que) ¿Por qué usar findBy en vez de esperar 500 ms?
- (error-comun) Error común: mockear tus propios módulos en todos los tests.
- (comparar) ¿Por qué mockear tu propio hook usePedidos hace el test menos útil que simular la red con MSW?
- (aplicar) Un test falla una de cada diez veces en la CI. ¿Qué haces?

## Herramientas del curso en este subtema
- comparador: Comparador de tipos de test — Qué te da y qué cuesta cada tipo de prueba en frontend.
- checklist: Revisión de PR de semi senior — Lo que una revisión humana debe mirar que la CI no ve.
