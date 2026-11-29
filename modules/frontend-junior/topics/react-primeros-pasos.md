---
title: "React: primeros pasos"
summary: "Componentes, JSX, props, useState, eventos, listas con key y
  formularios controlados: lo justo para construir una pantalla con React."
order: 19
section: primer-framework
status: done
requires:
  - objetos-arrays-y-funciones
  - dom-y-eventos
---

## React: primeros pasos

**React** es la librería de interfaz más usada en ofertas de frontend. Su idea central: describes **cómo debe verse la interfaz para un estado dado**, y React se encarga de actualizar el DOM cuando el estado cambia. Aquí verás lo justo para construir una pantalla; el modelo mental profundo está en el curso semi senior.

### Componentes
Un **componente** es una función que devuelve lo que se pinta. Su nombre empieza por **mayúscula**:
```jsx
function Saludo() {
  return <h1>Hola, mundo</h1>;
}
export default function App() {
  return (
    <main>
      <Saludo />
      <Saludo />
    </main>
  );
}
```
Divide la interfaz en piezas: `Cabecera`, `ListaProductos`, `TarjetaProducto`, `Carrito`. Cada pieza en su archivo, con una responsabilidad clara.

### JSX
JSX parece HTML pero es **JavaScript**:
- Expresiones entre llaves: `<p>Total: {formatear(total)}</p>`.
- Atributos en camelCase: `className` (no `class`), `htmlFor` (no `for`), `onClick`, `tabIndex`.
- Un componente devuelve **un solo elemento raíz**; si no quieres un `div` extra, usa un fragmento `<>…</>`.
- Etiquetas siempre cerradas: `<img />`, `<input />`.
- React **escapa** el texto que metes entre llaves: `{comentario}` nunca se ejecuta como HTML. Por eso es seguro frente a XSS (salvo `dangerouslySetInnerHTML`, que evita esa protección).

### Props: datos de padre a hijo
```jsx
function TarjetaProducto({ nombre, precio, enOferta = false }) {
  return (
    <article className="tarjeta">
      <h2>{nombre}</h2>
      <p>{precio} €</p>
      {enOferta && <span className="etiqueta">Oferta</span>}
    </article>
  );
}
<TarjetaProducto nombre="Teclado" precio={49} enOferta />
```
- Las **props** son los argumentos del componente: entran de **padre a hijo**.
- Son de **solo lectura**: un componente nunca modifica sus props.
- `children` es una prop especial con lo que va entre las etiquetas: `<Panel><p>Hola</p></Panel>`.

### Estado con useState
El **estado** es la memoria del componente: datos que cambian con la interacción.
```jsx
import { useState } from 'react';

function Contador() {
  const [n, setN] = useState(0);
  return (
    <button type="button" onClick={() => setN(n + 1)}>
      Has pulsado {n} veces
    </button>
  );
}
```
- `useState(inicial)` devuelve el **valor actual** y la **función para cambiarlo**.
- Llamar a `setN` pide a React que **vuelva a ejecutar** el componente con el valor nuevo (re-render) y actualice el DOM.
- **No cambies el estado directamente** (`n = 5` o `lista.push(x)`): React no se entera. Crea un valor nuevo:
```jsx
setTareas([...tareas, nueva]);                                  // añadir
setTareas(tareas.filter((t) => t.id !== id));                   // quitar
setTareas(tareas.map((t) => (t.id === id ? { ...t, hecha: true } : t))); // cambiar
```
- Si el valor nuevo depende del anterior, usa la forma con función: `setN((prev) => prev + 1)`.
- Los **hooks** (`useState` y todos los `use…`) se llaman siempre en el nivel superior del componente, nunca dentro de `if` ni bucles.

### Eventos
```jsx
<button type="button" onClick={() => borrar(id)}>Borrar</button>
<input onChange={(e) => setTexto(e.target.value)} />
<form onSubmit={(e) => { e.preventDefault(); enviar(); }}>
```
Pasa una **función** (`onClick={borrar}` o `onClick={() => borrar(id)}`), no su resultado (`onClick={borrar(id)}` la ejecutaría al pintar).

### Renderizado condicional y listas
```jsx
{cargando ? <p>Cargando…</p> : <Lista items={items} />}
{error && <p role="alert">{error}</p>}

<ul>
  {productos.map((p) => (
    <li key={p.id}><TarjetaProducto {...p} /></li>
  ))}
</ul>
```
- Cada elemento de una lista necesita una **`key`** única y **estable** (el `id` del dato). Con el índice del array, al reordenar o borrar, React confunde elementos y mezcla su estado.
- Cuidado con `{cantidad && …}`: si `cantidad` es 0, pinta un "0". Usa `{cantidad > 0 && …}`.

### Formularios controlados
```jsx
function Buscador({ onBuscar }) {
  const [q, setQ] = useState('');
  return (
    <form role="search" onSubmit={(e) => { e.preventDefault(); onBuscar(q); }}>
      <label htmlFor="q">Buscar</label>
      <input id="q" value={q} onChange={(e) => setQ(e.target.value)} />
      <button>Buscar</button>
    </form>
  );
}
```
El input **controlado** toma su valor del estado (`value={q}`) y lo actualiza en cada cambio. Así siempre sabes qué hay escrito y puedes validar o transformar.

### Elevar el estado
Si dos componentes necesitan el mismo dato, el estado vive en su **ancestro común** y baja como props; los hijos avisan de cambios con funciones (`onBuscar`, `onBorrar`). Es el flujo de datos de React: **datos hacia abajo, eventos hacia arriba**.

### Cargar datos (primer contacto)
```jsx
import { useEffect, useState } from 'react';
function Usuarios() {
  const [usuarios, setUsuarios] = useState([]);
  const [error, setError] = useState(null);
  useEffect(() => {
    const ctrl = new AbortController();
    fetch('/api/usuarios', { signal: ctrl.signal })
      .then((r) => { if (!r.ok) throw new Error(r.status); return r.json(); })
      .then(setUsuarios)
      .catch((e) => { if (e.name !== 'AbortError') setError('No se pudo cargar'); });
    return () => ctrl.abort();      // limpieza al desmontar
  }, []);
  if (error) return <p role="alert">{error}</p>;
  return <ul>{usuarios.map((u) => <li key={u.id}>{u.nombre}</li>)}</ul>;
}
```
`useEffect` ejecuta código **después de pintar** para sincronizar con algo externo (aquí, la red). En proyectos reales se usa una librería de datos (TanStack Query) o el framework; lo verás en semi senior.

### Errores comunes
- Mutar el estado (`push`, asignar) y esperar que se repinte.
- `key={index}` en listas que cambian.
- `onClick={funcion()}` en lugar de `onClick={funcion}`.
- Guardar en estado lo que se puede **calcular** (el total del carrito se calcula de los items, no se guarda aparte).
- Componentes gigantes de 500 líneas: divide.

### En resumen
**Componentes = funciones que devuelven JSX; props bajan, eventos suben; el estado se cambia con su setter y nunca se muta; listas con `key` estable.** Con eso ya construyes pantallas reales.
