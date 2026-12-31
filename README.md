# Jubileo Financiero — Sitio web

Sitio web estático (HTML, CSS y JavaScript vanilla, sin frameworks ni build tools) para **Jubileo Financiero**, una práctica independiente de coaching financiero personal en español. Funciona en cualquier hosting estático: GitHub Pages, Hostinger, Netlify, etc.

## Estructura de archivos

```
/
├── index.html                  # Inicio: hero, Baby Steps, proceso, testimonios, CTA
├── servicios.html              # Servicios, precios y botones de Acuity
├── blog.html                   # Índice del blog
├── contacto.html               # Formulario (Formspree) + iframe de Acuity + datos
├── sobre-mi.html               # Historia y credenciales del coach
├── herramientas.html           # Índice de herramientas gratuitas
├── iglesias.html               # Los 7 Pasos de Bebé para Iglesias
├── aliados.html                # Red de profesionales aliados
├── privacidad.html             # Aviso de privacidad
├── gracias.html                # Página de gracias tras enviar el formulario
├── 404.html                    # Página de error personalizada
├── favicon.svg                 # Ícono del sitio
├── og-image.jpg                # Imagen para compartir en redes (1200×630)
├── sitemap.xml                 # Mapa del sitio para buscadores
├── robots.txt                  # Directivas para buscadores y asistentes de IA
├── llms.txt                    # Resumen del negocio en texto plano para asistentes de IA
├── blog/
│   ├── comportamiento-y-deudas.html
│   ├── presupuesto-base-cero.html
│   └── perspectiva-biblica-del-dinero.html
├── herramientas/
│   ├── diagnostico.html        # Quiz: ¿en qué Baby Step estás?
│   ├── reto-30-dias.html       # Tracker del reto sin gastos hormiga
│   ├── remesas.html            # Planificador de remesas inteligente
│   └── credito.html            # Guía: el crédito no mide tu éxito
├── css/styles.css              # Todos los estilos (paleta, componentes, responsive)
├── js/
│   ├── main.js                 # Menú hamburguesa, submenú "Recursos" y año del footer
│   ├── diagnostico.js          # Lógica del quiz de diagnóstico
│   ├── reto.js                 # Tracker de 30 días (guarda en localStorage)
│   ├── remesas.js              # Cálculos del planificador de remesas
│   ├── aliados-data.js         # DATOS de la red de aliados (edita aquí)
│   └── aliados.js              # Pinta las tarjetas de la red de aliados
└── README.md
```

## 1. Reemplazar los placeholders

Busca y reemplaza estos valores antes de publicar. Puedes usar la función "Buscar en archivos" de tu editor.

### Nombre del coach

Ya está configurado como **Iván García** en el descargo del footer de todas las páginas, en el titular de `sobre-mi.html` y en el autor de los artículos del blog. Si algún día necesitas cambiarlo, busca "Iván García" en todos los archivos HTML y reemplázalo.

### Precios (servicios.html)

Los precios viven en la sección `id="precios"` de `servicios.html`, uno por tarjeta, en las líneas con la clase `precio-tarjeta__monto` (Gratis, $199, $349, $499, $199, Cotización). Edita el monto directamente en el HTML de cada opción.

**Los precios también están escritos en otros dos lugares** que leen los buscadores y los asistentes de IA. Si cambias un precio, cámbialo en los tres para que no se contradigan:
- el bloque `<script type="application/ld+json">` de tipo `Service` al inicio de `servicios.html` (campos `price`),
- la sección "Precios" de `llms.txt`.

### Acuity Scheduling (ya configurado)

La cuenta es `owner=39977052` y los enlaces reales ya están conectados en el sitio:

| Botón / lugar | Tipo de cita | appointmentType |
|---|---|---|
| "Agenda tu consulta gratis" (tarjeta + CTA final de `servicios.html`, y resultado del quiz) | Consulta inicial | `96429754` |
| "Reservar sesión de arranque" | Sesión de arranque | `96427185` |
| "Reservar el Plan Jubileo" | Plan Jubileo | `96431144` |
| "Reservar acompañamiento" | Acompañamiento de 3 meses | `96431666` |
| "Reservar seguimiento" | Sesión de seguimiento | `96431733` |

El iframe de `contacto.html` (sección `#agendar`) usa el enlace general con los 5 tipos de cita.

Si algún día cambias un tipo de cita en Acuity y su ID cambia, busca el número viejo en los archivos HTML y reemplázalo. El botón "Solicitar cotización" de Talleres y grupos apunta al formulario de contacto y no usa Acuity.

**Importante:** para cobrar las 4 sesiones de pago hay que conectar Stripe, Square o PayPal dentro de Acuity (menú → Payments), y mantener la suscripción activa después de la prueba gratuita.

### Formspree (ya configurado)

El formulario de `contacto.html` envía a `https://formspree.io/f/mnjerbby`, que entrega los mensajes a `hola@jubileofinanciero.com`. El plan gratuito permite 50 mensajes al mes.

El primer envío requiere confirmar el formulario desde el correo que manda Formspree — haz una prueba tú mismo cuando el sitio esté publicado.

### Datos de contacto

Ya configurados en `contacto.html` y en el footer de todas las páginas:
- Correo: `hola@jubileofinanciero.com`.
- WhatsApp: `+1 (862) 273-2134` (con enlace directo a wa.me).
- Si cambias alguno, busca el valor actual en todos los archivos HTML y reemplázalo. El horario de atención se edita en `contacto.html`.

### Testimonios (index.html)

El testimonio de la sección "Familias que ya están saliendo de deudas" es real y se publica con permiso. La frase grande (`testimonio__destacado`) es una cita exacta del texto completo (`testimonio__cita`): si cambias uno, revisa el otro. Publica solo testimonios reales y con permiso de tus clientes.

### Open Graph / dominio

El dominio de ejemplo `https://www.jubileofinanciero.com` aparece en varios lugares. Reemplázalo con tu dominio real en:
- Las etiquetas `og:url` y `og:image` de cada página HTML.
- `sitemap.xml` (todas las URLs) y `robots.txt` (línea `Sitemap:`).
- Los bloques `<script type="application/ld+json">` de `index.html`, `servicios.html` y los artículos del blog.
- El campo oculto `_next` del formulario en `contacto.html` (redirige a `gracias.html` tras el envío; en el plan gratuito de Formspree este redirect puede no aplicarse y se usa su página de confirmación estándar).

### Página "Sobre mí" (sobre-mi.html)

La historia del coach y su foto (`img/foto-coach.jpg`) ya están integradas. Para editar la historia, modifica los tres párrafos dentro de `<article class="historia">` en `sobre-mi.html`. Para cambiar la foto, reemplaza `img/foto-coach.jpg` manteniendo el mismo nombre.

### Imagen para redes sociales (og-image.jpg)

Se incluye una imagen de marca de 1200×630 px que aparece al compartir el sitio por WhatsApp, Facebook, etc. Si quieres personalizarla (por ejemplo, con tu foto), reemplaza el archivo `og-image.jpg` manteniendo el mismo nombre y tamaño.

### Página 404

`404.html` usa rutas absolutas desde la raíz (`/css/styles.css`, `/`). Funciona tal cual en Hostinger, Netlify o GitHub Pages con dominio propio. Si publicas en GitHub Pages como sitio de proyecto (`usuario.github.io/nombre-repo/`), cambia los `/` iniciales por `/nombre-repo/` (hay un comentario en el archivo que lo indica).

### Red de profesionales aliados (aliados.html)

Los datos de la red viven en **`js/aliados-data.js`** — nunca en el HTML. Al inicio de ese archivo hay instrucciones completas en español. En resumen: busca la categoría, agrega un objeto con `nombre`, `especialidad`, `ciudad`, `idioma` y `contacto` dentro de su lista `profesionales`, y cambia el `estado` de `"en-formacion"` a `"activo"`. Mientras una categoría esté vacía, la página muestra el badge "Red en formación" automáticamente.

### Visibilidad en buscadores y asistentes de IA (ChatGPT, Claude, Perplexity)

El sitio ya incluye lo que necesitan para leerlo y citar bien sus datos:

- **`robots.txt`** permite de forma explícita a los rastreadores de IA (entre ellos `OAI-SearchBot`, el de la búsqueda de ChatGPT).
- **`llms.txt`** resume el negocio en texto plano: qué ofrece, precios, horario, contacto y páginas principales. Si cambias precios, horario, teléfono o servicios, actualízalo también ahí.
- **Datos estructurados Schema.org** (bloques `application/ld+json`): el negocio, el coach y el testimonio en `index.html`; servicios, precios y preguntas frecuentes en `servicios.html`; el perfil del coach en `sobre-mi.html`; el servicio para iglesias en `iglesias.html`; y cada artículo del blog.
- **Perfiles en otras plataformas:** cuando tengas perfil de Google Business, Facebook, Instagram, YouTube o LinkedIn, agrega sus direcciones en la lista `"sameAs": []` del bloque de `index.html`, por ejemplo `"sameAs": ["https://www.facebook.com/tu-pagina", "https://www.instagram.com/tu-usuario"]`.
- **Testimonios:** el testimonio de `index.html` también está copiado en el campo `review` del mismo bloque. Si lo editas o agregas otro, mantén los dos textos iguales. Marca solo testimonios reales y visibles en la página.
- **Horario:** si cambias el horario de `contacto.html`, cámbialo también en `openingHoursSpecification` (`index.html`) y en `llms.txt`.

## 2. Agregar artículos nuevos al blog

1. Duplica cualquier archivo de `/blog/` (por ejemplo `presupuesto-base-cero.html`) y renómbralo con un slug descriptivo: `blog/mi-nuevo-articulo.html`.
2. Edita en el nuevo archivo:
   - `<title>` y `<meta name="description">` (únicos por artículo),
   - las etiquetas Open Graph (`og:title`, `og:description`, `og:url`),
   - el bloque `<script type="application/ld+json">`: `headline`, `description`, `datePublished`, las dos apariciones de la dirección del artículo (`url` y `mainEntityOfPage`) y el último elemento de la lista `BreadcrumbList` (`name` e `item`),
   - el `<h1>`, la fecha (`<time datetime="AAAA-MM-DD">`) y el contenido dentro de `<article class="articulo">`.
3. Agrega el artículo en `blog.html`: copia un bloque `<article class="articulo-fila">...</article>` existente, pégalo de primero en la lista y actualiza título, enlace, fecha y extracto. El primero de la lista se muestra más grande automáticamente.
4. Agrega el artículo en `sitemap.xml` (con su fecha en `<lastmod>`) y en la sección "Artículos" de `llms.txt`.
5. Los artículos viven en `/blog/`, así que sus rutas internas usan `../` (por ejemplo `../css/styles.css`, `../index.html`). Si duplicas un artículo existente, esto ya queda correcto.

## 3. Publicar el sitio

### GitHub Pages

1. Sube el repositorio a GitHub.
2. En el repositorio: **Settings → Pages**.
3. En "Build and deployment", elige **Deploy from a branch**, selecciona la rama principal (`main`) y la carpeta `/ (root)`. Guarda.
4. En unos minutos el sitio estará en `https://TU_USUARIO.github.io/NOMBRE_DEL_REPO/`.
5. (Opcional) Dominio propio: agrega tu dominio en la misma pantalla y configura los DNS según la guía de GitHub Pages.

### Hostinger (o cualquier hosting con cPanel/FTP)

1. Entra al administrador de archivos o conéctate por FTP.
2. Sube **todo el contenido del proyecto** (manteniendo la estructura de carpetas) a la carpeta pública, normalmente `public_html/`.
3. Verifica que `index.html` quede directamente dentro de `public_html/`.
4. Listo: el sitio queda disponible en tu dominio.

### Netlify

1. Arrastra la carpeta del proyecto a [app.netlify.com/drop](https://app.netlify.com/drop), o conecta el repositorio de GitHub.
2. No hay paso de build: deja el comando de build vacío y el directorio de publicación en la raíz.

## Notas de diseño

- **Al cambiar CSS o JS:** los enlaces a `css/styles.css` y `js/*.js` llevan una versión (`?v=20261223`). Si editas esos archivos, cambia ese número en todos los HTML (buscar y reemplazar). Así los visitantes que ya entraron no ven la página nueva con los estilos viejos guardados en su teléfono.
- **Paleta:** negro carbón `#0C0F10`, gris claro `#EEEFF1`, blanco `#FFFFFF`, acento teal `#0FBFA6`. Para texto teal sobre fondo claro se usa `#0A6F60`, que sí tiene contraste suficiente. Definida como variables CSS al inicio de `css/styles.css` (`:root`) — cámbiala ahí si quieres ajustar la marca.
- **Tipografía:** Playfair Display (títulos y cifras) e Inter (cuerpo y UI), cargadas desde Google Fonts.
- **Tarjetas solo donde hacen falta:** la información se separa con líneas (`.puntos` / `.punto`); las tarjetas (`.tarjeta`) quedan para formularios, resultados y precios.
- **Header y footer:** se repiten en cada página HTML. Herramientas, Blog y Red de aliados viven en el submenú "Recursos". Si agregas una página, actualiza el menú en todos los archivos.
- **Responsive:** enfoque mobile-first con menú hamburguesa por debajo de 960px de ancho.
- **Sin imágenes de stock:** todo lo visual son fondos de color, gradientes sutiles e iconos SVG inline (con `aria-hidden` o textos alternativos según corresponda).
