# Subtema: React: primeros pasos [frontend-junior/react-primeros-pasos]
Componentes, JSX, props, useState, eventos, listas con key y formularios controlados: lo justo para construir una pantalla con React.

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

## Subtemas relacionados (solo resumen; el cuerpo con leer_subtema)
- objetos-arrays-y-funciones: Objetos, arrays y funciones — map, filter, reduce y compañía, desestructuración, spread, inmutabilidad, this, clases y optional chaining: el JavaScript del día a día. [secciones: Objetos, arrays y funciones · Objetos · Desestructuración · Spread y rest · Métodos de arrays que debes dominar · Mutar o no mutar · this, en lo justo · Clases · Funciones de orden superior · JSON · Errores comunes · En resumen]
- dom-y-eventos: DOM y eventos — Seleccionar y modificar el DOM, crear elementos sin XSS, escuchar eventos, propagación y delegación, y no bloquear el hilo principal. [secciones: DOM y eventos · Seleccionar · Modificar · Crear elementos de forma segura · Escuchar eventos · Propagación: captura y burbujeo · Delegación de eventos · El hilo principal: no lo bloquees · Observadores · Accesibilidad · Errores comunes · En resumen]

## Glosario usado
- DOM: Árbol de objetos que representa la página y que JavaScript puede leer y modificar.
- XSS: Ataque que inyecta código en una página (p. ej. vía innerHTML con datos del usuario) para ejecutarlo en el navegador de otros.
- Componente: Pieza reutilizable de interfaz; en React, una función que recibe props y devuelve lo que se pinta.
- JSX: Sintaxis parecida a HTML dentro de JavaScript que React convierte en llamadas que describen la interfaz.
- Hook: Función de React que empieza por use (useState, useEffect…) y solo se llama en el nivel superior del componente.
- useState: Hook que guarda un valor de estado del componente y devuelve el valor actual y la función para cambiarlo.
- Elevar el estado: Mover un estado al ancestro común de los componentes que lo necesitan y pasarlo como props.
- Props: Datos de solo lectura que un componente recibe de su padre.
- React: Librería para construir interfaces como funciones del estado, con componentes y reconciliación del DOM.
- Re-render: Volver a ejecutar un componente para obtener la nueva descripción de la UI tras un cambio.

## Preguntas sugeridas al alumno
- (por-que) ¿Por qué React no actualiza la pantalla si haces lista.push(nuevo) y luego setLista(lista)?
- (que-pasa-si) ¿Qué pasa si usas el índice del array como key en una lista que se puede reordenar?
- (comparar) Compara props y estado.
- (error-comun) ¿Qué está mal en onClick={borrar(tarea.id)}?
- (aplicar) Tienes items del carrito en el estado. ¿Guardas también el total en otro useState?
- (error-comun) ¿Por qué {cantidad && <Aviso />} puede pintar un 0 en la pantalla?

## Simulaciones del subtema
- clasificar: ¿Estado, prop o calculado?
