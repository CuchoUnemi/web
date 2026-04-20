# Cucho Store — Sitio Web Multi-página

Proyecto de reservas online dividido en archivos separados, con etiquetas semánticas HTML5, validaciones nativas y formulario con método POST que redirige a una página de confirmación.

---

## Estructura de archivos

```
cucho-store/
├── index.html          Página principal (hero + servicios destacados)
├── servicios.html      Catálogo completo de servicios
├── reservas.html       Formulario de reserva (POST)
├── confirmacion.html   Página de éxito tras la reserva
├── contacto.html       Información de contacto y horarios
├── css/
│   └── styles.css      Estilos globales compartidos por todas las páginas
└── README.md           Este documento
```

---

## Las 4 etiquetas semánticas principales

### 1. `<header>`
La cabecera del sitio. Contiene el logo y la navegación principal. Es compartida por todas las páginas y se marca con `role="banner"` para mayor compatibilidad con lectores de pantalla.

```html
<header role="banner">
  <a href="index.html" class="brand-name">CUCHO STORE</a>
  <nav aria-label="Navegación principal">...</nav>
</header>
```

**Por qué importa:** Google sabe que el contenido dentro de `<header>` es navegación y metadatos del sitio, no contenido principal. Los lectores de pantalla ofrecen atajos para saltar el header.

---

### 2. `<main>`
El contenido único y central de cada página. Solo puede haber uno por documento. El skip link (`<a href="#main-content">`) apunta aquí para usuarios de teclado.

```html
<main id="main-content">
  <section>...</section>
  <section>...</section>
</main>
```

**Por qué importa:** `<main>` le dice al navegador y a Google cuál es el contenido relevante. Aparece en el panel de accesibilidad de Chrome como "landmark principal".

---

### 3. `<section>`
Agrupa contenido temático dentro de `<main>`. Cada sección tiene un título propio vinculado con `aria-labelledby`.

```html
<section id="reservar" aria-labelledby="form-title">
  <h2 id="form-title">Reserva tu turno</h2>
  ...
</section>
```

**Por qué importa:** Permite a los lectores de pantalla listar las secciones de la página para navegación rápida. Google entiende que cada `<section>` tiene un tema propio.

---

### 4. `<article>`
Elemento independiente y reutilizable. Usado para cada tarjeta de servicio y cada tarjeta de contacto. Un `<article>` tiene sentido por sí solo, incluso fuera de su contexto.

```html
<article class="service-card">
  <h3>Corte de cabello</h3>
  <p>Corte clásico o moderno a tu gusto</p>
  <span class="card-price">$15</span>
</article>
```

**Por qué importa:** Google puede indexar y mostrar cada `<article>` como resultado independiente. Los lectores de pantalla anuncian "artículo" al entrar en él.

---

### Otras etiquetas semánticas presentes

| Etiqueta | Dónde | Para qué |
|---|---|---|
| `<footer>` | Todas las páginas | Pie de página con info legal y navegación secundaria |
| `<nav aria-label="...">` | Header y footer | Múltiples `<nav>` distinguibles por su etiqueta |
| `<address>` | Footer y contacto.html | Información de contacto del negocio |
| `<aside>` | reservas.html | Panel lateral con información complementaria |
| `<h1>` a `<h3>` | Todas las páginas | Jerarquía de títulos: nunca saltar niveles |
| `<label for="id">` | reservas.html | Vincula visualmente cada campo del formulario |
| `<table>` con `<thead>` | contacto.html | Horarios en tabla semántica con encabezados |

---

## El formulario: `method="POST"` vs `method="GET"`

### GET — para búsquedas y filtros

```html
<form method="GET" action="/buscar">
  <input type="text" name="q" />
</form>
<!-- Resultado: /buscar?q=corte+de+cabello -->
```

Los datos aparecen en la URL. Útil para búsquedas porque la URL es compartible, pero **nunca para datos personales**.

### POST — para reservas y formularios con datos privados

```html
<form method="POST" action="confirmacion.html">
  <input type="text" name="nombre" />
</form>
<!-- Los datos van en el cuerpo HTTP, no en la URL -->
```

En Cucho Store usamos POST porque enviamos nombre, teléfono y correo del cliente. Los datos no aparecen en el historial del navegador ni en los logs del servidor.

### Flujo de la reserva

```
reservas.html         →  validación JS  →  sessionStorage  →  confirmacion.html
(usuario llena form)     (todos los         (guarda datos       (muestra resumen
                          campos OK)         temporalmente)       con los datos)
```

En un proyecto con servidor real, el flujo sería:

```
reservas.html  →  POST /api/reservas  →  base de datos  →  redirect 302  →  confirmacion.html
```

---

## Los 4 tipos de input diferentes

```html
<!-- 1. type="text" — texto libre con minlength y maxlength -->
<input
  type="text"
  id="nombre"
  name="nombre"
  minlength="3"
  maxlength="60"
  required
/>

<!-- 2. type="email" — valida formato de email automáticamente -->
<input
  type="email"
  id="email"
  name="email"
  maxlength="100"
  required
/>

<!-- 3. type="tel" — campo numérico para teléfonos -->
<input
  type="tel"
  id="telefono"
  name="telefono"
  minlength="7"
  maxlength="20"
  pattern="[\+]?[0-9\s\-]+"
  required
/>

<!-- 4. type="date" — selector de fecha nativo del browser -->
<input
  type="date"
  id="fecha"
  name="fecha"
  required
/>
<!-- El atributo min se asigna dinámicamente con JS: fecha.min = hoy -->
```

### ¿Qué hace cada atributo de validación?

| Atributo | Qué valida | Ejemplo en Cucho Store |
|---|---|---|
| `required` | El campo no puede estar vacío | Todos los campos obligatorios |
| `minlength` | Mínimo de caracteres | Nombre: mín. 3 |
| `maxlength` | Máximo de caracteres | Nombre: máx. 60, Email: máx. 100, Tel: máx. 20 |
| `pattern` | Expresión regular | Teléfono: solo dígitos, espacios, guiones y `+` |
| `min` (en date) | Fecha mínima aceptada | Asignado con JS: no se puede reservar en el pasado |
| `type="email"` | Formato de email válido | Requiere `@` y dominio |

---

## Accesibilidad aplicada

Cada campo del formulario tiene tres atributos ARIA:

```html
<input
  type="text"
  id="nombre"
  aria-required="true"
  aria-invalid="false"       ← cambia a "true" cuando hay error
  aria-describedby="nombre-error"  ← vincula con el mensaje de error
/>
<span id="nombre-error" role="alert" aria-live="polite">
  El nombre debe tener entre 3 y 60 caracteres.
</span>
```

- `aria-required`: informa a lectores de pantalla que el campo es obligatorio.
- `aria-invalid`: cambia a `"true"` cuando el valor no pasa la validación.
- `aria-describedby`: vincula el input con su mensaje de error.
- `role="alert"` + `aria-live="polite"`: el error se anuncia automáticamente al activarse, sin que el usuario tenga que mover el foco.

El foco se mueve automáticamente al primer campo con error al intentar enviar:

```js
if (firstError) firstError.focus();
```

---

## Iconos SVG en lugar de emojis

Todos los iconos del sitio son SVG inline para garantizar:
- Escalado perfecto a cualquier tamaño sin pixelación
- Control total de color con `stroke="currentColor"`
- `aria-hidden="true"` para que los lectores de pantalla los ignoren
- Sin dependencia de fuentes de iconos externas

```html
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true">
  <path d="M22 16.92v3..."/>
</svg>
```

---

## CSS compartido

`css/styles.css` contiene los estilos de elementos que se repiten en todas las páginas: header, footer, nav, variables de diseño, skip link y utilidades. Cada página HTML solo importa un archivo de CSS y añade sus propios estilos dentro de `<style>` en el `<head>`.

---

*Cucho Store · Guayaquil, Ecuador · 2026*
