# Altura Cowork

Landing page de **Altura Cowork**, una red de espacios de coworking en Medellín con sedes en El Poblado, Laureles y Envigado.

Proyecto del simulacro de Riwi: una página de una sola vista, responsive, hecha con **HTML** y **Tailwind CSS por CDN**, sin npm ni herramientas de construcción.

---

## Tecnologías

| Tecnología | Uso | Cómo se carga |
|---|---|---|
| HTML5 | Estructura y contenido con etiquetas semánticas | `index.html` |
| Tailwind CSS v4 | Clases utilitarias para el diseño | CDN de jsDelivr (`@tailwindcss/browser@4`) |
| CSS | Colores, tipografía y componentes propios | `style.css` |
| Google Fonts | Tipografía **Poppins** (400, 500, 600 y 700) | CDN de Google Fonts |

- **Sin npm:** no hay `package.json`, `node_modules` ni archivos generados.
- **Sin Bootstrap:** todo el diseño está hecho con Tailwind y `style.css`.
- **Sin JavaScript propio:** el menú móvil y las preguntas frecuentes funcionan solo con HTML y CSS.

---
## Cómo verlo

1. Clona o descarga el repositorio.
2. Abre `index.html` en el navegador (o usa la extensión **Live Server** de VS Code).

No hace falta instalar nada: Tailwind y la tipografía se cargan desde internet, así que se necesita conexión.

---

## Estructura del proyecto

```
Simulacro-Html-CSS/
├── assets/
│   └── img/
│       └── nosotros.png   # Ilustración de la sección Nosotros
├── index.html             # Estructura y contenido de la página
├── style.css              # Variables de color, tipografía y componentes propios
└── README.md              # Documentación del proyecto
```

---

## Paleta de colores

Los colores están definidos como variables CSS en `:root` (`style.css`) y se usan en Tailwind con la sintaxis `text-(--variable)` o `bg-(--variable)`. Así, para cambiar un color basta con editarlo en un solo lugar.

| Variable | Color | Uso |
|---|---|---|
| `--fondo` | `#0E141B` | Fondo general de la página |
| `--superficie` | `#1A2230` | Fondo de tarjetas |
| `--superficie-claro` | `#243044` | Superficies resaltadas |
| `--acento` | `#FFB547` | Color de marca: títulos, enlaces activos y botones |
| `--acento-dark` | `#F59E0B` | Hover del botón principal |
| `--texto` | `#FFFFFF` | Texto principal |
| `--suave` | `#9AA4B2` | Texto secundario y placeholders |

---

## Secciones

### 1. Encabezado (`<header>`)

- Logo **Altura Cowork** que enlaza al inicio de la página.
- Navegación con enlaces de ancla a cada sección: Inicio, Nosotros, Espacios, Preguntas, Opiniones, Precios y Contacto.
- **Menú móvil sin JavaScript:** un `checkbox` oculto (`peer sr-only`) y un `<label>` con el botón "Menú". Al marcarlo, la clase `peer-checked:flex` muestra la navegación. En pantallas medianas (`md:`) el botón se oculta y el menú se ve siempre en fila.
- El enlace activo se resalta con la clase `.activo` (color de acento y borde inferior en escritorio).

### 2. Inicio (`<section id="inicio">`)

Es la sección *hero*: presenta en pocos segundos lo que ofrece el coworking y lleva al visitante a una acción concreta, **reservar una visita**.

- **Títulos:** `<h1>` en color de acento (único en la página, importante para SEO y lectores de pantalla) y `<h2>` en blanco. El tamaño crece según la pantalla (`text-3xl sm:text-4xl md:text-5xl`).
- **Descripción:** párrafo con `max-w-xl` para que las líneas no sean demasiado largas y color `--suave` para diferenciarlo del título.
- **Formulario de reserva:**
  - Campo de correo con `type="email"` y `required`: el navegador valida el formato sin JavaScript y en el celular muestra el teclado con `@`.
  - `autocomplete="email"` permite que el navegador complete el correo.
  - `<label class="sr-only">` conectado con `for="correo"`: no se ve, pero los lectores de pantalla lo leen.
  - `method="post"` para que el correo no quede visible en la URL.
  - Diseño responsive: campo y botón uno debajo del otro en móvil (`flex-col`) y en la misma fila desde `sm:` (`sm:flex-row`).
  - Usa los componentes propios `.input` y `.btn` de `style.css`.

### 3. Nosotros (`<section id="nosotros">`)

Cuenta quién es Altura Cowork y qué ofrece, acompañado de una ilustración.

- **Diseño en dos columnas:** `grid` con `md:grid-cols-2`. En móvil el texto y la imagen van uno debajo del otro; desde `md:` quedan lado a lado y centrados verticalmente (`items-center`).
- **Contenido:** etiqueta `.etiqueta` "Nosotros", título `<h2>` que crece según la pantalla (`text-2xl sm:text-3xl md:text-4xl`) y párrafo en color `--suave` que menciona las tres sedes, el internet de fibra, el café de origen y la comunidad.
- **Botón "Ver espacios":** enlace `.btn` con un icono de flecha SVG que lleva a la sección `#espacios`.
- **Imagen:** `assets/img/nosotros.png` con `width` y `height` definidos (evita saltos de diseño mientras carga), texto `alt` descriptivo y esquinas redondeadas (`rounded-2xl`).
- Espaciado vertical responsive: `py-16 md:py-24`.

### 4. Espacios (`<section id="espacios">`)

Presenta los tipos de plan disponibles para cada tipo de equipo.

- **Diseño en dos columnas:** a la izquierda la etiqueta "Espacios", el título `<h2>` y una breve descripción; a la derecha la lista de planes.
- **Tarjetas de planes:** cada plan es un `<article class="card">` con un icono SVG dentro de un círculo de color de acento, un título `<h3>` y una descripción corta:

| Plan | Descripción |
|---|---|
| Escritorio flexible | Cualquier puesto libre, el día que quieras |
| Oficina privada | Espacio cerrado para el equipo, con llave y mobiliario incluido |
| Salas de reunión | Reserva por horas, con pantalla y videollamada listas |

- Las tarjetas se apilan en columna con `flex flex-col gap-4`.

---

## Componentes propios (`style.css`)

Están dentro de `@layer components`, así las utilidades de Tailwind pueden sobrescribirlos cuando haga falta.

| Clase | Descripción |
|---|---|
| `.nav-link` | Enlace de la navegación superior, con hover y estado `.activo` |
| `.side-link` | Enlace de navegación lateral |
| `.etiqueta` | Etiqueta pequeña en mayúsculas con fondo de acento translúcido |
| `.card` | Tarjeta con bordes redondeados, fondo `--superficie` y sombra |
| `.input` | Campo de texto redondeado con borde de acento al enfocarlo |
| `.btn` | Botón principal con fondo de acento |
| `.btn-outline` | Botón secundario con solo borde, que se rellena al pasar el mouse |

---

## Accesibilidad

- Etiquetas semánticas: `<header>`, `<nav>`, `<main>`, `<section>`, `<form>`, `<article>`.
- Jerarquía de títulos: un solo `<h1>`, `<h2>` para cada sección y `<h3>` para las tarjetas.
- Imágenes con texto `alt` descriptivo.
- `lang="es"` en el documento.
- Iconos SVG decorativos con `aria-hidden="true"`.
- Etiquetas `sr-only` para los controles que no tienen texto visible.
- Anillo de foco visible en el botón del menú (`peer-focus-visible:ring-2`) para quien navega con teclado.

---

## Pendiente

- [x] Sección Nosotros.
- [x] Sección Espacios.
- [ ] Secciones Preguntas, Opiniones, Precios y Contacto.

