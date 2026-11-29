# Subtema: Internacionalización (i18n) [frontend-semi-senior/internacionalizacion]
Textos traducibles con ICU, plurales, fechas, números y monedas con Intl, idiomas de derecha a izquierda y no concatenar frases.

## Internacionalización (i18n)

**Internacionalizar** (i18n) es preparar la app para cualquier idioma y región; **localizar** (l10n) es adaptarla a uno concreto. Hacerlo desde el principio cuesta poco; añadirlo a una app con miles de textos escritos a mano cuesta meses. Y aunque hoy solo tengas un idioma, formatear bien fechas, números y monedas ya es i18n.

### Lo que cambia entre idiomas y regiones
- **Textos** y su longitud: el alemán puede ocupar un 30–40 % más que el inglés; el diseño debe aguantarlo.
- **Plurales**: el inglés tiene dos formas; el árabe, seis; el japonés, una.
- **Género y concordancia**.
- **Fechas y horas**: `29/11/2026` en España, `11/29/2026` en EE. UU.; zonas horarias.
- **Números**: `1.234,5` en España, `1,234.5` en EE. UU.
- **Monedas**: símbolo, posición y decimales.
- **Dirección del texto**: árabe y hebreo van de **derecha a izquierda** (RTL).
- **Orden alfabético**: la "ñ" o los acentos ordenan distinto según el idioma.

### Intl: formatear sin librerías
```ts
const locale = 'es-ES';
new Intl.DateTimeFormat(locale, { dateStyle: 'long', timeStyle: 'short', timeZone: 'Europe/Madrid' }).format(fecha);
// "29 de noviembre de 2026, 10:30"
new Intl.NumberFormat(locale, { style: 'currency', currency: 'EUR' }).format(1234.5);   // "1234,50 €"
new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD' }).format(1234.5);  // "$1,234.50"
new Intl.NumberFormat(locale, { style: 'percent' }).format(0.125);                     // "13 %"
new Intl.RelativeTimeFormat(locale, { numeric: 'auto' }).format(-1, 'day');            // "ayer"
new Intl.ListFormat(locale, { type: 'conjunction' }).format(['Ana', 'Luis', 'Eva']);   // "Ana, Luis y Eva"
new Intl.PluralRules('ar').select(3);                                                   // "few"
['ñu', 'nube', 'oso'].toSorted(new Intl.Collator('es').compare);                       // ordena bien la ñ
```
**`Intl`** viene en todos los navegadores modernos y en Node: no necesitas librerías de fechas solo para mostrarlas. Crea los formateadores una vez y reutilízalos (son caros de construir).

### Mensajes con ICU
No concatenes frases:
```ts
// ❌ imposible de traducir bien
`Tienes ${n} mensaje${n === 1 ? '' : 's'} de ${nombre}`
```
Usa **mensajes ICU** con variables, plurales y selección:
```
{n, plural,
  =0 {No tienes mensajes de {nombre}}
  one {Tienes # mensaje de {nombre}}
  other {Tienes # mensajes de {nombre}}}
```
Cada idioma escribe su frase completa con sus propias reglas y orden de palabras. Librerías como **FormatJS (react-intl)**, i18next, Lingui o next-intl leen estos mensajes:
```tsx
<FormattedMessage id="bandeja.resumen" defaultMessage="{n, plural, one {# mensaje} other {# mensajes}}" values={{ n }} />
```

### Organización de los textos
- **Claves con significado** (`checkout.boton.pagar`), no el texto en inglés como clave.
- Un archivo por idioma y por zona de la app, cargado **bajo demanda** (no mandes los 20 idiomas en el bundle).
- **Contexto para traductores**: dónde aparece, límite de caracteres, qué es cada variable.
- Extrae los textos con una herramienta y que la **CI falle** si falta una clave en algún idioma.
- Nunca textos dentro de imágenes.

### Elegir el idioma
1. Preferencia **explícita** del usuario (guardada en su perfil o cookie).
2. Idioma en la **URL** (`/es/precios`, `/en/pricing`): compartible y bueno para SEO, con `<link rel="alternate" hreflang="…">`.
3. `Accept-Language` del navegador como valor inicial.
Pon siempre **`<html lang="es">`** (y `lang` en fragmentos de otro idioma): el lector de pantalla elige la voz y la pronunciación por él. Ofrece un selector de idioma con el nombre de cada idioma **en ese idioma** ("Deutsch", no "Alemán").

### RTL: derecha a izquierda
- `<html dir="rtl">` y usa **propiedades lógicas** (`margin-inline-start`, `padding-inline`, `inset-inline-end`, `text-align: start`): el diseño se invierte solo.
- Iconos con dirección (flechas, "atrás") se invierten; los que no (un reloj, un logotipo), no.
- Mezcla de direcciones (un número de teléfono dentro de texto árabe): `<bdi>` aísla fragmentos.

### Fechas y zonas horarias
- Guarda y transmite fechas en **UTC con ISO 8601** (`2026-11-29T09:30:00Z`).
- Muestra en la **zona del usuario** (o la relevante: la hora de un vuelo en la zona del aeropuerto).
- Cuidado con `new Date('2026-11-29')`: se interpreta como medianoche **UTC** y en América puede mostrarse como el día 28.
- Para cálculos de calendario complejos, la API **Temporal** (llegando a los navegadores) o una librería.

### Diseño que aguanta
- Layouts flexibles: nada de anchos fijos para botones con texto.
- Prueba con **pseudolocalización** (textos alargados y con acentos: "[Ťéñéŕ ćúéñŧá ŧŕàñśƒéŕéñćíà]") para descubrir textos sin traducir y diseños que se rompen.
- Fuentes que tengan los caracteres de todos tus idiomas.

### Errores comunes
- Concatenar frases y plurales con `if`.
- Formatear fechas y números a mano.
- Olvidar `lang` en el HTML.
- `margin-left` por todas partes que rompe el RTL.
- Cargar todos los idiomas en el bundle inicial.
- Fechas sin zona horaria que se muestran un día antes.

### En resumen
**`Intl` para fechas, números, monedas, listas y orden; mensajes ICU completos con plurales en lugar de concatenar; claves con contexto cargadas bajo demanda; `lang` y `dir` correctos con propiedades lógicas; y fechas en UTC mostradas en la zona adecuada.**

## Glosario usado
- API: Application Programming Interface. Contrato por el cual un programa expone funciones a otro.
- CI: Integración continua: cada cambio se construye y se prueba automáticamente en un servidor antes de integrarlo.
- Landmark: Región principal de la página (header, nav, main, aside, footer) por la que se puede navegar con lector de pantalla.
- Lector de pantalla: Software que lee en voz alta (o en braille) la interfaz usando el árbol de accesibilidad: NVDA, JAWS, VoiceOver, TalkBack.
- SEO: Optimización para buscadores: que las páginas se entiendan e indexen bien.
- Propiedad lógica: Propiedad CSS que usa inicio/fin del texto (margin-inline, padding-block) en vez de izquierda/derecha; se adapta a idiomas RTL.
- Cookie: Dato pequeño que el navegador guarda por dominio y envía en cada petición a ese dominio; se usa sobre todo para la sesión.
- Node.js: Entorno que ejecuta JavaScript fuera del navegador; en frontend se usa para herramientas (servidor de desarrollo, build, tests).
- React: Librería para construir interfaces como funciones del estado, con componentes y reconciliación del DOM.
- i18n: Preparar una app para cualquier idioma y región (textos, formatos, dirección); l10n es adaptarla a uno concreto.
- Intl: API nativa para formatear fechas, números, monedas, listas, plurales y ordenar texto según la locale.
- ICU: Formato de mensajes traducibles con variables, plurales y selección, que cada idioma escribe completo.
- Pseudolocalización: Sustituir los textos por versiones alargadas y con acentos para detectar textos sin traducir y diseños que se rompen.
- RTL: Idiomas que se escriben de derecha a izquierda (árabe, hebreo); se activan con dir="rtl".
- ISO 8601: Formato estándar de fechas (2026-11-29T09:30:00Z); conviene guardar y transmitir en UTC.

## Preguntas sugeridas al alumno
- (por-que) ¿Por qué no se debe concatenar 'Tienes ' + n + ' mensajes de ' + nombre?
- (que-pasa-si) ¿Qué pasa con new Date('2026-11-29') al mostrarlo a un usuario en México?
- (aplicar) Formatea 1234.5 como precio en euros para España y en dólares para EE. UU.
- (aplicar) ¿Qué necesitas para que la app funcione en árabe además de traducir?
- (comparar) Compara poner el idioma en la URL (/es/precios) con detectarlo solo con Accept-Language.
- (error-comun) Error común: un botón con ancho fijo que en alemán corta el texto.

## Simulaciones del subtema
- clasificar: ¿Intl o mensaje traducido?
