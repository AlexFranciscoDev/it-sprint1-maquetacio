# Instrument — Landing page adaptable

Recreación de la antigua web de Instrument para el Sprint 1 de Frontend de IT Academy. El ejercicio parte de una referencia de escritorio y añade un formulario de contacto propio.

**Objetivo** · Adaptar el diseño a distintos anchos de pantalla, practicar HTML semántico y combinar CSS Grid y Flexbox para conservar el orden de lectura.

**Tecnologías** · HTML5, CSS, Git y GitHub. Las fuentes y los recursos gráficos se sirven en local. El proyecto funciona sin frameworks ni herramientas de compilación.

**Estado** · Maquetación implementada y navegación interna probada. Quedan ajustes de validación, accesibilidad y rendimiento.

## Referencia del diseño

[Instrument en Frontend Practice](https://www.frontendpractice.com/retired/instrument)

<img src="./docs/images/reference.png" alt="Diseño original de Instrument con fondo negro, titular blanco, bloques alternos de imagen y texto y galería de proyectos" width="440">

## Sistema de diseño

### Paleta de colores

![Paleta inicial de negro, blanco, azul y melocotón](./docs/images/palette.svg)

El fondo negro y el texto blanco dominan la página. Los dos grises completan la paleta inicial. El azul y el melocotón están definidos en `:root` y quedan reservados para futuros acentos.

| Color | Hexadecimal | Uso |
| --- | --- | --- |
| Negro | `#000000` | Fondo de página y texto de los botones blancos |
| Blanco | `#FFFFFF` | Texto principal y fondo de los botones |
| Azul | `#6C83FF` | Acento principal reservado |
| Melocotón | `#FFA98E` | Acento secundario reservado |
| Gris claro | `#BDBDBD` | Texto secundario y etiquetas del formulario |
| Gris oscuro | `#666666` | Bordes de los campos y estado de foco |

### Tipografía

**Inter** aproxima la tipografía de la referencia. **Oswald** da a la cabecera su aspecto condensado. Ambas se cargan como fuentes variables locales mediante `@font-face`.

| Elemento | Familia | Tamaño CSS | Peso |
| --- | --- | --- | ---: |
| Logotipo | Oswald | `20px` | 400 |
| Menú principal | Oswald | `clamp(0.875rem, 1.2vw, 1rem)` | 300 |
| Título principal · h1 | Inter | `clamp(3rem, 2rem + 6vw, 7rem)` | 700 |
| Título de sección · h2 | Inter | `clamp(1.75rem, 4vw, 3.5rem)` | 400 |
| Título de proyecto · h3 | Inter | `clamp(1.25rem, 2vw, 1.5rem)` | 500 |
| Texto general | Inter | `clamp(1rem, 1.7vw, 1.5rem)` | 400 |
| Texto pequeño | Inter | `clamp(0.875rem, 1.2vw, 1rem)` | 400 |
| Botones | Inter | `0.875rem` | 500 |

### Espaciados y puntos de ruptura

El contenedor tiene un máximo de `90rem`. Estas equivalencias en píxeles suponen una raíz de 16 px.

| Ancho de pantalla | Relleno por lado | Relleno vertical por extremo de sección |
| --- | ---: | ---: |
| Menos de 48rem | 20 px | 50 px |
| Desde 48rem | 30 px | 50 px |
| Desde 64rem | 45 px | 100 px |

## Maquetación

![Wireframe de la página con la distribución prevista de las secciones](./docs/images/wireframe.svg)

| Sección | HTML | Maquetación |
| --- | --- | --- |
| Cabecera | `header`, `nav`, `ul` | Flexbox y posición `sticky` |
| Build. Grow. Serve. | `section`, `h1` | Flexbox en columna y título fluido |
| Vídeo | `figure`, `iframe` | Proporción 16:9 |
| Misión | `section`, `h2` | Texto centrado con ancho limitado |
| Contenidos destacados | `section`, `article` | Áreas de Grid para alternar imagen y texto |
| Proyectos | `section`, `article`, `figure` | Grid con `auto-fit` y `minmax()` |
| Clientes | `section`, `img` | Flexbox para alinear los logotipos |
| Contacto | `section`, `form` | Grid para los campos y Flexbox para cada etiqueta y control |
| Pie de página | `footer`, `nav`, `ul` | Flexbox y Grid para los enlaces |

Hasta 756 px, los artículos destacados apilan la imagen y el texto. En pantallas más anchas, el segundo artículo invierte las áreas de Grid sin cambiar el orden del HTML. La cuadrícula de proyectos añade una segunda columna cuando hay espacio suficiente para las dos tarjetas.

### Navegación interna

| Enlace | Destino |
| --- | --- |
| Logotipo y Home | `#home` |
| What we do en los menús | `#services`, tercer artículo |
| Who we are | `#mission` |
| Being here | `#culture`, inicio de los artículos destacados |
| Work y botón What we do | `#projects`, presentación de proyectos |
| Our work | `#work`, cuadrícula de proyectos |
| Contact | `#contact` |

Los destinos de cultura y servicios son aproximaciones al contenido disponible. La regla `scroll-margin-top` deja espacio para la cabecera al saltar a una sección.

Quedan nueve enlaces con `href="#"` sin destino definitivo. Son Careers en ambos menús, Privacy, dos Learn More, Read more y tres redes sociales. Newsletter tampoco tiene una acción conectada.

## Formulario de contacto

![Boceto del formulario con nombre, apellido, correo electrónico y mensaje](./docs/images/contact-form.svg)

El formulario amplía la llamada a la acción original. En móvil, los campos se apilan en una columna. A partir de 756 px, nombre y apellido comparten fila. El correo y el mensaje siguen ocupando todo el ancho disponible.

Cada control tiene una etiqueta visible asociada mediante `for` e `id`. El nombre y el correo son obligatorios. El navegador comprueba el formato del correo mediante `type="email"`. Al entrar en un campo, `:focus-within` cambia el color de su etiqueta.

> **Utiliza datos ficticios.** El formulario es una demostración sin backend. El envío predeterminado puede incluir los campos en la URL.

## Estructura del proyecto

```text
.
├── index.html
├── README.md
├── docs/
│   └── images/          Referencia, paleta y bocetos
├── recommendations/    Guías de buenas prácticas y Git
└── src/
    ├── assets/
    │   ├── fonts/       Fuentes variables y licencias
    │   ├── icons/       Iconos SVG de redes sociales
    │   └── img/         Imágenes y logotipos WebP
    └── css/
        └── style.css    Estilos globales y componentes
```

El [HTML](./index.html) reúne las nueve secciones. La [hoja de estilos](./src/css/style.css) agrupa fuentes, variables, reset, estilos globales, utilidades y componentes.

### Instalación y ejecución local

Para obtener una copia del proyecto, clona el repositorio y entra en su directorio.

```bash
git clone https://github.com/AlexFranciscoDev/it-sprint1-maquetacio.git
cd it-sprint1-maquetacio
```

Con Python 3 instalado, inicia el servidor desde la raíz del repositorio.

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Abre [la página local](http://127.0.0.1:8000/) y detén el servidor con Ctrl+C. El proyecto funciona sin compilación. El [vídeo de YouTube](https://www.youtube.com/watch?v=l5zNnBYEmTo) requiere conexión.

## Validaciones y calidad

Pruebas realizadas el 21 de diciembre de 2026.

| Prueba | Resultado |
| --- | --- |
| [Validador CSS del W3C](https://jigsaw.w3.org/css-validator/) | Perfil CSS3 válido. 0 errores y 3 avisos sobre variables CSS. |
| [Validador HTML del W3C](https://validator.w3.org/nu/) | El servicio devolvió HTTP 503. Nu HTML Checker 26.12.17 en local detectó 1 error por `action=""` y 3 avisos por artículos sin encabezado. |
| Consola de Chromium | Sin excepciones de JavaScript. Petición a `/favicon.ico` con respuesta 404. |
| Adaptación al ancho | Sin desbordamiento horizontal en 320, 375, 390, 425, 755, 756, 757, 768, 795, 796, 1024, 1440 y 1920 px. |
| Navegación | 12 enlaces probados a 320, 375, 756, 768 y 1440 px. Los 60 saltos dejaron visible el destino bajo la cabecera. |

### Comparación con PerfectPixel

Al superponer la [referencia original](https://www.frontendpractice.com/fullsize/C2-instrument.png) a 1920 px, el vídeo comienza aproximadamente a 77 px del borde izquierdo en la referencia y a 285 px en la implementación. El contenedor centrado de 1440 px y sus 45 px de relleno explican el segundo valor. El vídeo también empieza unos 450 px más arriba. Conviene revisar primero el ancho del contenedor y después la separación vertical.

La versión del ejercicio incluye un formulario propio, utiliza otro vídeo y omite los trazos decorativos del título. Estas diferencias son intencionadas.

### Lighthouse

Medición local con Lighthouse 12.8.2 y Chrome 159 en modo sin interfaz. Las puntuaciones pueden variar entre ejecuciones.

| Perfil | Rendimiento | Accesibilidad | Buenas prácticas | SEO | FCP | LCP | CLS |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Móvil | 60 | 100 | 93 | 91 | 6,2 s | 8,3 s | 0,008 |
| Escritorio | 93 | 100 | 93 | 91 | 1,1 s | 1,4 s | 0,003 |

En móvil tarda en aparecer el primer contenido (FCP) y en mostrarse el elemento visible de mayor tamaño (LCP). Conviene revisar la carga de las fuentes y medir de nuevo con WOFF2. Lighthouse también señala la ausencia de descripción, el error de consola y un aviso de cookies de terceros.

### Lista de comprobación

- [x] Maquetar las nueve secciones y conectar los enlaces internos disponibles.
- [x] Comprobar la navegación y el diseño en distintos anchos de pantalla.
- [x] Validar el CSS con el W3C y revisar el HTML con Nu HTML Checker en local.
- [x] Comparar la página con PerfectPixel y ejecutar Lighthouse en móvil y escritorio.

- [ ] Omitir el atributo `action` vacío y evitar el envío de datos en la demostración. Revisar los encabezados de los tres artículos y repetir la validación HTML en línea.
- [ ] Mejorar el contraste de las etiquetas con foco. El gris `#666666` sobre negro alcanza aproximadamente 3,66 a 1.
- [ ] Revisar teclado, VoiceOver, zoom, movimiento reducido en la cabecera y subtítulos. La puntuación automática de accesibilidad cubre solo parte de estas comprobaciones.
- [ ] Volver a comprobar el recorte del reproductor en el simulador móvil de Chrome o Edge. No se reprodujo en las pruebas automatizadas.
- [ ] Confirmar los destinos pendientes, añadir favicon y descripción, repetir Lighthouse y exportar el PDF de entrega.

## Créditos y licencias

Diseño de Instrument a través de Frontend Practice. El wireframe y el boceto del formulario son ilustraciones de planificación. Revisar los permisos de las imágenes y marcas antes de publicar.

Licencias locales de [Inter](./src/assets/fonts/OFL.txt), [Oswald](./src/assets/fonts/Oswald-OFL.txt) y [Bootstrap Icons](./src/assets/icons/bootstrap-icons-LICENSE.txt).
