---
title: Formularios en React
summary: Controlados y no controlados, validación con esquema compartido,
  errores del servidor, accesibilidad de errores y acciones de formulario de
  React 19.
order: 7
section: datos-y-calidad
status: done
requires:
  - hooks-y-composicion
  - typescript-practico
---

## Formularios en React

Los formularios concentran casi todo lo difícil del frontend: estado, validación, accesibilidad, errores del servidor, rendimiento al escribir y estados de envío. Hacerlos bien de forma **consistente** en toda la app es una señal clara de nivel semi senior.

### Controlados frente a no controlados
- **Controlado**: el valor vive en el estado de React (`value` + `onChange`). Sabes siempre qué hay escrito; útil para formatear o validar en vivo. Con muchos campos, cada tecla re-renderiza el formulario.
- **No controlado**: el valor vive en el DOM (`defaultValue`) y lo lees al enviar con `FormData` o refs. Menos renders, más cercano al HTML.
Librerías como **React Hook Form** usan inputs no controlados registrados con refs: rendimiento bueno incluso con formularios enormes. TanStack Form es otra opción tipada.

### Una fuente de verdad para la validación
```tsx
const RegistroSchema = z.object({
  email: z.string().email('Escribe un correo válido, como ana@ejemplo.com'),
  password: z.string().min(12, 'Usa al menos 12 caracteres'),
  terminos: z.literal(true, { errorMap: () => ({ message: 'Acepta los términos para continuar' }) }),
});
type Registro = z.infer<typeof RegistroSchema>;

const { register, handleSubmit, formState: { errors, isSubmitting }, setError, setFocus } =
  useForm<Registro>({ resolver: zodResolver(RegistroSchema), mode: 'onTouched' });
```
- El **mismo esquema** valida en el cliente y, si compartes código, en el servidor. Los tipos salen de él.
- `mode: 'onTouched'`: valida un campo **cuando la persona lo abandona**, no en cada tecla desde el principio (marcar error mientras aún escribe el correo es hostil).
- Los mensajes dicen **cómo arreglarlo**.

### Campos accesibles, siempre igual
Encapsula el patrón en un componente para no olvidarlo nunca:
```tsx
function Campo({ label, error, ayuda, ...input }: CampoProps) {
  const id = useId();
  const describedBy = [ayuda && `${id}-ayuda`, error && `${id}-error`].filter(Boolean).join(' ') || undefined;
  return (
    <div>
      <label htmlFor={id}>{label}</label>
      <input id={id} aria-invalid={error ? true : undefined} aria-describedby={describedBy} {...input} />
      {ayuda && <p id={`${id}-ayuda`}>{ayuda}</p>}
      {error && <p id={`${id}-error`}>{error}</p>}
    </div>
  );
}
```
- `useId` da ids estables y únicos para enlazar label, ayuda y error.
- Error en **texto**, junto al campo, conectado con `aria-describedby`, y `aria-invalid`.
- Al enviar con errores, **mueve el foco** al primer campo inválido (`setFocus`) o a un resumen de errores con enlaces.

### Errores del servidor
La validación del cliente nunca cubre todo: "ese correo ya está registrado", "el cupón caducó", "sin stock". Diseña un formato de error por campo en la API y vuélcalo en el formulario:
```tsx
const onSubmit = handleSubmit(async (datos) => {
  const r = await api.registro(datos);
  if (r.status === 422) {
    const { errores } = await r.json();            // { email: 'Ya existe una cuenta con ese correo' }
    for (const [campo, mensaje] of Object.entries(errores)) setError(campo as keyof Registro, { message: mensaje });
    return;
  }
  if (!r.ok) return setError('root', { message: 'No pudimos crear la cuenta. Inténtalo de nuevo.' });
  navegar('/bienvenida');
});
```
Los errores **generales** (no de un campo) van en un mensaje visible arriba del formulario, anunciado con `role="alert"`.

### Estados de envío
- Botón deshabilitado o con "Creando cuenta…" mientras `isSubmitting`, para evitar **dobles envíos**.
- Si falla, vuelve a habilitarlo y **conserva lo escrito**. Perder un formulario largo por un error de red es imperdonable.
- Avisa antes de salir de un formulario con cambios sin guardar.
- Para formularios largos, guarda un **borrador** (sessionStorage) o divide en pasos con progreso.

### Acciones de formulario en React 19
React 19 permite pasar una **función** a `action`:
```tsx
function Suscribirse() {
  const [estado, accion, pendiente] = useActionState(async (_prev, formData: FormData) => {
    const r = await api.suscribir(formData.get('email'));
    return r.ok ? { ok: true } : { error: 'No se pudo suscribir' };
  }, null);
  return (
    <form action={accion}>
      <label htmlFor="email">Correo</label>
      <input id="email" name="email" type="email" required />
      <button disabled={pendiente}>{pendiente ? 'Enviando…' : 'Suscribirme'}</button>
      {estado?.error && <p role="alert">{estado.error}</p>}
    </form>
  );
}
```
- `useActionState` gestiona el resultado y el estado pendiente; `useFormStatus` permite a un botón hijo saber si su formulario se está enviando.
- Con Server Actions (Next.js), la función se ejecuta en el servidor y el formulario funciona **incluso antes de que cargue el JavaScript** (mejora progresiva).

### Campos difíciles
- **Fechas**: `type="date"` nativo es accesible y suficiente en muchos casos; los date pickers propios suelen fallar con teclado.
- **Selects con búsqueda** (combobox): usa una librería que siga el patrón APG.
- **Dinero y números**: `inputMode="decimal"` y formatea al salir del campo, no mientras se escribe.
- **Archivos**: muestra nombre, tamaño, progreso y errores de tipo o tamaño antes de subir.
- **Contraseñas**: botón "mostrar", `autocomplete="new-password"` y no bloquees pegar.

### Errores comunes
- Validar en cada tecla desde el primer carácter.
- Errores solo en color o en un toast que desaparece.
- Perder los datos al fallar el envío.
- Duplicar las reglas de validación en cliente y servidor sin compartirlas.
- Botón "Enviar" que se puede pulsar dos veces.

### En resumen
**Un esquema como fuente de verdad, un componente de campo accesible reutilizado en todas partes, errores del servidor por campo, foco al primer error, envío protegido contra duplicados y sin perder lo escrito.** Las acciones de React 19 simplifican el estado pendiente y el resultado.
