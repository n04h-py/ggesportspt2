# GG Esports - PEC 4 y PEC 5

Web de GG Esports, un local de gaming con reservas, torneos y comunidad. La PEC 4 es la maquetación en HTML y CSS a partir del diseño de Figma de la PEC 3, y la PEC 5 le añade interacción con JavaScript sobre el mismo proyecto.

- Web publicada: https://ggesportspt2.netlify.app

## Páginas

- `index.html`: portada con hero, problemas del jugador, beneficios, datos de la comunidad, testimonios y preguntas frecuentes.
- `reservas.html`: opciones de reserva, tarifas de cada servicio y formulario.
- `torneos.html`: próximos torneos, ranking e inscripción.
- `comunidad.html`: top de jugadores, MVP, mejores jugadas, retos y galería.
- `contacto.html`: formulario, pasos y vías de contacto.
- `login.html` y `registro.html`: formularios para iniciar sesión y crear una cuenta. Se llega desde dos botones de la cabecera (también dentro del menú móvil) y desde el footer.
- `aviso-legal.html`, `privacidad.html`, `cookies.html` y `terminos.html`: páginas legales enlazadas desde una columna "Legal" del footer.
- `jugadores/alexr.html`, `mako.html`, `naya.html`, `dariox.html` y `lunagg.html`: una página por cada jugador del top 5 del ranking, con el vídeo de su mejor jugada, sus datos y la lista del resto del top 5.

## Navegación

```mermaid
flowchart LR
  subgraph menu["Header y footer (en todas las páginas)"]
    M[Botones de cuenta y enlaces legales]
    I[index.html]
    R[reservas.html]
    T[torneos.html]
    C[comunidad.html]
    K[contacto.html]
  end

  I -->|Reservar ahora| R
  I -->|Ver torneos| T
  T -->|Inscribirme| T2[#inscripcion]
  C -->|Ver ranking / Mejores jugadas| C2[#ranking y #jugadas]
  C -->|Reservar ahora| R
  K -->|Enviar mensaje| K2[#formulario]
  K -->|Ir a reservas| R
  R -->|Tarjetas de opciones| R2[#ordenadores, #consolas, #salas...]
  M -->|Iniciar sesión| L[login.html]
  M -->|Registrarse| G[registro.html]
  L <-->|Enlace entre ambas| G
  M -->|Footer: Legal| Z[aviso-legal, privacidad, cookies y terminos]
  G -->|Casilla de aceptación| Z
  C -->|Nombre en el ranking o Ver jugada del MVP| J[jugadores/alexr.html y las otras 4]
  J -->|Ver ranking de mejores jugadas| C3[comunidad.html#jugadas]
  J -->|Volver al ranking| C4[comunidad.html#ranking]
  J -->|Lista del top 5| J
```

## Carpetas

```
index.html, reservas.html, torneos.html, comunidad.html, contacto.html
css/    variables.css, base.css, components.css, pages.css
js/     main.js (todo el JavaScript)
img/    logo (PNG y WebP), favicon, imagen para compartir (Open Graph) y un póster por cada vídeo
jugadores/  una página por jugador del top 5
login.html, registro.html y las 4 páginas legales, en la raíz junto al resto
video/  un vídeo por jugador (alexr.mp4, mako.mp4...), el de la tarjeta Bonus y los subtítulos
```

Los CSS se enlazan en este orden desde cada HTML: variables, base, componentes y páginas.

## Componentes que se repiten

- **Header y footer**, iguales en todas las páginas.
- **Botón** (`btn`, `btn--outline`).
- **Hero** (`hero`, `hero--photo`).
- **Tarjeta** (`card`) y **dato destacado** (`stat`).
- **Formulario** (`form`) en reservas, torneos y contacto.
- **Tabla** (`data-table`) para tarifas y rankings.

Uso BEM para los nombres de clase (`bloque__elemento--modificador`).

## PEC 5: interacciones con JavaScript

Todo el JavaScript está en `js/main.js`, enlazado con `<script src="js/main.js" defer>` en las 5 páginas. No hay ningún `onclick` ni atributos de eventos en el HTML: los eventos se añaden con `addEventListener`.

| Interacción | Páginas | Cómo funciona |
|---|---|---|
| Menú hamburguesa | Todas | En móvil, el botón abre y cierra el menú con una clase (`site-nav--open`) y actualiza `aria-expanded`. Se cierra con Escape, al cambiar de sección dentro de la misma página o al pasar a escritorio. |
| Acordeón de preguntas frecuentes | Inicio | Al pulsar una pregunta se abre su respuesta (`faq__item--open`) y se cierra la que estuviera abierta. Solo hay una abierta a la vez. |
| Filtro de torneos | Torneos | Los botones de juego leen su `data-filter` y ponen una clase en el contenedor de la lista (`tournament-list--valorant`, por ejemplo). Es el CSS el que oculta los torneos de los otros juegos. |
| Lightbox de la galería | Comunidad | Al pulsar una foto se abre a pantalla completa con su texto. Se navega con las flechas de pantalla o del teclado, y se cierra con la X, con Escape o pulsando fuera. |
| Reproductor de jugadas | Comunidad | Al pulsar una tarjeta de "Top 5 mejores jugadas" se abre una ventana con el vídeo de esa jugada, que empieza solo. Se cierra con la X, con Escape o pulsando fuera, y el vídeo se para. |
| Validación de formularios | Reservas, torneos, contacto, login y registro | Al enviar se comprueban los campos obligatorios, el email, el teléfono (9 números o más), la fecha (no puede ser pasada), el número de jugadores (de 1 a 20), la contraseña (mínimo 8 caracteres) y que las dos contraseñas coincidan. Los errores salen bajo cada campo y, si todo está bien, aparece un mensaje de confirmación y se vacía el formulario. |
| Cabecera con sombra y botón de subir | Todas | Con el evento `scroll` y `window.scrollY` la cabecera gana sombra y aparece un botón que lleva al inicio con `window.scrollTo`. |

### Flujo de la validación

```mermaid
flowchart TD
  A[El usuario pulsa Enviar] --> B[preventDefault: la página no se recarga]
  B --> C[Se recorre cada campo del formulario]
  C --> D{¿El campo es correcto?}
  D -- No --> E[Se muestra el error bajo el campo]
  D -- Sí --> F[Se limpia el error]
  E --> G{¿Hay algún error?}
  F --> G
  G -- Sí --> H[El foco va al primer campo con error]
  G -- No --> I[Mensaje de confirmación y se vacía el formulario]
```

### Bloques que quedaron pendientes en la PEC 4

- Menú móvil: terminado (ahora con JavaScript).
- Preguntas frecuentes: terminado como acordeón.
- Filtro de torneos: terminado.
- Galería: terminado con lightbox.
- Formularios: terminado con validación.
- Mejores jugadas: terminado con un reproductor. Cada tarjeta abre su vídeo en una ventana con JavaScript.
- Ranking: no lleva JavaScript, pero cada nombre enlaza a la página de ese jugador con el vídeo de su mejor jugada, y desde ahí un botón lleva al ranking de mejores jugadas. Los vídeos de `video/` son clips de ejemplo, hay que sustituirlos por los reales con el mismo nombre de archivo.

### Cómo está organizado el JavaScript

El archivo sigue siempre este orden: primero los elementos del DOM (se seleccionan una sola vez arriba del todo, con `getElementById` y `querySelectorAll`), después las variables, luego las funciones agrupadas por interacción y al final los eventos. Las páginas de jugador usan el mismo `main.js` (menú y botón de subir). Las funciones tienen nombres en español que dicen lo que hacen (`abrirMenu`, `alternarPregunta`, `filtrarTorneos`...).

## Optimización

- **Imágenes**: todas van dentro de `<picture>`. Las fotos y los logos tienen un `<source media="(min-width: 900px)">` para escritorio y una versión más pequeña para móvil. Los logos también tienen versión WebP, y las fotos de fondo de las portadas tienen tres tamaños (hasta 2000 px).
- **Carga**: las imágenes que no están en la primera pantalla llevan `loading="lazy"` y los scripts llevan `defer`. Las fotos se sirven desde `img/`, sin servidores externos.
- **Iconos**: ya no se usa una librería externa de iconos; son SVG propios con `<symbol>`.
- **Accesibilidad**: todos los enlaces y botones tienen `title`, los vídeos tienen pista de subtítulos (`video/subtitulos.vtt`) y todos los elementos interactivos tienen estilos `hover` y `active`.
- **Pantallas muy grandes**: como todas las medidas están en `rem`, a partir de 1920 px sube el tamaño base de la fuente y la web escala entera.

## Cuenta y páginas legales

- El login y el registro son una **simulación**: la validación funciona, pero no hay servidor, así que no se crea ninguna cuenta real ni se guarda ninguna contraseña.
- Los textos legales (aviso legal, privacidad, cookies y términos) son un **ejemplo preparado para el proyecto**, basado en la normativa española y europea (LSSI-CE, RGPD y LOPDGDD). Tienen un aviso visible en cada página. El CIF es un dato de ejemplo.
- La web no usa cookies propias, así que no hay banner de cookies. La política de cookies explica qué recursos de terceros se cargan (Netlify).
- La casilla de aceptación del registro enlaza a la política de privacidad y a los términos.

## Cambios respecto al diseño

- Los botones tienen el degradado más oscuro porque con el azul claro el texto blanco no se leía bien (poco contraste).
- Los textos azules sobre fondo claro también son más oscuros por lo mismo.
- Las tarjetas de reservas llevan a su sección, no todas a `#reserva`.
- El footer es más completo: navegación, cuenta, contacto y enlaces legales.
- El botón "Reservar" de la cabecera se sustituye por "Iniciar sesión" y "Registrarse"; "Reservar" sigue en el menú.
- El menú móvil pasa de un checkbox con CSS a un botón con JavaScript.
- Los formularios tienen `label` en cada campo, y he añadido fecha, jugadores, radio y checkbox donde tenía sentido.
- `contactos.html` pasa a llamarse `contacto.html`.

## Recursos

- Iconos propios en SVG, definidos una sola vez en cada página con `<symbol>` y usados con `<use>`.
- Fotos de [Unsplash](https://unsplash.com), guardadas en `img/`.
- Logo propio de GG Esports.

## CSS

- Todos los colores están como variables en `variables.css`.
- No uso `!important`.
- Las medidas están en `rem`, `%`, `vh` y `fr`; los `px` solo en los `@media` y en los bordes de 1px.
- Selectores de una sola clase para mantener la especificidad baja.
- Cosas vistas en clase que he usado: `::before` y `::after`, `::placeholder`, `background-blend-mode`, `object-fit`, `picture` con media query, `@keyframes`, selectores de atributo, `accent-color` y `cursor`.
