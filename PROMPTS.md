# Prompts usados durante la maquetación

## Prompt: Crear un README.md

## Rol

Actúa como un desarrollador senior especializado en documentación técnica.

## Tarea

Revisa el proyecto adjunto y crea un archivo `README.md` en español, bien estructurado, entendible y que explique **qué es** y **qué hace** el proyecto. No inventes nada que no esté en el código.

## Contenido

1. Título y descripción corta
2. Tabla de contenidos
3. ¿Qué hace el proyecto?
4. Secciones o módulos
5. Tecnologías utilizadas
6. Estructura de carpetas
7. Cómo ejecutarlo
8. Limitaciones y mejoras futuras
9. Autor

## Formato

- Markdown limpio: encabezados, tablas y bloques de código.
- Tono profesional pero cercano, frases cortas.
- Entrégalo como archivo `.md` descargable.

## Prompt: alinear seccion

Alinea mi sección de "Nosotros" en dos columnas al mismo nivel usando Flexbox: el título, párrafo y botón a la izquierda y la imagen a la derecha, centrados verticalmente, manteniendo mis variables CSS de tema oscuro y haciéndolo responsive en móvil.


## Prompt: alinear comentarios

Organiza mis 3 testimonios en tarjetas iguales alineadas al mismo nivel usando CSS Grid, con estilo de sección de comentarios y un espacio circular (border-radius: 50%) listo para insertar el avatar de cada cliente, respetando mi paleta oscura y haciéndolo responsive.

## Prompt: FAQ + Formulario en cápsula

## Contexto

Tengo una sección `<section id="faq">` con la siguiente jerarquía:

```
section#faq
├── Columna izquierda
│   ├── Título
│   └── <details> × 3
│       ├── <summary>   (pregunta)
│       └── respuesta
└── Columna derecha (bloque de contacto)
    ├── Subtítulo: "¿Cómo podemos ayudarte?"
    ├── Párrafo
    └── Formulario de suscripción
        ├── <input type="email">
        └── <button>
```

## Tarea

Organízame el **HTML y CSS** en **dos columnas al mismo nivel superior** usando **Flexbox**.

## Requisitos

### Columna izquierda: preguntas frecuentes

- Los tres `<details>` con una **flecha personalizada** en cada `<summary>`.
- Ocultar el marcador por defecto del navegador.
- La flecha debe **girar 180°** al abrirse y mostrar la respuesta.

### Columna derecha: bloque de contacto

- Subtítulo, párrafo y formulario de suscripción por correo.
- El `<input>` y el `<button>` **unidos dentro de un contenedor redondeado tipo píldora**, con `border-radius: var(--radius-pill)`.

### Tema oscuro

Usar las variables ya definidas:

| Variable | Uso |
|---|---|
| `--color-surface` | Tarjetas y bloques |
| `--color-bg` | Fondo de la cápsula |
| `--color-text` | Títulos y texto principal |
| `--color-muted` | Párrafos secundarios |
| `--color-accent` | Flecha, botón y bordes activos |

### Responsive

- En pantallas móviles, las dos columnas pasan a **una sola columna** (apiladas).
