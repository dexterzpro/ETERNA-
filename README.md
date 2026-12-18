# Eterna — Regalos que cuentan historias

Sitio web y aplicación frontend de **Eterna**, una plataforma digital de regalos personalizados para México y Latinoamérica. Permite combinar un mensaje propio, una canción romántica en español y un diseño elegante para crear una tarjeta de regalo con vista previa en tiempo real.

> Proyecto de portafolio desarrollado con React + Vite. Todo el código vive en este repositorio; no depende de un backend para funcionar.

---

## Descripción del proyecto

Eterna convierte un sentimiento en un objeto digital: el usuario escribe un mensaje para alguien especial, elige una ocasión (aniversario, cumpleaños, declaración, boda, reconciliación o momento especial), selecciona una canción de una curaduría latinoamericana y escoge uno de cuatro diseños de tarjeta. El resultado se ve al instante y puede copiarse, compartirse por WhatsApp o guardarse como PDF desde el navegador.

La identidad visual es editorial y contemporánea: paleta de crema, blanco cálido, rosa empolvado y negro cálido; tipografía **Fraunces** (display) + **Manrope** (texto); composiciones limpias, fotografías cálidas y microinteracciones discretas.

## Objetivo

- Demostrar un desarrollo frontend profesional completo: arquitectura por componentes, estado, persistencia local, validación de formularios, accesibilidad, SEO y rendimiento.
- Ofrecer una experiencia real y honesta: sin botones falsos, sin pagos simulados y sin prometer servicios que no existen.
- Servir como pieza destacada de portafolio y currículum.

## Características

- **Navegación fija** con enlace activo según la sección visible, CTA principal y menú móvil a pantalla completa (cierra con Escape, con clic en un enlace y bloquea el scroll de fondo).
- **Hero editorial** con imágenes, sellos gráficos, datos concretos del servicio y animación de entrada.
- **Experiencias:** 6 tarjetas fotográficas (Aniversarios, Cumpleaños, Declaraciones de amor, Bodas, Reconciliaciones, Momentos especiales). Cada tarjeta preselecciona su ocasión en el editor y lleva al usuario hasta él.
- **Curaduría musical:** 12 canciones románticas de artistas mexicanos y latinoamericanos, filtros por ocasión con contadores, portadas tipográficas propias, explicación del significado de cada canción y enlaces a Spotify y YouTube. Muestra 6 canciones y permite expandir a las 12.
- **Crea tu regalo:** editor interactivo con nombre, firma, ocasión, canción, mensaje (contador 0/400) y 4 diseños. Vista previa en vivo, validación con errores bajo cada campo, estado de carga al guardar, confirmación, autoguardado y restauración del borrador desde `localStorage`. Teclado navegable en el selector de diseño (flechas).
- **Acciones reales sobre la tarjeta:** copiar resumen al portapapeles (con fallback), abrir WhatsApp con el texto listo, e imprimir/guardar en PDF mostrando solo la tarjeta.
- **Cómo funciona:** proceso en 3 pasos con iconos y números editoriales.
- **Testimonios:** 3 tarjetas claramente marcadas como **contenido ficticio de demostración**, con aviso visible.
- **Preguntas frecuentes:** acordeón semántico con `<details>`/`<summary>`.
- **Contacto:** formulario con validación (nombre, correo con formato, motivo, mensaje), estados de carga/éxito/error y doble modo de envío: endpoint configurable por variable de entorno o `mailto:` como alternativa sin backend.
- **Footer** con CTA final, directorio de enlaces, contacto y créditos de fotografías.

## Tecnologías utilizadas

| Área | Herramienta |
|---|---|
| Librería UI | React 18 |
| Bundler / dev server | Vite 6 |
| Lenguaje | JavaScript (ES Modules / JSX) |
| Iconos | `lucide-react` |
| Estilos | CSS moderno con variables, Grid, Flexbox, `clamp()`, animaciones y `@media print` |
| Tipografía | Google Fonts: Fraunces + Manrope |
| Persistencia | `localStorage` (borrador del editor) |
| SEO | Meta tags, Open Graph, Twitter Card, JSON-LD, `robots.txt`, favicon SVG |
| Despliegue | Configuración lista para Netlify y Vercel |

No se añadieron librerías de estado, formularios, animación ni CSS. El bundle de producción ronda los **200 kB JS (62 kB gzip)** y **39 kB CSS (8,4 kB gzip)**.

## Estructura de carpetas

```text
Paginas anuncio/
├── public/
│   ├── favicon.svg
│   ├── og.jpg                  # Imagen para redes (1200 × 630)
│   ├── robots.txt
│   └── images/                 # Fotografías optimizadas (Unsplash)
├── src/
│   ├── components/
│   │   ├── Nav.jsx             # Navegación fija + menú móvil + scroll spy
│   │   ├── Hero.jsx
│   │   ├── Experiences.jsx
│   │   ├── MusicCuration.jsx   # Filtros + catálogo de canciones
│   │   ├── GiftEditor.jsx      # Formulario, validación, localStorage
│   │   ├── GiftPreview.jsx     # Tarjeta en vivo + copiar/WhatsApp/PDF
│   │   ├── HowItWorks.jsx
│   │   ├── Testimonials.jsx
│   │   ├── Faq.jsx
│   │   ├── Contact.jsx         # Formulario de contacto
│   │   ├── Footer.jsx
│   │   └── Reveal.jsx          # Aparición sutil al hacer scroll
│   ├── data/
│   │   ├── experiences.js      # Ocasiones y textos
│   │   ├── songs.js            # Canciones, significado, enlaces, filtros
│   │   └── content.js          # Pasos, testimonios, FAQ, diseños
│   ├── styles/
│   │   ├── tokens.css          # Variables, reset, base, utilidades
│   │   ├── layout.css          # Nav, hero, footer, reveal
│   │   └── components.css      # Botones, tarjetas, editor, preview, print
│   ├── App.jsx
│   └── main.jsx
├── .env.example
├── .gitignore
├── index.html                  # Metadatos SEO y fuentes
├── netlify.toml                # Build + headers de seguridad y caché
├── vercel.json                 # Build + headers
├── package.json
├── vite.config.js
└── README.md
```

## Instalación

Requisitos: **Node.js 20 o superior** y npm.

```bash
cd "Paginas anuncio"
npm install
```

## Comandos para ejecutar

```bash
npm run dev       # Servidor de desarrollo en http://localhost:5173
npm run build     # Compila la versión de producción en dist/
npm run preview   # Sirve la build en http://localhost:4173
```

## Proceso de compilación

`npm run build` ejecuta Vite y genera:

- `dist/index.html`
- `dist/assets/index-[hash].css`
- `dist/assets/index-[hash].js`
- Copia de `public/` (`images/`, `og.jpg`, `favicon.svg`, `robots.txt`)

La salida es estática y puede servirse desde cualquier CDN o hosting estático.

## Instrucciones para desplegar

### Netlify

Opción A — con Git: importa el repositorio en Netlify. El archivo `netlify.toml` ya define:

- Comando de build: `npm run build`
- Carpeta de publicación: `dist`
- Node 20
- Cabeceras de seguridad y caché de assets.

Opción B — manual:

```bash
npm run build
# Arrastra la carpeta dist/ a Netlify Drop o usa:
npx netlify deploy --prod --dir=dist
```

### Vercel

Opción A — con Git: importa el repositorio. `vercel.json` fija framework Vite, comando de build y carpeta de salida.

Opción B — CLI:

```bash
npm i -g vercel
vercel --prod
```

### Variables de entorno (opcional)

Copia `.env.example` a `.env` y define:

```bash
VITE_CONTACT_ENDPOINT=https://formspree.io/f/tu-id
```

- **Sin variable:** el formulario de contacto valida los datos y abre la app de correo del visitante con el mensaje redactado (`mailto:`). No muestra confirmación de envío porque el envío ocurre en el cliente de correo del usuario.
- **Con variable:** el formulario hace `POST` en JSON (`nombre`, `correo`, `motivo`, `mensaje`), muestra estado de carga y solo confirma cuando el servicio responde correctamente. Sirve con Formspree, Basin, Getform o cualquier endpoint que acepte JSON. **Ese servicio debe contratarse y configurarse aparte; no está incluido.**

## Funcionalidades implementadas (verificadas)

Se comprobó en un navegador real (Chrome headless con Puppeteer) contra la build de producción, con 38 verificaciones aprobadas:

- Carga de las 8 secciones, un solo `h1`, todas las imágenes cargan (con lazy loading) y tienen `alt`.
- Filtros de canciones: 6 visibles + botón para ver las 12; filtro “Bodas” devuelve 2 canciones correctas; enlaces de Spotify/YouTube válidos con `target="_blank"` y `rel="noopener noreferrer"`.
- Botón de Experiencias selecciona la ocasión en el editor.
- Editor: validación de campos vacíos, foco en el primer error, vista previa en vivo de nombre, mensaje, canción, ocasión y diseño, estado “Guardando…”, confirmación, persistencia en `localStorage` y restauración tras recargar con aviso “Borrador restaurado”.
- Copiar resumen funciona y el portapapeles contiene el texto; el botón de PDF llama a `window.print`.
- FAQ abre/cierra; formulario de contacto valida vacíos y formato de correo y muestra el estado correspondiente.
- Menú móvil abre, bloquea el scroll, actualiza `aria-expanded` y cierra al elegir un enlace.
- Sin scroll horizontal en 1440, 390 y 320 px.
- Primer Tab enfoca el enlace “Saltar al contenido”.
- Cero errores de consola y de JavaScript.

También se revisaron capturas de la página en escritorio (1440 × 900) y móvil (390 × 844), incluido el editor con datos y el menú móvil abierto.

## SEO, rendimiento y accesibilidad

- `lang="es-MX"`, título y meta descripción únicos, Open Graph, Twitter Card, JSON-LD (`WebSite`), favicon SVG, `theme-color` y `robots.txt`.
- HTML semántico: `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`, `details`, `figure`/`figcaption`.
- Imágenes locales con ancho/alto declarados, `loading="lazy"` y `decoding="async"`; imagen del hero con `fetchpriority="high"`.
- Navegación completa por teclado, foco visible, labels visibles y asociados, `aria-invalid` + `aria-describedby` en errores, `role="status"`/`aria-live` para confirmaciones, `aria-pressed` en filtros y `aria-checked` en el selector de diseño.
- Respeto a `prefers-reduced-motion` (desactiva animaciones y reveals).
- Estilos de impresión para generar un PDF limpio de solo la tarjeta.
- Cabeceras de seguridad (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`) en Netlify y Vercel.
- No se usa `dangerouslySetInnerHTML`; los enlaces externos usan `noopener noreferrer`.

## Limitaciones conocidas

- **No hay backend, base de datos ni cuentas de usuario.** El borrador vive solo en el `localStorage` del navegador de cada visitante.
- **No hay envío automático del regalo** por correo ni generación de ligas públicas para compartir. Compartir es manual: copiar resumen, WhatsApp o PDF.
- **No hay pagos ni suscripciones**, y no se simulan.
- **Correo de contacto de ejemplo:** `hola@eterna.example` (dominio reservado para ejemplos). Debe sustituirse por el correo y dominio reales; también falta definir el `<link rel="canonical">` y el sitemap cuando exista el dominio.
- **Formulario de contacto sin endpoint:** por defecto depende de `mailto:`; para recepción directa hay que configurar `VITE_CONTACT_ENDPOINT` con un servicio como Formspree.
- **Fotografías de demostración:** son de Unsplash y funcionan como sustituto temporal; conviene reemplazarlas por sesión propia de marca. No se usan carátulas oficiales; las portadas de canciones son composiciones tipográficas propias.
- **Enlaces de canciones:** abren una búsqueda en Spotify/YouTube para elegir la versión preferida, no una pista fija verificada (puede haber diferencias regionales de catálogo).
- **Testimonios ficticios:** identificados como tales en la interfaz.
- **Analítica y medición:** no incluidas.

## Descripción profesional para portafolio

> **Eterna — Regalos digitales que cuentan historias**
> Plataforma frontend para crear regalos digitales personalizados combinando mensaje, música y diseño. Desarrollada con React y Vite, incluye un editor con vista previa en tiempo real, validación de formularios, persistencia local del borrador, curaduría musical filtrable por ocasiones, exportación a PDF mediante estilos de impresión, menú móvil accesible, SEO completo y un sistema visual editorial propio (paleta crema–rosa empolvado–negro, tipografía Fraunces + Manrope). El proyecto prioriza la honestidad funcional: sin pagos ni cuentas simuladas, con una arquitectura clara por componentes y comprobada en navegador real.

## Descripción breve para el CV

> **Eterna (React + Vite):** sitio y editor interactivo de regalos digitales personalizados con vista previa en vivo, filtros de canciones por ocasión, persistencia en `localStorage`, exportación a PDF/WhatsApp, SEO/Open Graph, accesibilidad y diseño responsive. Build optimizada (~200 kB JS / 39 kB CSS) y pruebas funcionales en navegador real.

## Tecnologías y habilidades demostradas

- React (componentes, props, estado, `useState`, `useEffect`, `useMemo`, `useRef`, renderizado condicional y listas).
- Vite (configuración, dev server, build de producción, preview).
- JavaScript ES6+ (módulos, async/await, promesas, `try/catch`, validación).
- CSS moderno: variables, Grid, Flexbox, `clamp()`, animaciones, `@keyframes`, `@media print`, `prefers-reduced-motion`, `mask-image`.
- Diseño UI/UX editorial y sistemas de diseño (tokens, tipografía, jerarquía, microinteracciones).
- Persistencia en `localStorage` con carga segura (`try/catch`, validación de datos).
- Formularios controlados, validación al enviar y accesibilidad (`aria-*`, foco, teclado, roles).
- SEO técnico: metadatos, Open Graph, Twitter Card, JSON-LD, robots, semántica HTML.
- Rendimiento: lazy loading, tamaños declarados, bundle ligero.
- Seguridad frontend: `rel="noopener noreferrer"`, headers de seguridad, sin HTML crudo.
- QA: pruebas funcionales automatizadas en Chrome headless, revisión visual desktop/móvil y corrección de defectos.
- Despliegue estático en Netlify/Vercel con configuración reproducible.

## Mejoras futuras

1. Conectar un backend ligero (Supabase, Firebase o API propia) para crear regalos con URL única compartible y plantillas persistentes.
2. Envío del regalo por correo y/o WhatsApp con liga personal, cifrado y fecha de apertura.
3. Integración real con un servicio de formularios para el contacto (Formspree o similar) y correo de dominio propio.
4. Generación de imagen/PDF en servidor o con `html2canvas`/`@react-pdf/renderer` para descarga directa sin abrir la ventana de impresión.
5. Sesión de fotos y dirección de arte propias para reemplazar las imágenes de demostración.
6. Integración con Spotify o YouTube Music API para enlaces directos a pistas verificadas y previews de audio.
7. Cuentas opcionales, historial de regalos y colecciones guardadas.
8. Internacionalización (es-MX, es-CO, es-AR, en-US) y fechas regionales.
9. Pruebas automatizadas formales con Vitest + Testing Library y Playwright en CI.
10. Analítica ligera y medición de Core Web Vitals; auditoría Lighthouse en CI.
11. PWA instalable y modo sin conexión para el editor.
12. Panel para personalizar la galería de canciones y añadir música propia.

## Créditos y licencias

- Fotografías: **Unsplash** (licencia Unsplash), descargadas y servidas localmente como material de demostración. IDs de origen:
  - Bouquet: `photo-1487530811176-3780de880c2d`
  - Manos en corazón (hero y OG): `photo-1516589178581-6cd7833ae3b2`
  - Cena de aniversario: `photo-1414235077428-338989a2e8c0`
  - Celebración: `photo-1513151233558-d860c5398176`
  - Rosas: `photo-1518709779341-56cf4535e94b`
  - Boda: `photo-1511285560929-80b456fea0bc`
  - Regalo: `photo-1512909006721-3d6018887383`
  - Pareja con velas: `photo-1513279922550-250c2129b13a`
  - Carta a mano: `photo-1455390582262-044cdead277a`
- Iconos: **Lucide** (licencia ISC).
- Tipografías: **Fraunces** y **Manrope** vía Google Fonts (licencias SIL Open Font License).
- Marca, textos y diseño: proyecto **Eterna** de demostración.

---

Hecho con cuidado para México y Latinoamérica.
