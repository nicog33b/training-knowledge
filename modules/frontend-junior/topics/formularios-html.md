---
title: Formularios HTML
summary: Inputs con el tipo correcto, label, fieldset, validación nativa,
  autocomplete, mensajes de error accesibles y enviar con FormData.
order: 3
section: web-base
status: done
requires:
  - html-semantico
---

## Formularios HTML

Casi toda aplicación es, en el fondo, **formularios**: login, búsqueda, checkout, ajustes. HTML ya trae teclado, validación, autocompletado y envío; tu trabajo es **no romperlo** y añadir buenos mensajes de error.

### La pieza básica: label + input
```html
<label for="email">Correo electrónico</label>
<input id="email" name="email" type="email" autocomplete="email" required>
```
- El **`label`** con `for` (o envolviendo el input) da el **nombre accesible** y amplía la zona clicable. El `placeholder` **no** sustituye al label: desaparece al escribir y suele tener poco contraste.
- **`name`** es la clave con la que viaja el dato al enviar.
- **`type`** cambia el teclado en móvil y la validación: `email`, `tel`, `url`, `number`, `date`, `search`, `password`.
- **`autocomplete`** (`email`, `given-name`, `street-address`, `one-time-code`, `current-password`, `new-password`) permite al navegador y a los gestores de contraseñas rellenar. Ahorra tiempo y errores, y WCAG lo pide para datos personales.

### Agrupar opciones
```html
<fieldset>
  <legend>Método de envío</legend>
  <label><input type="radio" name="envio" value="normal" checked> Normal</label>
  <label><input type="radio" name="envio" value="express"> Express</label>
</fieldset>
```
`fieldset` + `legend` hace que el lector anuncie "Método de envío, Normal, botón de opción 1 de 2". Para elegir entre muchas opciones, `<select>`; para varias a la vez, checkboxes.

### Validación nativa
- Atributos: `required`, `minlength`, `maxlength`, `min`, `max`, `step`, `pattern`.
- El navegador bloquea el envío y muestra un mensaje. Con CSS puedes estilizar `:invalid`, pero mejor **`:user-invalid`**, que solo se activa cuando el usuario ya interactuó (no marca todo en rojo al cargar).
- Desde JavaScript: `input.checkValidity()`, `input.setCustomValidity('Ese usuario ya existe')`.

**La validación del cliente es para la experiencia; la del servidor, para la seguridad.** Cualquiera puede saltarse tu HTML.

### Mensajes de error accesibles
```html
<label for="pass">Contraseña</label>
<input id="pass" type="password" aria-describedby="pass-ayuda pass-error" aria-invalid="true">
<p id="pass-ayuda">Mínimo 12 caracteres.</p>
<p id="pass-error">La contraseña es demasiado corta.</p>
```
- El error va **junto al campo**, en texto (no solo en rojo) y conectado con **`aria-describedby`**.
- `aria-invalid="true"` marca el campo como erróneo.
- Al enviar con errores, mueve el **foco** al primer campo inválido o a un resumen de errores con enlaces a cada campo.
- Di **cómo arreglarlo**: "Escribe una fecha como 31/12/2026", no "Formato inválido".

### Enviar el formulario
Sin JavaScript, `<form action="/registro" method="post">` envía y navega. Con JavaScript:
```js
form.addEventListener('submit', async (e) => {
  e.preventDefault();
  const datos = new FormData(form);          // lee todos los campos por su name
  const res = await fetch('/api/registro', { method: 'POST', body: datos });
  if (!res.ok) mostrarErrores(await res.json());
});
```
- Escucha **`submit` en el form**, no `click` en el botón: así funciona también con Enter.
- `Object.fromEntries(new FormData(form))` lo convierte en un objeto para enviar JSON.
- Deshabilita el botón o muestra "Enviando…" para evitar dobles envíos, y vuelve a habilitarlo si falla.

### Buenas prácticas de diseño
- **Una columna**, labels encima del campo, campos opcionales marcados como "(opcional)".
- No pidas lo que no necesitas: cada campo extra baja la conversión.
- No bloquees pegar en contraseñas ni en códigos.
- Tamaño de objetivo suficiente en móvil y foco visible.

### Errores comunes
- Inputs sin `label` (solo placeholder) o con label sin `for`.
- Validar solo en el cliente.
- Mostrar todos los errores en rojo antes de que el usuario escriba nada.
- Errores que solo aparecen en un toast que desaparece a los 3 segundos.

### En resumen
**Label, type, name y autocomplete** en cada campo; validación nativa más validación en el servidor; errores en texto, junto al campo y conectados con `aria-describedby`; y envío escuchando `submit` con `FormData`.
