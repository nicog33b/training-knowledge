---
title: El modelo mental de React
summary: "UI = f(estado): render y commit, props y estado, inmutabilidad, keys,
  dónde vive el estado y qué provoca un re-render."
order: 3
section: lenguaje-y-modelo
status: done
requires: []
---

## El modelo mental de React

La idea central: **la interfaz es una función del estado**, `UI = f(estado)`. Tú describes cómo debe verse la UI para cada estado; React se encarga de llevar el DOM hasta ahí. Casi todos los bugs de React vienen de pensar en "cambiar la pantalla" en lugar de "cambiar el estado y dejar que la pantalla se derive".

### Render y commit
Cuando algo cambia, React trabaja en dos fases:
1. **Render**: llama a tus componentes (funciones) para obtener la nueva descripción de la UI. Es puro cálculo, sin tocar el DOM.
2. **Commit**: compara con la descripción anterior (**reconciliación**) y aplica al DOM **solo las diferencias**. Después ejecuta los efectos.

Consecuencias:
- **Renderizar no es pintar**: un re-render que no cambia nada no toca el DOM.
- Los renders deben ser **puros**: misma entrada (props, estado, context) → mismo resultado. Nada de peticiones, mutar variables externas ni `Math.random()` que cambie la salida.
- React puede renderizar un componente **varias veces** o descartar un render (en desarrollo, `StrictMode` lo hace a propósito para detectar impurezas).

### Props, estado y context
- **Props**: entrada desde el padre. Solo lectura.
- **Estado**: memoria propia del componente, cambia con su setter.
- **Context**: valores que un ancestro ofrece a todo su subárbol (tema, usuario, idioma) sin pasarlos nivel a nivel.
Lo que se puede **calcular** a partir de estos tres **no es estado**: calcúlalo en el render. Duplicarlo en otro `useState` crea dos fuentes de verdad que se desincronizan.

### El estado es una foto
```jsx
function Contador() {
  const [n, setN] = useState(0);
  function sumarTres() {
    setN(n + 1); setN(n + 1); setN(n + 1);   // n vale 0 en este render: queda en 1
  }
  function sumarTresBien() {
    setN((x) => x + 1); setN((x) => x + 1); setN((x) => x + 1); // 3
  }
}
```
Dentro de un render, `n` es **constante**: es la foto del estado en ese momento. El setter no cambia la variable, **programa** un render nuevo con el valor nuevo. React **agrupa** (*batching*) varias actualizaciones del mismo evento en un solo render. Si el valor nuevo depende del anterior, usa la forma con función.

### Inmutabilidad
React detecta cambios comparando **referencias** (`Object.is`). Si mutas un array (`items.push(x)`) y llamas al setter con el mismo array, puede no re-renderizar, y otros componentes que lo usan ven datos cambiados a sus espaldas.
```jsx
setUsuario({ ...usuario, direccion: { ...usuario.direccion, ciudad } }); // copia cada nivel que cambias
setItems(items.map((i) => (i.id === id ? { ...i, cantidad: i.cantidad + 1 } : i)));
```
Para estados anidados y complejos, `useReducer` o una librería como Immer hacen esto más legible.

### Identidad: posición y key
React conserva el estado de un componente mientras siga en **la misma posición del árbol con el mismo tipo**.
- Si cambias `<Formulario />` por `<Otro />` en el mismo sitio, el estado se pierde.
- Si un componente pasa de estar dentro de un `div` a estar dentro de una `section`, también.
- En listas, la **key** es la identidad: usa un id **estable** del dato. Con el índice, al insertar o reordenar, React mezcla el estado de las filas.
- Truco útil: **cambiar la key resetea** el componente. `<PerfilEditor key={usuarioId} />` empieza de cero al cambiar de usuario, sin efectos que limpien a mano.

### Dónde vive el estado
1. En el componente **más bajo** que lo necesite.
2. Si dos hermanos lo comparten, **súbelo** al padre común y pásalo por props.
3. Si lo necesitan muchos niveles, **context** (para datos que cambian poco) o **composición** (pasar componentes como `children` en lugar de reenviar props).
4. Si son **datos del servidor**, no son estado de UI: van a una caché de datos (TanStack Query, el framework).
5. Si debe sobrevivir a recargas y compartirse, a la **URL**.

### Qué provoca un re-render
- Cambió su **estado**.
- Se re-renderizó su **padre** (aunque las props no cambien).
- Cambió un **context** que consume.
Que algo se re-renderice **no es un problema** por sí mismo: suele ser rapidísimo. Solo optimiza cuando lo **midas** con el Profiler (ver "Rendimiento en React").

### Componentes de servidor y cliente (vista rápida)
En frameworks como Next.js, los **Server Components** se ejecutan en el servidor y no tienen estado ni efectos; los componentes con `'use client'` son los de siempre. El modelo mental sigue siendo `UI = f(datos)`, solo que parte del cálculo ocurre en el servidor. Lo verás a fondo en el curso senior.

### Errores comunes
- Guardar en estado lo derivable (el total, la lista filtrada).
- Mutar estado.
- Leer el estado "nuevo" justo después del setter y sorprenderse de que sigue el viejo.
- Definir un componente **dentro** de otro: en cada render es un tipo nuevo y React desmonta y pierde su estado.
- `key={Math.random()}`: monta todo de nuevo en cada render.

### En resumen
**UI = f(estado). Render puro → commit de diferencias. El estado es una foto por render, se reemplaza sin mutar, y su identidad depende de la posición y la key.** Pon cada estado lo más bajo posible y deriva todo lo demás.
