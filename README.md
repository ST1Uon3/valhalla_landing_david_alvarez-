# Valhalla — Landing Page

Landing page responsive para **Valhalla**, un servicio ficticio de **auditoría de software**. El sitio presenta la propuesta de valor de la empresa, sus servicios, preguntas frecuentes, testimonios de clientes y planes de precios, con el objetivo de captar suscriptores y convertir visitantes en clientes.

> Proyecto desarrollado por **David Álvarez** como práctica de maquetación web con HTML, CSS y Bootstrap.

---

## Tabla de contenidos

1. [¿Qué es este proyecto?](#qué-es-este-proyecto)
2. [¿Qué ofrece Valhalla?](#qué-ofrece-valhalla)
3. [Secciones de la página](#secciones-de-la-página)
4. [Tecnologías utilizadas](#tecnologías-utilizadas)
5. [Estructura del proyecto](#estructura-del-proyecto)
6. [Cómo ejecutarlo](#cómo-ejecutarlo)
7. [Sistema de diseño](#sistema-de-diseño)
8. [Diseño responsive](#diseño-responsive)
9. [Accesibilidad](#accesibilidad)
10. [Limitaciones y mejoras futuras](#limitaciones-y-mejoras-futuras)

---

## ¿Qué es este proyecto?

Es un sitio web **estático de una sola página** (*one-page landing*) que funciona como carta de presentación de Valhalla, una empresa que **audita código y software** para detectar errores, vulnerabilidades y deuda técnica antes de que lleguen a producción.

La página no tiene backend ni JavaScript propio: todo el contenido se construye con HTML semántico y se estiliza con CSS personalizado, apoyándose en Bootstrap únicamente para la sección de precios.

**Mensaje principal del sitio:**
> *"Soluciones inteligentes para hacer crecer tu negocio en línea. Auditamos tu código, detectamos riesgos antes de que lleguen a producción y te ayudamos a lanzar software confiable."*

---

## ¿Qué ofrece Valhalla?

Según el contenido de la landing, la empresa combina **revisiones humanas** y **herramientas automáticas** para entregar un reporte claro, con prioridades y pasos concretos para corregir problemas. Sus servicios son:

| Servicio | Descripción |
|---|---|
| 🚀 **Publicación** | Planear, revisar y publicar cada versión con controles de calidad automáticos. |
| 📊 **Analítica** | Medir el rendimiento de la aplicación con reportes fáciles de entender. |
| 🤝 **Acompañamiento** | Un auditor asignado resuelve dudas y revisa cada hallazgo junto al cliente. |

**Público objetivo:** startups, agencias y áreas de TI de toda Latinoamérica.

### Planes de precios

Los precios se cobran **por repositorio al mes**:

| Plan | Precio | Incluye |
|---|---|---|
| **Básico** | 40 USD | Análisis estático de código y dependencias, detección de vulnerabilidades críticas, reporte mensual con priorización. |
| **Pro** *(destacado)* | 70 USD | Todo lo del Básico, revisión humana de arquitectura y deuda técnica, controles de calidad en cada versión. |
| **Empresa** | 110 USD | Auditoría continua y analítica de rendimiento, auditor asignado con revisión conjunta de hallazgos, soporte prioritario. |

---

## Secciones de la página

| # | Sección | ID / ancla | Qué contiene |
|---|---|---|---|
| 1 | **Header / Navbar** | `#inicio` | Marca "Desarrollo" con texto en degradado y enlaces de navegación; el botón *Precios* está resaltado como llamado a la acción. |
| 2 | **Hero** | — | Título principal, descripción y formulario de suscripción por correo en formato cápsula. |
| 3 | **Nosotros** | `#nosotros` | Explica qué hace la empresa, con una imagen del equipo y un enlace "conoce más" hacia Servicios. |
| 4 | **Servicios** | `#servicios` | Texto de contexto y tres tarjetas con los servicios (Publicación, Analítica, Acompañamiento). |
| 5 | **Preguntas frecuentes** | `#preguntas` / `#faq` | Acordeón con tres preguntas y un formulario de suscripción al boletín. |
| 6 | **Testimonios** | `#testimonios` | Tres tarjetas con citas de clientes (Amelia Ortiz, Jacobo Restrepo y Mariana Quintero) con su foto, nombre y cargo. |
| 7 | **Precios** | `#precios` | Tres tarjetas de planes (Básico, Pro, Empresa) construidas con componentes de Bootstrap. |
| 8 | **Footer** | — | Copyright, navegación secundaria y botón "Volver arriba". |

La navegación se realiza mediante **anclas internas** (`href="#seccion"`), por lo que el usuario se desplaza por la página sin recargarla.

---

## Tecnologías utilizadas

- **HTML5** — estructura semántica (`header`, `nav`, `section`, `article`, `blockquote`, `details/summary`, `footer`).
- **CSS3** — estilos propios con variables personalizadas (*custom properties*), Flexbox, CSS Grid, degradados de texto, transiciones y *media queries*.
- **[Bootstrap 5.3.3](https://getbootstrap.com/)** — cargado por CDN; se usa para la cuadrícula y las tarjetas de la sección de precios.
- **[Google Fonts — Inter](https://fonts.google.com/specimen/Inter)** — tipografía principal (pesos 400, 500, 600 y 700).

No requiere Node.js, gestores de paquetes ni proceso de compilación.

---

## Estructura del proyecto

```
valhalla_landing_david_alvarez-/
├── index.html          # Página única con todas las secciones
├── README.md           # Documentación del proyecto
├── css/
│   └── styles.css      # Estilos personalizados (~725 líneas)
└── img/
    ├── nosotros.jpg    # Imagen de la sección "Nosotros"
    ├── amelia.jpeg     # Avatar testimonio – Amelia Ortiz
    ├── jacobo.jpeg     # Avatar testimonio – Jacobo Restrepo
    └── mariana.avif    # Avatar testimonio – Mariana Quintero
```

---

## Cómo ejecutarlo

No necesitas instalar nada.

**Opción 1 — Abrir directamente**
1. Descarga o clona el proyecto.
2. Haz doble clic en `index.html` para abrirlo en tu navegador.

**Opción 2 — Servidor local (recomendado)**

Con la extensión **Live Server** de VS Code, o con Python:

```bash
cd valhalla_landing_david_alvarez-
python3 -m http.server 8000
```

Luego visita [http://localhost:8000](http://localhost:8000).

> **Nota:** se necesita conexión a internet para cargar Bootstrap y la fuente Inter desde sus CDN.

---

## Sistema de diseño

El tema es **oscuro** con un acento verde lima. Todos los valores están centralizados en variables CSS dentro de `:root`, lo que permite cambiar la identidad visual editando un solo bloque.

### Paleta de colores

| Variable | Valor | Uso |
|---|---|---|
| `--color-bg` | `#0D121C` | Fondo general |
| `--color-surface` | `#1C2333` | Tarjetas, FAQ, formularios |
| `--color-footer` | `#1E293B` | Pie de página |
| `--color-accent` | `#D6F98A` | Botones, íconos, etiquetas y degradados |
| `--color-text` | `#FFFFFF` | Títulos y texto principal |
| `--color-muted` | `#8A93A6` | Párrafos secundarios |
| `--color-on-accent` | `#0D121C` | Texto sobre fondo lima |
| `--color-error` | `#FF6B6B` | Estado de error (definido para campos inválidos) |

### Tipografía

- Familia: **Inter**, con *fallback* a fuentes del sistema (`-apple-system`, `BlinkMacSystemFont`, `sans-serif`).
- Pesos definidos como variables: regular (400), medium (500), semibold (600) y bold (700).

### Bordes

- `--radius-pill: 999px` — botones, inputs y etiquetas.
- `--radius-card: 24px` — tarjetas grandes.

### Detalles visuales destacados

- Títulos con **degradado de texto** blanco → lima.
- Formularios en **cápsula** con borde que se ilumina al enfocar (`:focus-within`).
- Tarjetas de testimonios que **se elevan** y resaltan su borde al pasar el cursor.
- Acordeón de FAQ con indicador que **rota** al abrirse.
- Tarjeta del plan **Pro** destacada con borde y badge verdes.

---

## Diseño responsive

El diseño se adapta a distintos tamaños de pantalla mediante *media queries*:

| Breakpoint | Cambios |
|---|---|
| `≤ 900px` | Los testimonios pasan de 3 columnas a 1 columna. |
| `≤ 860px` | La sección de FAQ apila el acordeón y el formulario en vertical. |
| `≤ 768px` | *Nosotros* y *Servicios* pasan a una columna; el footer se centra y se apila. |

La sección de precios usa la cuadrícula de Bootstrap (`col-12 col-md-4`), así que las tarjetas se apilan automáticamente en móvil.

---

## Accesibilidad

El proyecto incluye varias buenas prácticas:

- Atributo `lang` en el documento y etiquetas `aria-label` en las navegaciones y la sección de testimonios.
- Texto alternativo (`alt`) descriptivo en todas las imágenes.
- Íconos decorativos marcados con `aria-hidden="true"`.
- Clase `.sr-only` para etiquetas visibles solo para lectores de pantalla.
- Estados `:focus-visible` en los enlaces de navegación.
- Uso de elementos nativos (`<details>`, `<summary>`, `<blockquote>`) que funcionan sin JavaScript.

---

## Limitaciones y mejoras futuras

Al ser una maqueta estática, algunas partes son todavía demostrativas:

- **Los formularios no envían datos.** El formulario del *hero* usa un `<label>` con aspecto de botón y el del boletín apunta a `action="#"`. Para hacerlos funcionales se requiere un backend o un servicio como Formspree, Netlify Forms o Mailchimp.
- **Falta validación visual de errores.** La variable `--color-error` está definida, pero aún no se aplica a ningún estado de campo inválido.
- **Los botones de los planes** (*Elegir Básico / Pro / Empresa*) llevan a la sección de preguntas frecuentes (`#faq`) en lugar de a un flujo de contratación.
- **Limpieza de código pendiente:** existe una etiqueta `</section>` sobrante en `index.html` (después de la sección de precios) y reglas duplicadas para `.navbar` en el CSS.
- **Metadatos SEO:** se podrían añadir `meta description`, Open Graph y un favicon.
- **Rendimiento:** optimizar las imágenes (por ejemplo, convertirlas a WebP/AVIF) y agregar `loading="lazy"`.
- **Idea de evolución:** agregar un menú hamburguesa en móvil, animaciones al hacer scroll y un modo claro.

---

## Autor

**David Álvarez** — © 2026 Valhalla. Todos los derechos reservados.
