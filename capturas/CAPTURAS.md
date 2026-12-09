# Capturas y validación — Valhalla Landing

Evidencia visual del proyecto: cómo se ve en **móvil** y en **escritorio**, y los resultados de los **validadores W3C** de HTML y CSS.

## Tabla de contenidos

1. [Capturas responsive](#1-capturas-responsive)
2. [Validación W3C](#2-validación-w3c)
3. [Resumen](#3-resumen)

---

## 1. Capturas responsive

### 1.1 Móvil — 375 px

![Vista móvil a 375 px](capturas/movil-375px.png)

**Qué se observa:**

- El menú de navegación pasa a **varias líneas** y el botón *Planes* queda resaltado debajo de los enlaces.
- El título principal y la descripción se centran y ocupan todo el ancho.
- El formulario de suscripción en forma de cápsula se ajusta al ancho de la pantalla.
- La sección *Nosotros* se muestra en **una sola columna**.

### 1.2 Escritorio — 1440 px

![Vista de escritorio a 1440 px](capturas/escritorio-1440px.png)

**Qué se observa:**

- La barra de navegación muestra el logo a la izquierda y los enlaces a la derecha, con *Planes* como botón de acción.
- El contenido está centrado dentro de un contenedor de ancho máximo.
- La sección *Nosotros* se divide en **dos columnas**: texto a la izquierda e imagen a la derecha.
- Comienza la sección de *Servicios* con la primera tarjeta (*Publicación*).

### 1.3 Comparativa

| Elemento | Móvil (375 px) | Escritorio (1440 px) |
|---|---|---|
| Navegación | Enlaces en varias líneas | Una sola fila, alineada a la derecha |
| Hero | Título en 4 líneas | Título en 2 líneas |
| Formulario | Ocupa todo el ancho | Ancho limitado y centrado |
| Nosotros | 1 columna | 2 columnas (texto + imagen) |

---

## 2. Validación W3C

### 2.1 Validador HTML

![Resultado del validador HTML de W3C](capturas/validador-html-w3c.png)

**Resultado:** 1 error y 4 advertencias.

| # | Tipo | Mensaje | Cómo corregirlo |
|---|---|---|---|
| 1 | ⚠️ Warning | El documento está en español, pero `<html>` tiene `lang="en"`. | Cambiar a `<html lang="es">`. |
| 2 | ⚠️ Warning | `<article id="testimonial-1">` no tiene encabezado. | Agregar un `h2`–`h6` dentro del artículo (puede ser oculto con `.sr-only`). |
| 3 | ⚠️ Warning | `<article id="testimonial-2">` no tiene encabezado. | Igual que el anterior. |
| 4 | ⚠️ Warning | `<article id="testimonial-3">` no tiene encabezado. | Igual que el anterior. |
| 5 | ❌ Error | Etiqueta de cierre `</section>` sobrante (línea 273). | Eliminar ese `</section>`. |

### 2.2 Validador CSS

![Resultado del validador CSS de W3C](capturas/validador-css-w3c.png)

**Resultado:** ✅ **Sin errores** — el archivo `styles.css` valida como **CSS level 3 + SVG**.

El validador reporta **31 advertencias**. Las advertencias del validador CSS suelen deberse a variables personalizadas (`var(--...)`) o a prefijos de proveedor (por ejemplo `-webkit-background-clip`), y no son errores.

---

## 3. Resumen

| Validación | Estado | Detalle |
|---|---|---|
| Responsive móvil (375 px) | ✅ | Diseño en una columna |
| Responsive escritorio (1440 px) | ✅ | Diseño en dos columnas |
| HTML (W3C) | ⚠️ Pendiente | 1 error y 4 advertencias por corregir |
| CSS (W3C) | ✅ | 0 errores, 31 advertencias |

### Pendientes para dejar el HTML limpio

- [ ] Eliminar el `</section>` sobrante.
- [ ] Cambiar `lang="en"` por `lang="es"`.
- [ ] Añadir un encabezado a cada `<article>` de testimonios.
