# Subtema: Formularios en React [frontend-semi-senior/formularios-en-react]
Controlados y no controlados, validación con esquema compartido, errores del servidor, accesibilidad de errores y acciones de formulario de React 19.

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

## Subtemas relacionados (solo resumen; el cuerpo con leer_subtema)
- hooks-y-composicion: Hooks y composición de componentes — useRef, useReducer, useMemo, useCallback, custom hooks, children y composición, componentes compuestos y cuándo sobra memorizar. [secciones: Hooks y composición de componentes · Las reglas de los hooks · useRef: memoria que no re-renderiza · useReducer: lógica de estado en un sitio · useMemo y useCallback · useId, useContext y compañía · Custom hooks: reutilizar lógica, no estado · Composición: children y slots · Componentes compuestos · Controlado o no controlado · Errores comunes · En resumen]
- typescript-practico: TypeScript práctico — Tipos que aportan: inferencia, uniones y estrechamiento, genéricos, tipos de utilidad, unknown frente a any y validar en el borde (zod). [secciones: TypeScript práctico · Deja que infiera, anota en los bordes · type e interface · Uniones y estrechamiento · Uniones discriminadas: estados imposibles fuera · Genéricos · Tipos de utilidad · any frente a unknown · Validar en el borde · Tipar React sin sufrir · Configuración · Errores comunes · En resumen]

## Glosario usado
- API: Application Programming Interface. Contrato por el cual un programa expone funciones a otro.
- DOM: Árbol de objetos que representa la página y que JavaScript puede leer y modificar.
- Foco: Indicador del elemento que recibe la entrada del teclado; debe verse siempre.
- Mejora progresiva: Construir primero lo que funciona en todas partes y añadir mejoras donde el navegador las soporta.
- sessionStorage: Como localStorage pero solo vive mientras dura la pestaña y no se comparte con otras.
- Componente: Pieza reutilizable de interfaz; en React, una función que recibe props y devuelve lo que se pinta.
- React: Librería para construir interfaces como funciones del estado, con componentes y reconciliación del DOM.
- APG: Guía del W3C con patrones accesibles (diálogo, pestañas, combobox) y su comportamiento de teclado.
- useRef: Hook que guarda una caja { current } que persiste entre renders sin provocarlos; también da acceso a nodos del DOM.
- React Hook Form: Librería de formularios que registra inputs no controlados con refs, con validación por esquema y pocos renders.
- Server Action: Función marcada para ejecutarse en el servidor que se puede llamar desde un formulario o el cliente.
- Combobox: Input con una lista de opciones desplegable que se recorre con flechas; patrón difícil, mejor de una librería probada.

## Preguntas sugeridas al alumno
- (por-que) ¿Por qué validar con mode onTouched y no en cada tecla desde el principio?
- (aplicar) El servidor responde 422 con errores por campo. ¿Cómo los muestras?
- (comparar) Compara un formulario controlado con useState y uno con React Hook Form.
- (que-pasa-si) ¿Qué pasa si el envío falla por red y el formulario se resetea?
- (por-que) ¿Qué aporta useActionState de React 19 a un formulario?
- (error-comun) Error común: el botón de Enviar se puede pulsar dos veces y se crean dos pedidos.

## Herramientas del curso en este subtema
- checklist: Revisión de PR de semi senior — Lo que una revisión humana debe mirar que la CI no ve.
