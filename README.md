# Instrument — Landing page adaptable y accesible

Recreación con HTML y CSS vanilla de la antigua landing page de Instrument, desarrollada para el Sprint 1 de la especialización Frontend de IT Academy. El proyecto amplía el diseño original con un formulario de contacto accesible.

**Estado:** En desarrollo — planificación del diseño. Las funcionalidades y comprobaciones descritas están previstas, no verificadas todavía.

## Objetivos

- Practicar CSS Grid para layouts complejos y Flexbox para alinear componentes.
- Aplicar un enfoque mobile-first, unidades relativas y tipografía fluida (`clamp()`).
- Utilizar HTML semántico, formularios accesibles, navegación por teclado y foco visible.
- Comparar la implementación con la referencia y validar HTML, accesibilidad y rendimiento.

## Referencia del diseño

[Frontend Practice — Instrument](https://www.frontendpractice.com/retired/instrument)

<img src="./docs/images/reference.png" alt="Landing original de Instrument con fondo negro, secciones alternadas de imágenes y texto, proyectos y llamada a contactar" width="440">

## Sistema de diseño

![Paleta de colores propuesta](./docs/images/palette.svg)

| Color | Valor | Uso |
| --- | --- | --- |
| Fondo | `#000000` | Fondo principal |
| Texto | `#FFFFFF` | Textos y botones principales |
| Azul | `#6C83FF` | Acento y foco |
| Melocotón | `#FFA98E` | Acento opcional |
| Gris claro | `#BDBDBD` | Texto secundario |
| Borde | `#666666` | Bordes propuestos del formulario |

El negro y el blanco se observan en la referencia. Los colores de acento proceden de la planificación y deben contrastarse con la paleta original. Los colores del formulario son propuestas propias.

### Tipografía

Se propone Inter como alternativa a la fuente sans-serif original, cuya familia exacta no se ha confirmado. Fuentes alternativas: Helvetica, Arial, sans-serif.

| Elemento | Móvil | Escritorio | Peso |
| --- | --- | --- | --- |
| H1 | 2.5rem | 7rem | 700 |
| H2 | 1.75rem | 3.5rem | 400 |
| H3 | 1.25rem | 1.5rem | 500 |
| Texto general | 1rem | 1.5rem | 400 |
| Texto pequeño | 0.875rem | 1rem | 400 |
| Botón | 0.875rem | 0.875rem | 500 |

### Espaciados y componentes

Escala propuesta: `0.5rem`, `1rem`, `1.5rem`, `2rem`, `3rem`, `4rem`, `6rem`, `8rem`, `12rem`.

- Ancho máximo del contenedor: `90rem`.
- Padding horizontal: `clamp(1.5rem, 4vw, 3.5rem)`.
- Separación entre secciones: `clamp(4rem, 10vw, 12rem)`.
- Botones redondeados e imágenes con esquinas rectas.
- Evitar sombras innecesarias.

Los valores se ajustarán tras comparar visualmente la implementación con la referencia.

## Planificación de la maquetación

![Wireframe reconstruido con los nueve bloques de la página](./docs/images/wireframe.svg)

| Sección | HTML semántico | Maquetación |
| --- | --- | --- |
| Cabecera | `header`, `nav` | Flexbox |
| Hero | `section`, `h1` | Flexbox |
| Vídeo | `section`, `video` | Relación de aspecto |
| Misión | `section`, `h2` | Contenido centrado |
| Contenidos destacados | `section`, `article` | Grid + Flexbox |
| Proyectos | `section`, `article` | Grid |
| Clientes | `section`, `ul`, `li` | Flexbox |
| Contacto | `section`, `form` | Grid + Flexbox |
| Pie de página | `footer`, `nav` | Grid + Flexbox |

Se comenzará con una columna en móvil y se añadirán columnas cuando el contenido disponga de espacio suficiente. Se conservará el orden lógico de lectura y navegación por teclado al alternar imágenes y textos.

## Formulario de contacto — ampliación propuesta

![Propuesta de formulario con nombre, apellidos, correo electrónico y mensaje](./docs/images/contact-form.svg)

La llamada a la acción original se convertirá en una sección de contacto con nombre, apellidos, correo electrónico y mensaje sobre el proyecto. Se utilizarán etiquetas asociadas, tipos de campo adecuados, autocompletado, validación nativa y foco visible. Los campos se apilarán en móvil. No se contempla un backend ni el envío real de mensajes para este ejercicio.

## Tecnologías

HTML5 · CSS3 (Grid, Flexbox, variables CSS, clamp) · Git · GitHub. Sin frameworks ni herramientas de compilación.

## Estructura propuesta del proyecto

```text
it-sprint1-maquetacio/
├── assets/
│   ├── images/
│   ├── icons/
│   └── fonts/
├── css/
│   └── styles.css
├── docs/
│   └── images/
├── index.html
└── README.md
```

## Puesta en marcha

```bash
git clone https://github.com/AlexFranciscoDev/it-sprint1-maquetacio.git
cd it-sprint1-maquetacio
git switch feature/vanilla-implementation
```

Abrir `index.html` en el navegador o utilizar un servidor de desarrollo local. La rama debe haberse subido a GitHub para poder seleccionarla desde un clon nuevo.

## Plan de desarrollo

- [x] Preparar el repositorio y crear la rama de trabajo.
- [x] Elegir la referencia y planificar el sistema de diseño.
- [ ] Confirmar el commit inicial de HTML y CSS.
- [ ] Recopilar recursos con licencia y configurar la tipografía.
- [ ] Implementar los design tokens y estilos globales.
- [ ] Implementar HTML semántico y CSS mobile-first.
- [ ] Adaptar la maquetación a pantallas más grandes.
- [ ] Implementar el formulario accesible.
- [ ] Validar, comparar y documentar los resultados.

## Checklist de accesibilidad y calidad

- [ ] Regiones semánticas, jerarquía lógica de encabezados y etiqueta del contenido principal según el enunciado.
- [ ] Textos alternativos adecuados y tratamiento correcto de imágenes decorativas.
- [ ] Etiquetas de formulario, navegación por teclado y foco visible.
- [ ] Contraste WCAG AA, incluidos controles y estados de foco.
- [ ] Zoom, redistribución del contenido y preferencias de movimiento reducido.
- [ ] Subtítulos si el vídeo incluye audio relevante.
- [ ] Pruebas manuales con VoiceOver y teclado.
- [ ] Validación HTML con W3C.
- [ ] Comprobaciones responsive con DevTools.
- [ ] Exportación a PDF y comparación visual con PerfectPixel.
- [ ] Auditoría Lighthouse y registro de resultados reales tras las pruebas.

## Flujo de trabajo con Git

Trabajar en `feature/vanilla-implementation` siguiendo Conventional Commits. Ejemplos:

```text
chore: initialize HTML and CSS structure
docs: document design system and layout plan
feat: implement semantic page structure
feat: implement responsive layout
feat: add accessible contact form
fix: improve accessibility and layout
```

## Créditos

Diseño original: Instrument, a través de Frontend Practice. Esta es una recreación educativa, no una web oficial de Instrument. La captura se ha facilitado como referencia del ejercicio; comprobar los permisos antes de publicarla o publicar recursos de terceros. El wireframe y el formulario son ilustraciones de planificación reconstruidas, no recursos originales de Instrument.
