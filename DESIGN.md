---
version: alpha
name: Favent-design-system
description: "Identidad D, «Favent depurado» (elegida por Rodrigo el 16 nov 2026): elegante, técnica y funcional, con muy pocos colores. Carbón (#0B0F17) y blanco: el inicio, la llamada final y el pie, oscuros; el resto de la web, claro como la app (#F6F6F3, tarjetas blancas, texto #1E2226). El rosa señal (#FF4F9A) va en toques: el punto del logotipo, repetido al final de cada titular, las etiquetas, la línea de los pasos y las marcas (en texto pequeño, #C2185B); en la app, solo en lo urgente. Funnel Display en titulares y texto, Geist Mono en datos, códigos, importes y estados, y la palabra «favent.» en Michroma. Sin rejilla de puntos, sin grano, sin vidrio, sin relieves y sin azul eléctrico en la web. Las pantallas de la app se dibujan en HTML con la misma paleta clara y siempre se marcan «Vista de ejemplo»."

colors:
  primary: "#FF4F9A"
  on-primary: "#0B0F17"
  primary-deep: "#C2185B"
  electric: "#4DA8FF"
  electric-soft: "#7CC4FF"
  electric-glow: "#D4ECFF"
  ink: "#E9EEF6"
  ink-muted: "#A7B1C2"
  ink-subtle: "#8592A6"
  ink-reveal-dim: "#66707F"
  canvas: "#0B0F17"
  canvas-deep: "#06080D"
  surface-1: "#121826"
  surface-2: "#172036"
  surface-active: "#263047"
  glass: "rgba(18,24,38,0.50)"
  glass-line: "rgba(255,255,255,0.09)"
  hairline: "#1C2333"
  hairline-strong: "#2A3346"
  field-border: "#5A657E"
  neu-shadow-low: "rgba(0,0,0,0.62)"
  neu-shadow-high: "rgba(255,255,255,0.04)"
  screen-canvas: "#F6F6F3"
  screen-surface: "#FFFFFF"
  screen-tint: "#EAF2F8"
  screen-ink: "#1E2226"
  screen-ink-muted: "#50565C"
  screen-ink-subtle: "#656B71"
  screen-hairline: "#E6E7E3"
  screen-accent: "#2B6CA8"
  screen-accent-deep: "#0B2A4A"
  semantic-error: "#FF8A9A"
  semantic-error-on-screen: "#A12A1F"

typography:
  display-xl:
    fontFamily: Funnel Display
    fontSize: clamp(42px, 7vw, 84px)
    fontWeight: 500
    lineHeight: 0.98
    letterSpacing: -0.04em
  display-lg:
    fontFamily: Funnel Display
    fontSize: clamp(32px, 4.5vw, 52px)
    fontWeight: 500
    lineHeight: 1.05
    letterSpacing: -0.035em
  statement:
    fontFamily: Funnel Display
    fontSize: clamp(28px, 4vw, 48px)
    fontWeight: 500
    lineHeight: 1.20
    letterSpacing: -0.03em
  headline:
    fontFamily: Funnel Display
    fontSize: clamp(24px, 3vw, 32px)
    fontWeight: 500
    lineHeight: 1.10
    letterSpacing: -0.025em
  card-title:
    fontFamily: Funnel Display
    fontSize: 22px
    fontWeight: 500
    lineHeight: 1.20
    letterSpacing: -0.02em
  subhead:
    fontFamily: Funnel Display
    fontSize: clamp(17px, 2vw, 20px)
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0
  body:
    fontFamily: Funnel Display
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0
  body-sm:
    fontFamily: Funnel Display
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0
  caption:
    fontFamily: Funnel Display
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.50
    letterSpacing: 0
  button:
    fontFamily: Funnel Display
    fontSize: 15px
    fontWeight: 600
    lineHeight: 1.20
    letterSpacing: 0
  eyebrow:
    fontFamily: Geist Mono
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.30
    letterSpacing: 0
  mono:
    fontFamily: Geist Mono
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.50
    letterSpacing: 0
  logo:
    fontFamily: Michroma
    fontSize: 19px
    fontWeight: 400
    lineHeight: 1.00
    letterSpacing: -0.02em

rounded:
  sm: 12px
  md: 16px
  lg: 20px
  xl: 28px
  xxl: 32px
  pill: 9999px

spacing:
  section: clamp(96px, 11vw, 168px)
  section-mobile: 80px
  gutter: 24px
  container: 1200px
  stack-lg: 56px
  stack-md: 24px
  stack-sm: 14px

components:
  button-primary:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.canvas}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 0 26px
    height: 52px
  button-secondary:
    backgroundColor: "{colors.screen-accent}"
    textColor: "#FFFFFF"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 0 20px
    height: 44px
  button-chip:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.mono}"
    rounded: "{rounded.pill}"
    padding: 0 12px
    height: 30px
  nav-bar-stuck:
    backgroundColor: "rgba(11,15,23,0.62)"
    textColor: "{colors.ink}"
    border: "1px {colors.glass-line} bottom"
    backdrop: blur(16px) saturate(140%)
  eyebrow:
    textColor: "{colors.ink-muted}"
    typography: "{typography.eyebrow}"
    marker: "7px square {colors.primary}"
  glass-card:
    backgroundColor: "{colors.glass}"
    border: "1px {colors.glass-line}"
    backdrop: blur(16px) saturate(140%)
    rounded: "{rounded.xl}"
    padding: 24px
  trust-panel:
    backgroundColor: "{colors.glass}"
    border: "1px {colors.glass-line}"
    rounded: "{rounded.lg}"
    padding: 20px
  neu-icon-tile:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.electric-soft}"
    rounded: "{rounded.sm}"
    size: 36px
    shadow: "4px 4px 10px {colors.neu-shadow-low}, -4px -4px 10px {colors.neu-shadow-high}"
  neu-field:
    backgroundColor: "{colors.canvas}"
    border: "1px {colors.field-border}"
    rounded: 32px
    padding: 6px
    shadow: "inset 4px 4px 12px {colors.neu-shadow-low}, inset -4px -4px 12px {colors.neu-shadow-high}"
  route-node:
    backgroundColor: "{colors.canvas}"
    border: "2px {colors.hairline-strong}"
    size: 16px
  route-node-done:
    backgroundColor: "{colors.primary}"
    border: "2px {colors.primary}"
  map-badge:
    backgroundColor: "#FFFFFF"
    textColor: "{colors.screen-ink-muted}"
    rounded: "{rounded.pill}"
    padding: 3px 10px
  screen-panel:
    backgroundColor: "{colors.screen-tint}"
    textColor: "{colors.screen-ink}"
    rounded: "{rounded.xxl}"
    padding: clamp(16px, 4vw, 40px)
  status-pill:
    backgroundColor: "transparent"
    border: "1px {colors.hairline-strong}"
    textColor: "{colors.electric-soft}"
    typography: "{typography.mono}"
    rounded: "{rounded.pill}"
    padding: 6px 12px
---

> Estructura basada en el `DESIGN.md` de Linear de [voltagent/awesome-design-md](https://github.com/voltagent/awesome-design-md) (licencia MIT). El contenido es propio de Favent. Este archivo es la fuente de verdad del diseño de la web: si el código y este documento no coinciden, se corrige uno de los dos en el mismo cambio.

## Overview

Favent es el canal de ventas profesional B2B entre empresas de servicios: quien recomienda clientes y quien presta el servicio pactan una comisión, el cliente paga una señal al reservar y la comisión se libera sola cuando se presta el servicio. El diseño tiene que transmitir eso: **un sistema técnico, fiable y serio**, no una campaña de marketing.

**Identidad E · «Favent nocturno»** (19 nov 2026, en la rama `oscuro-brillo`, pendiente de publicar). Rodrigo pasó tres referencias (easlo.co, dialedweb.com y wope.com) y eligió la dirección «oscura con brillo», la de Wope. Cambia solo la web pública, no la app, y manda sobre la identidad D donde se contradigan:

- **Toda la web en carbón** (`#0B0F17`): ya no hay secciones claras. Texto `#E9EEF6`, secundario `#A7B1C2`, terciario `#8592A6`. Las pantallas de ejemplo (`.mini`, el panel, el móvil) siguen claras: son «pantallas encendidas».
- **Resplandor rosa y azul** (rosa señal `#FF4F9A` y azul eléctrico `#4DA8FF`, que vuelve a la web solo como luz): un horizonte encendido detrás del panel del inicio (`.aura`, dos elipses: el brillo `.a1` y el «planeta» `.a2` con su filo claro), un brillo tenue arriba de cada bloque (`.nw-band`), en la frase grande y en la llamada final. Es la única excepción a «sin degradados de color visibles»: siempre como luz de fondo, nunca detrás de texto pequeño ni como relleno de botones.
- **Menú flotante en píldora** (`.topnav`): centrado, 1080 px como máximo, vidrio oscuro con desenfoque; en móvil, esquinas de 26 px.
- **Cabeceras de sección centradas**, con la etiqueta en píldora (`.nw-eb`, `.intro > .eyebrow`). La sección del cliente sigue alineada a la izquierda, junto al móvil.
- **Tarjetas en rejilla** (`.nw-feats`): dos arriba de ancho distinto (2fr/3fr; en «Si ofreces servicios», 3fr/2fr) y la tercera a todo el ancho con la pantalla a la derecha. Tarjetas `#0F141E` con borde `rgba(255,255,255,.08)` y una luz azul (o rosa, la segunda) desde arriba. En móvil, una columna.
- **Plan Pro**: borde y luz rosas. **Precios de los planes (1 dic 2026, Rodrigo):** precio de lanzamiento con el normal tachado: arriba «Precio de lanzamiento» en Geist Mono, mayúsculas y rosa claro (`.pr .launch`, `#FF8FBF`); el normal en Geist Mono gris y tachado (`.pr .was`, `#8592A6`) y el de lanzamiento en grande. **Botón de cada plan** (`.plan-cta`): con borde y sin relleno; se pone blanco solo al pasar el ratón por su tarjeta (o con el teclado), ninguno lo está de serie (antes el de Pro siempre). **Barra de secciones del móvil y la tableta** (`.mtab`): abajo, flotante (se probó arriba el 24 nov y Rodrigo prefirió abajo). Los enlaces a secciones se recolocan solos si al bajar se cargan imágenes que empujan el contenido. **Páginas por público** (`si-recomiendas.html`, `empresas-de-servicios.html` y en inglés `refer-clients.html`, `service-businesses.html`, 24 nov 2026): el idioma se cambia con un botón «EN / ES» en Geist Mono dentro del menú (`.lng`, con borde fino); bajo las tarjetas de «Lo que tienes», un **móvil que pasa de pantalla en pantalla** (`.ph`: marco negro de 280 px con esquinas de 46 px y resplandor detrás; las capturas se deslizan con el dedo o solas cada 2,8 s cuando se ve, se paran 8 s al tocar y no se mueven con `prefers-reduced-motion`; debajo, el nombre de la pantalla en Geist Mono con «· datos de ejemplo» y puntos, el actual en rosa y alargado). Quien recomienda ve lo que ve su cliente (`m1-catalogo`…`m6-confirmada`); quien ofrece servicios, su app (`ph-ofr-*.webp`, sacadas de la app con datos de ejemplo). Sin la captura grande ni «Por qué Favent»; el vídeo de cada página (`img/app/tour-rec-es.mp4` y `tour-ofr-es.mp4`, 720p, con su portada `.webp`) va debajo de los botones del inicio, en el mismo marco que las capturas (`.shot`, «Vista de ejemplo»), con controles, sin sonido al empezar y en bucle; se reproduce solo en cuanto asoma un 20 % y no con `prefers-reduced-motion`; mismas fuentes, colores y componentes que la portada (menú en píldora, cabeceras centradas con etiqueta, tarjetas en rejilla, pasos numerados en rosa, planes, preguntas en `<details>`, llamada final con resplandor y botón de WhatsApp), con su propio CSS dentro de cada página. **Panel «Solicitar acceso»** (`#rq-dlg`, 24 nov 2026): lo abren el botón de arriba, «Solicitar» de la barra del móvil y «Solicitar información» de Planes; es un `<dialog>` carbón `#0F141E` con borde suave, esquinas de 24 px y fondo oscurecido, título con punto rosa, «No pagas nada ahora…» en negrita clara (`.pf-now`) y las plazas de fundador que quedan en Geist Mono rosa claro `#FF8FBF` (`.pf-left`, las da la app; si no responde, no sale). El formulario de la llamada final se mueve dentro y vuelve al cerrar. **Botón de WhatsApp** (`.wa`): fijo abajo a la derecha, píldora carbón con el icono en verde WhatsApp `#25D366` y «Consultar por WhatsApp»; en móvil, solo el icono en un círculo de 52 px encima de la barra de secciones; se oculta con el panel abierto. **Formulario de solicitud** (`#acceso-final.rq`, llamada final, 24 nov 2026): tipo de empresa en píldoras (`.rq-pill`, la elegida con borde claro), campos en rejilla de dos columnas (una en móvil) con la etiqueta visible encima (`.rq-f`, 13 px `#A7B1C2`; «(opcional)» en `#8592A6`), campos carbón `#121826` con borde `#2A3346` y esquinas de 14 px, `color-scheme: dark` para los desplegables, casilla de consentimiento obligatoria y botón blanco a todo el ancho. **Precios en Planes** (24 nov 2026): aviso del precio fundador encima del selector (`.plan-founder`: caja carbón con borde y luz rosas suaves, etiqueta en Geist Mono rosa claro `#FF8FBF`, texto `#C5CCD6` y lo importante en negrita clara), el precio en cada tarjeta (`.pr`: cifra en Funnel Display 30 px y «al mes + IVA» en Geist Mono) y una nota debajo (`.plan-note`). **Planes** (24 nov 2026): selector en píldora `.plan-tabs` («Si ofreces servicios» · «Si recomiendas», botones con `aria-pressed`; el elegido en vidrio claro) y un juego de tres tarjetas por perfil (`.nw-plans[data-kind]`; sin JS se ven los dos). Cada tarjeta `.nw-plan` es una columna: nombre, lista, la línea de puesta en marcha y soporte `.ps` empujada abajo y el botón a la izquierda, a la misma altura en las tres. Retícula tenue detrás del titular del inicio (`.intro::before`). Foco de teclado en `#7CC4FF`.
- Los estilos están al final del `<style>` de `index.html`, bajo el comentario «Identidad E».
- **Limpieza (25 nov 2026, Rodrigo: «más sencilla, sin cambiar el estilo»).** Manda sobre lo de arriba donde se contradigan; estilos al final del `<style>`, bajo el comentario «Limpieza». **El resplandor queda solo en el inicio (`.aura`) y en la llamada final**: fuera la retícula del titular (`.intro::before`), el brillo de cada bloque (`.nw-band`, que conserva una línea fina `rgba(255,255,255,.08)`) y la luz de las tarjetas, los planes y el aviso del precio fundador, que pasan a ser lisos (`#0F141E`; Pro `#121826` con su borde rosa, sin sombra de color). **Menú**: la palabra «favent.», los enlaces, «Solicitar acceso», **WhatsApp** y el idioma con las dos banderitas, sin las letras «ES / EN» (la elegida entera, la otra al 40 %; en las páginas por público, la bandera del otro idioma); sin la etiqueta «B2B SERVICE» (sigue en el pie). **WhatsApp ya no flota**: es un círculo de 40 px dentro del menú (`.topnav .wa`; en las páginas por público, `.nav a.wa`, junto al botón), con el icono en verde `#25D366` y el nombre en `aria-label`. **Aviso de privacidad** (`.ck`): una sola línea en píldora abajo a la izquierda («Solo guardamos tu idioma. Sin cookies de publicidad ni de análisis.» + «Entendido»); en móvil y tableta, encima de la barra de secciones. **Aire entre secciones**: el mismo en todas, `clamp(64px, 7vw, 104px)` arriba y abajo (antes se sumaban dos márgenes de hasta 128 px).
- **Pantallas reales de la app** (19 nov 2026, a petición de Rodrigo): todas las imágenes de producto son capturas de la app real (de los vídeos del tour, `AppTour*ESP/EN.mp4`, con datos de ejemplo) y **siempre van dentro de un ordenador (`.mac`: pantalla con bisel y base) o de un iPhone (`.ip`: bisel, isla y barra de estado)**. Cada imagen existe en `img/app/es/` e `img/app/en/` y se muestra la del idioma (`.l-es` / `.l-en`). El inicio es un vídeo en bucle del tour (`img/app/tour-es.mp4` / `tour-en.mp4`) en un ordenador, con un iPhone al lado: al aparecer, el ordenador sube y se endereza y el iPhone entra desde la derecha (`.hero-dev.in`). «Para el cliente» (el iPhone con la reserva) se quitó el 24 nov 2026 por simplicidad, igual que «La forma profesional…» (`.nw-statement`), «El dinero, claro» (sus reglas de cancelación pasaron a Preguntas), las etiquetas «Vista de ejemplo» bajo las tarjetas (`.nw-ex`; queda la del panel de arriba) y el vídeo del pie. **Portada mínima (decisión de Rodrigo, 24 nov 2026):** inicio con panel, Cómo funciona, Si recomiendas, Si ofreces servicios, Planes, Preguntas y llamada final; nada que repita lo de otra sección. Todo queda quieto con `prefers-reduced-motion` o el botón de pausa. El panel dibujado antiguo (`#panel-scale`) sigue en el código, oculto, porque el script lo busca.
- **Ajustes del 19 nov 2026 (Rodrigo):** los cuatro pasos vuelven a las pantallas dibujadas (`.mini`), que explican el proceso con más claridad, con el título «Del acuerdo al cobro, en cuatro pasos». Las ventajas de cada perfil no van todas en ordenador: recortes de detalle de la app a tamaño legible (`.shot`, archivos `d-*.webp`) y un iPad (`.pad`) en la tarjeta ancha. El iPhone (`.ip`) es limpio: bisel fino y la pantalla real a sangre, **sin isla ni barra de estado dibujadas**. Los marcos se miden por su propio ancho (`container-type` y `cqw`), no por el del contenedor.
- **Vídeos de Rodrigo (19 nov 2026):** los verticales van siempre dentro de un iPhone (`.ip-vid`, 9:16) junto a la cabecera de «Si recomiendas» (`img/video/recomiendas.mp4`) y «Si ofreces servicios» (`servicios.mp4`), en silencio y con un botón para activar el sonido (`.vsnd`). Solo se reproducen a la vista y se paran con `prefers-reduced-motion` o el botón de pausa. «Tus comisiones, claras» enseña la pantalla de Informes entera (`d-informes`); «Entre colegas», una tarjeta con la conversación dibujada (sin pantalla de la app). Los pasos bajo el iPhone del cliente van en columna: el del momento se llena de rosa al ritmo del móvil y los ya hechos se quedan en rosa. Las cuatro pantallas de «Cómo funciona» tienen el mismo alto. Cada plan lleva un botón «Solicitar información» (`.plan-cta`, blanco en Pro) que baja al formulario del email, y la franja superior solo decía «Solicitar acceso» (quitada el 21 nov 2026: duplicaba el botón del menú).
- **Movimiento (19 nov 2026, referencia dialedweb.com):** pantalla de carga (`#pl`: aro rosa y azul que gira con «favent.»; se quita sola a los 4,5 s aunque falle el script); las cabeceras entran palabra a palabra con desenfoque (`.ww`, se trocea una copia y luego se devuelven los nodos originales para no romper el cambio de idioma); el texto de los botones rueda hacia arriba al pasar el ratón (`.rl`); los botones principales («Solicitar acceso», «Recomiendo clientes», el del formulario y el de Pro) llevan un círculo oscuro con flechas que se extiende hasta rellenar el botón (`.bk`); tarjetas, pantallas y vídeos entran al bajar (`.rv`) y las tarjetas se inclinan un poco con el ratón; aviso de privacidad abajo a la derecha (`.ck`, vidrio oscuro) que dice la verdad: solo se guarda el idioma, sin cookies de publicidad ni de análisis. Todo se desactiva con `prefers-reduced-motion`. El botón que se rellena (`.bk`) va solo en los dos «Solicitar acceso» (menú y formulario del final); los demás botones son los normales (con el texto que rueda). Los planes y los cuatro pasos de «Cómo funciona» crecen un poco al pasar el ratón. La pestaña del navegador dice solo «Favent». Los dos botones del inicio («Recomiendo clientes» y «Ofrezco servicios») son iguales y translúcidos: vidrio gris (fondo blanco al 6 %, borde al 16 %, texto `#E9EEF6`), no blancos (cambio del 21 nov 2026). El menú de arriba solo lleva «Si recomiendas», «Si ofreces servicios», «Planes» y «Solicitar acceso». Por ahora no hay «Crear cuenta»: el menú y la franja superior llevan a «Solicitar acceso» (formulario del final); «Entrar» se mantiene.
- **Movimiento entre botones (21 nov 2026, referencia de Rodrigo: vídeos de code.xr; sin colores nuevos ni desplegables):** en el menú, un resalte de vidrio (`.nl-hl`) se desliza de un enlace a otro al pasar el ratón o con el teclado, y el menú baja al terminar la carga (`navIn`). Los dos botones del inicio se quedan como estaban (blancos, con el texto que rueda): el círculo con flecha que se probó se quitó el mismo día a petición de Rodrigo. En móvil y tableta (hasta 1020 px, donde el menú no enseña los enlaces) hay una **barra de secciones flotante** abajo (`.mtab`: «Recomiendas», «Ofreces», «Planes»; vidrio oscuro, 46 px de alto): una pastilla blanca (`.mtab-t`) se desliza a la sección que se está viendo y la barra se aparta al llegar al formulario del final. Curva común `cubic-bezier(.2,.9,.2,1)`, 0,5 s. Todo quieto con `prefers-reduced-motion`.
- **Movimiento en la app (21 nov 2026, misma referencia; sin colores nuevos):** una pastilla (`.sl-pill`, `SlidePill.tsx`) se desliza de un botón a otro en el menú lateral (fondo `--c-tint`), en las pestañas del móvil (`--c-deep-bg`) y en los selectores `.ag-seg` (`--c-surface` con su sombra); 0,5 s con `cubic-bezier(.2,.9,.2,1)`, y al tocar va al momento. Los botones `.pn-btn` se levantan 1 px con sombra al pasar el ratón y se encogen a 0,97 al pulsar; no llevan brillo ni imagen de fondo. Al llegar una pantalla, el título sube 10 px y los bloques aparecen uno detrás de otro (solo opacidad, 60 ms entre cada uno; nunca `transform` en `.ap-section`). Todo quieto con `prefers-reduced-motion`.
- **Cristal y color en la app (21 nov 2026, referencia «Glassy Dashboard V24»; decisión de Rodrigo, que cambia «sin vidrio» y «iconos grises» en la app):** luz suave de fondo, fija (`.ap::before`: azul `--c-accent-bg` al 20 % arriba a la izquierda y abajo, rosa señal al 13 % a la derecha), y **vidrio** (62–80 % del color de superficie con desenfoque de 16–20 px) en el menú lateral, la barra de arriba, la barra del móvil y los recuadros de cifras (`.ap-kpi`); las demás tarjetas siguen blancas. **Iconos del menú lateral en un cuadradito de color** de 28 px con icono blanco (`.ap-ico`): azul `#2B6CA8` (Servicios, Buscar), rosa profundo `#C2185B` (Agenda, Connect Spot), verde `#2E7D5B` (Reservas, Empresas), violeta `#6B5BD2` (Colaboradores, Dinero), turquesa `#1F8A8A` (Mensajes, Mapa), azul noche `#0B2A4A` (Informes, Control), gris `#5B6B7F` el resto; sin naranja. Al pasar el ratón, el botón del menú se levanta 2 px con sombra. **En el móvil, las secciones van en una barra fija al pie** (`.ap-tabs`: icono de 22 px encima del nombre, 52 px de alto, la elegida con pastilla `--c-tint` y texto `--c-deep`); avisos, mensajes y Ajustes siguen arriba. **Saludo** (`.ap-hello`, 15 px) encima del título de la pantalla de entrada: «Buenos días, <empresa>. ¿Qué hay de nuevo hoy?» (Agenda) o «…¿Qué servicios buscamos hoy?» (Buscar servicios). En Informes, las cifras de arriba cuentan desde cero (1,1 s). La luz nunca va como `background-image` de `.ap` (la prueba de contraste se la saltaría).

**Identidad D · «Favent depurado»** (16 nov 2026). Se compararon cuatro direcciones (Grafito, Carta náutica, Instrumento y esta) y Rodrigo eligió la D: la identidad de antes, más adulta. Se queda lo reconocible (la palabra «favent.» en Michroma con el punto rosa, Funnel Display, Geist Mono) y se quita lo que la hacía ruidosa: la rejilla de puntos que respiraba, el grano, el vidrio esmerilado, los relieves neumórficos, el azul eléctrico y la alternancia de bloques oscuros y claros.

- **Dos fondos, nada más.** Oscuro `{colors.canvas}` (#0B0F17) solo en el inicio (titular y animación del panel), en la llamada final y en el pie. Todo lo demás, claro `{colors.screen-canvas}` (#F6F6F3) con tarjetas blancas y bordes `{colors.screen-hairline}`, igual que la app.
- **El rosa, en toques.** El punto del logotipo se repite al final de cada titular (`.dot-p`), en el cuadrado de las etiquetas de sección, en la línea de los pasos (el tramo recorrido), en las marcas de las listas y del plan Pro, en la línea de arriba del recorrido del dinero y en el círculo de las flechas al pasar el ratón. Nunca en párrafos ni como fondo. En texto pequeño, el rosa oscuro `#C2185B` (números de los pasos, signo de la pregunta abierta). En la app se reserva para lo urgente (reservas por aceptar, avisos).
- **Una franja oscura a mitad de página** (`.nw-statement`): «La forma profesional de gestionar tus comisiones.» en grande y, debajo, los dos perfiles con su flecha. Las cabeceras de los perfiles van en dos columnas (`.nw-head.split`) y el plan Pro, en carbón.
- **Azul solo dentro de las pantallas.** `screen-accent` (#2B6CA8) para botones y barras dentro de las pantallas dibujadas, como en la app. Nunca como color de la página.
- **Pantallas dibujadas.** Las secciones enseñan trozos de la app dibujados en HTML (tarjetas `.mini`, el móvil `.phone`), con datos de ejemplo coherentes entre sí (600 € de precio, 50 % de señal, 15 % de comisión → 308,25 € ahora con 8,25 € de gestión, 300 € en el lugar, 90 € y 210 € al repartir) y la etiqueta «Vista de ejemplo».
- **Texto corto, mucho aire.** Una idea por bloque: título, una línea y la pantalla.

## Colors

> Fuente: `index.html` (variables en `:root`, `.screen`, y los estilos de cada componente).

### Brand & Accent
- **Rosa señal** ({colors.primary}): solo el punto del logotipo y la palabra «businesses.» del titular del inicio, entera en rosa (24 nov 2026). En la web no se usa en nada más. En la app, solo en lo urgente (burbuja de reservas por aceptar, números de avisos).
- **Rosa profundo** ({colors.primary-deep}): solo dentro de pantallas antiguas de ejemplo; no se usa en lo nuevo.
- **Azul eléctrico** ({colors.electric} / {colors.electric-soft}): **retirado de la web** con la identidad D. En la app sigue solo como color de texto y enlaces en su modo oscuro (ver más abajo).
- **Secciones claras de la web** (`.nw`): fondo `#F6F6F3`, tarjetas `#FFFFFF`, bordes `#E6E7E3`, texto `#1E2226` / `#43494F` / `#50565C`, etiquetas en Geist Mono `#50565C`. Estados en cápsulas: verde suave `#E5F1EA` con `#1D5B3A` (confirmado, canjeado, liberado), gris `#EEEFEC` con `#43494F` (pendiente).

### Surface
- **Canvas** ({colors.canvas}): fondo de toda la página.
- **Canvas profundo** ({colors.canvas-deep}): barra superior y la tarjeta oscura «Quien recomienda».
- **Surface 1** ({colors.surface-1}): base de las tarjetas cuando no hay vidrio (y valor de `--card`).
- **Surface 2** ({colors.surface-2}): fondo de iconos y elementos levantados.
- **Surface active** ({colors.surface-active}): opción activa del selector de idioma.
- **Glass** ({colors.glass}) + **Glass line** ({colors.glass-line}): vidrio esmerilado y su borde.
- **Hairline** ({colors.hairline}) y **Hairline strong** ({colors.hairline-strong}): divisores y bordes de cápsulas.
- **Field border** ({colors.field-border}): borde de los campos de formulario; mantiene 3:1 con el lienzo (WCAG 1.4.11).

### Text
- **Ink** ({colors.ink}): titulares y texto principal.
- **Ink muted** ({colors.ink-muted}): texto secundario, entradillas, etiquetas.
- **Ink subtle** ({colors.ink-subtle}): metadatos, notas pequeñas, pasos pendientes (unos 6:1).
- **Ink reveal dim** ({colors.ink-reveal-dim}): palabras todavía no reveladas de la frase grande (unos 3,8:1; solo en texto grande).

### Screens (interfaces de ejemplo)
- `screen-canvas`, `screen-surface`, `screen-tint`: fondos claros de las pantallas.
- `screen-ink`, `screen-ink-muted`, `screen-ink-subtle`: texto dentro de las pantallas.
- `screen-accent` (#2B6CA8) y `screen-accent-deep` (#0B2A4A): acentos azules dentro de las pantallas (barras, estados, enlaces).
- En CSS, cualquier elemento con `.screen`, `.fx-win` o `#demo` recupera automáticamente estos valores a través de las variables.

### Modo oscuro de la app (panel de empresas)
El panel de la app (`app.favent.app`, repositorio `favent-app`) tiene tres modos que elige cada persona en Ajustes: **Claro** (por defecto, la paleta `screen-*`), **Oscuro** y **Automático** (sigue al dispositivo). Los colores van en variables `--c-*` de `src/app/panel.css`; el modo cambia con `data-theme` en `.ap`.
- Oscuro: lienzo de la marca. Fondo de tarjetas `#111723`, menú y bloques suaves `#0D121B`, líneas `#252D3B`, texto `#E9EEF6` ({colors.ink}), texto secundario `#C5CCD6` / `#9BA4B0`.
- Acentos en oscuro: el azul de texto y enlaces pasa a `#7CC4FF` ({colors.electric-soft}); los rellenos azules con texto blanco siguen en `#2B6CA8`; el rosa señal no cambia y el texto encima es siempre `#0B0F17`. Los rellenos fuertes (botón principal, chips activos) se invierten: fondo `#E9EEF6`, texto `#0B0F17`.
- Gráficos en oscuro: azul `#4DA8FF`, verde `#3DB884`, rosa `#FF4F9A`, azul claro `#A9D3F0`.
- Siempre claros, en los dos modos: los mapas de Mallorca (son «pantallas encendidas» dentro del panel), Catalog (el huésped), los emails, los QR y todo lo que se imprime.
- Contraste mínimo 4,5:1 también en oscuro (lo comprueba la prueba de punta a punta del panel).
- **Cambio suave entre modos** (22 nov 2026, `ThemeFade.tsx`): al guardar otro modo en Ajustes, o en «Automático» cuando el dispositivo pasa a claro u oscuro, los colores (fondos, textos, bordes, sombras) se funden en 0,55 s con la curva `--ease` en vez de saltar. Solo mientras dura el cambio (`html[data-theme-fade]`); con `prefers-reduced-motion`, al momento.

### Modo claro en capas de la app (27 nov 2026, Rodrigo; referencia: vídeo «Admin Dashboard V2» de code.xr)
En los dos modos del panel (primero solo en claro; el mismo día Rodrigo lo pidió también en oscuro). Tres capas, una sobre otra; los valores de abajo son los del modo claro:
- **Fondo con color** (`--g-bg`): de `#F2F5F9` a `#C8DBEC` en diagonal, con luz rosa señal al 24 % arriba a la derecha, azul `#2B6CA8` al 32 % abajo a la derecha y azul noche al 12 % abajo a la izquierda. Rodrigo lo pidió «un poco menos azul» que la primera prueba.
- **Lámina de cristal** (`.ap-content`): blanco al 56 %, filo blanco de 1 px, sombra larga azulada y esquinas de 28 px (22 px en el móvil), separada 16 px de los bordes (8 px en el móvil). Sin desenfoque: el fondo ya es suave.
- **Tarjetas translúcidas**: blanco al 64 % (bloques suaves al 42 %), líneas en azul noche al 12 %.
- Opacos, para leerse bien: cajones, menús, avisos, el chat, «Guardar» pegado abajo y los mapas.
- Dentro de la lámina, el gris pequeño pasa a `#565C62` y el azul de enlaces a `#245E94` (contraste 4,5:1 sobre el cristal).
- **En oscuro** («que parezca una capa sobre el fondo, algo más de color, sin pasarse»): fondo de `#0A0E16` a `#0F1B30` en diagonal, con rosa señal al 15 % arriba a la derecha, azul `#2B6CA8` al 34 % abajo a la derecha y azul eléctrico al 9 % arriba a la izquierda; lámina blanca al 4 % con filo blanco al 8 %; tarjetas `rgba(24,32,48,.62)` y líneas blancas al 9 %. Textos y enlaces no cambian.
- Código: final de `src/app/panel.css` en `favent-app`, variables `--g-*`.

### Semantic
- **Error** ({colors.semantic-error}): mensajes de error sobre el lienzo.
- **Error en pantalla** ({colors.semantic-error-on-screen}): mensajes de error dentro de una pantalla clara.
- No hay verde de éxito en el lienzo: la confirmación del formulario usa una cápsula `screen-tint`.

## Typography

### Font Family
- **Funnel Display** (400/500/600): titulares, texto y botones.
- **Geist Mono** (400/500): etiquetas de sección, códigos (FV-7K2Q), importes, estados, selector de idioma.
- **Michroma** (400, único grosor): solo la palabra «favent.» del logotipo.

### Hierarchy

| Token | Tamaño | Peso | Interlineado | Tracking | Uso |
|---|---|---|---|---|---|
| `display-xl` | clamp(42px, 7vw, 84px) | 500 | 0.98 | -0.04em | Titular del inicio |
| `display-lg` | clamp(32px, 4.5vw, 52px) | 500 | 1.05 | -0.035em | H2 de sección |
| `statement` | clamp(28px, 4vw, 48px) | 500 | 1.20 | -0.03em | Frase que se revela |
| `headline` | clamp(24px, 3vw, 32px) | 500 | 1.10 | -0.025em | H3 de bloque |
| `card-title` | 22px | 500 | 1.20 | -0.02em | Títulos de tarjeta |
| `subhead` | clamp(17px, 2vw, 20px) | 400 | 1.55 | 0 | Entradilla del inicio |
| `body` | 17px | 400 | 1.55 | 0 | Párrafos de sección |
| `body-sm` | 15px | 400 | 1.55 | 0 | Texto de tarjetas |
| `caption` | 13px | 400 | 1.50 | 0 | Notas bajo formularios |
| `button` | 15px | 600 | 1.20 | 0 | Botones |
| `eyebrow` | 13px | 500 (mono) | 1.30 | 0 | Etiquetas de sección |
| `mono` | 13px | 400 (mono) | 1.50 | 0 | Datos, códigos, estados |
| `logo` | 19px (14px en el pie) | 400 (Michroma) | 1.00 | -0.02em | Logotipo |

### Principles
- Titulares a 500, nunca a 700: el peso lo da el tamaño y el tracking negativo.
- Todo lo que es dato, código o estado va en Geist Mono. Nada de mono en párrafos.
- Las etiquetas de sección van en minúsculas (sentence case), con el cuadrado rosa delante. Nunca en mayúsculas.
- Interlineado de 1,55 en texto largo; líneas de menos de 80 caracteres (`max-width` de 520–760 px).
- Un solo énfasis de color por titular, y solo en el del inicio («businesses.» en rosa).

### Note on Font Substitutes
Las tres familias (Funnel Display, Geist Mono y Michroma) son libres (SIL OFL) y van **dentro de la web** (`fonts/`, variables, solo alfabeto latino), sin Google Fonts: menos conexiones y la página pinta antes. Son los mismos archivos que usa la app (`src/fonts` en `favent-app`). Si alguna no carga, el CSS cae en `sans-serif` y `monospace`. No sustituir por Inter, IBM Plex, Geist ni Plus Jakarta Sans, ni el logotipo por Newsreader o Funnel Display: ya se probaron y se descartaron.

## Layout

### Spacing System
- Separación entre secciones: `{spacing.section}` (de 96 a 168 px según el ancho), 80 px en móvil (`--sp`).
- Dentro de una sección: 56 px entre bloques grandes, 20–24 px entre título y contenido, 14 px entre etiqueta y título.
- Tarjetas: 20–28 px de relleno interior.

### Grid & Container
- Contenedor de 1200 px con 24 px de margen lateral; el panel inicial se reduce a 12 px de margen en móvil.
- Rejillas con `auto-fit` y `minmax()`: tarjetas de 200–300 px, tres tarjetas de perfil en 3 columnas iguales (1 por debajo de 720 px), pasos del recorrido en 4 columnas (vertical por debajo de 860 px).

### Whitespace Philosophy
Minimalista: mucho aire entre secciones y pocas cajas. Un bloque tiene que justificar su borde: si basta con el espacio, no se dibuja contorno.

## Elevation & Depth

| Nivel | Tratamiento | Uso |
|---|---|---|
| 0 (lienzo) | Plano: `{colors.canvas}` en inicio, llamada final y pie; `#F6F6F3` en el resto. Sin textura ni grano | Fondo, titulares, texto suelto |
| 1 (tarjeta) | `#FFFFFF`, borde 1 px `#E6E7E3`, radio 20 px, sin sombra | Ventajas, planes, recorrido del dinero |
| 2 (pantalla dibujada) | `.mini`: blanca, borde `#E6E7E3`, radio 14 px, sombra 0 10px 30px rgba(30,34,38,.06) | Trozos de la app en cada paso |
| 3 (panel animado del inicio) | Panel claro `screen-*` con sombra larga | La animación del principio |
| Menú fijo | Fondo `{colors.canvas}` sólido al bajar (sin vidrio) | Barra de arriba |
| Foco | Contorno de 2 px `#2B6CA8` con 2 px de separación | Botones, enlaces y campos con `:focus-visible` |

### Decorative Depth
- **Ninguna** con la identidad D: se quitaron la rejilla de puntos que respiraba (`#net`, oculta), el grano de toda la página, el vidrio esmerilado y los relieves. El carácter lo dan la tipografía, el aire y las pantallas dibujadas.
- **No usar** degradados de color visibles como fondo ni brillos de neón alrededor del texto, salvo el resplandor de la identidad E (ver Overview).

## Shapes

### Border Radius Scale

| Token | Valor | Uso |
|---|---|---|
| `sm` | 12px | Iconos de confianza, pasos del recorrido |
| `md` | 16px | Filas y tarjetas pequeñas dentro de pantallas |
| `lg` | 20px | Panel de confianza, detalle del recorrido, tarjetas pequeñas |
| `xl` | 28px | Tarjetas de perfil, tarjetas de reputación |
| `xxl` | 32px | Paneles de pantalla (interfaces de ejemplo, bloque de acceso) |
| `pill` | 9999px | Botones, cápsulas, campo de email, selector de idioma |

### Photography & Illustration Geometry
- Fotos solo en las tres tarjetas de perfil («Si recomiendas clientes», «Si ofreces servicios» y «Entre colegas»; `img/recomiendas.jpg`, `img/ofreces.jpg`, `img/colegas.jpg`), recortadas con `object-fit: cover` a 320 px de alto en la parte superior de una tarjeta `xl`. Las tres tarjetas son simétricas: foto, título, texto y botón alineado abajo.
- Las fotos y logotipos son marcadores: sustituirlos solo con material real y con permiso.
- Iconos de trazo de 1,8 px, en línea, dentro de una baldosa neumórfica de 36 px.

## Components

> **Identidad D (nov 2026).** La web nueva usa estos componentes (estilos `.nw*` al final del `<style>` de `index.html`): `nw-steps` (cuatro pasos, cada uno con su pantalla `.mini`), `nw-feats` / `nw-feat` (tres ventajas por perfil), `.phone` (el móvil del cliente), `nw-flow` + `nw-rules` (el dinero), `nw-plans` (planes sin precio), `nw-faq` (preguntas con `<details>`) y `nw-final` (llamada final oscura con «Crear cuenta» y el email). Los botones del inicio son `.hero-cta` (claro relleno y fantasma). Lo descrito más abajo como Route, Statement, Map, confianza y equipos es de la identidad anterior: sigue en el código, oculto dentro de `#legacy` porque el código de la animación del inicio lo busca, y no se usa.

### Buttons
**`button-primary`**: cápsula clara sobre el lienzo («Solicitar acceso»). Fondo `{colors.ink}`, texto `{colors.canvas}`, 52 px de alto en formularios y 40 px en el menú.

**`button-secondary`**: cápsula azul `{colors.screen-accent}` con texto blanco («Ofrezco servicios»). 44 px.

**`button-chip`**: cápsula pequeña en mono con relieve. 30 px.

**Fondo del inicio: líneas en ondas** (`#lw`, 26 nov 2026, Rodrigo): el componente LineWaves de React Bits (MIT), pasado a JavaScript sin React porque la web no lleva build. WebGL2 detrás del texto del inicio; líneas finas en rosa señal `#FF4F9A`, blanco roto `#E9ECF2` y azul grisáceo `#8FA6D9`, opacidad 0,55, giradas −33°. Todas las líneas encendidas (la franja de luz que recorre es suave, `highlight` 0,45: con 1 la mitad izquierda quedaba apagada), ondas amplias y a ritmo tranquilo (velocidad 0,3, curvatura 1,15; con 0,5 y 1,45 se movían demasiado, Rodrigo). La capa `.lw` no lleva la animación de entrada del inicio (`.cine .intro > *`): esa animación le quitaba el centrado y la dejaba media pantalla a la derecha. Llegan hasta los bordes de la pantalla (sin desvanecerse a los lados, Rodrigo). Se apagan en el centro (máscara radial) para que el titular y el párrafo se lean, y se funden abajo hacia el panel. La separación entre líneas es la misma en cualquier alto (una cada ~11,5 px). **En el móvil** (≤ 640 px; Rodrigo: «me agobia»): solo arriba, detrás del menú y la etiqueta, desvaneciéndose antes del titular, más tenues (0,4) y más lentas. Reaccionan al ratón (se separan e iluminan) y un clic lanza una onda. Sin WebGL2 no se dibuja nada. Se para con `motion-btn`, fuera de pantalla y con la pestaña oculta; con `prefers-reduced-motion`, quietas.

**`motion-btn`**: círculo de 36 px con relieve, abajo a la derecha del inicio, **solo con el icono** de pausa o reproducir. Pausa a la vez la rejilla y el panel de ejemplo. Es un botón conmutado: etiqueta fija «Pausar animaciones» (`aria-label`, traducida) y estado en `aria-pressed`. Oculto con movimiento reducido.

Todos los botones: verbo al principio, 1–3 palabras, `transform: scale(.97)` al pulsar.

### Logo
- **Monograma «fv»** en negativo: trazo `{colors.ink}` y punto interior `{colors.primary}`, fondo transparente (`img/logo-mark-neg.png`, 194 × 128 px, generado a partir del original `img/logo-mark.png`). Es el símbolo de la marca: se usa como icono de la pestaña, de la app y en la imagen social, pero **no** va pegado a la palabra en la cabecera ni en el pie.
- **Palabra** «favent.» en Michroma con el punto final rosa (`.logo` + `.logo-cur`, en HTML/CSS).
- **Iconos** (`img/icon-192.png`, `img/icon-512.png`, `img/apple-touch-icon.png`): el monograma «fv» en negativo al 70 % del ancho sobre `{colors.canvas}`; esquinas redondeadas y transparencia, salvo el de Apple, que es cuadrado y opaco.
- **Favicon** (`img/favicon-32.png` y `favicon.ico` con 16, 32 y 48 px): el monograma al 90 % del ancho con el punto rosa agrandado para que se vea en la pestaña.
- Los enlaces a iconos e imagen social llevan `?v=N` para que navegadores y redes descarguen la versión nueva; súbelo cada vez que cambien los archivos.
- **Imagen social** (`img/og-image.png`): monograma, palabra, «B2B SERVICE», el lema «Connecting businesses.» (punto rosa) y los 4 pasos del recorrido unidos por la curva rosa, sobre el lienzo carbón con el resplandor rosa y azul abajo a la derecha (Funnel Display; sin rejilla de puntos).

### Navigation
- Barra superior en `{colors.canvas-deep}` con un enlace a «Solicita acceso».
- Menú fijo (`.topnav`, sticky): transparente arriba; en cuanto la página se desplaza (`.stuck`) toma el fondo oscuro sólido. Enlaces a las secciones (se ocultan por debajo de 1020 px), «Entrar» y el botón «Crear cuenta» (`app.favent.app/registro`).
- Selector de idioma ES/EN con relieve hundido; la opción activa en `{colors.surface-active}`.
- El menú no tiene enlaces a secciones: solo el logotipo, el botón «Solicitar acceso» y el selector de idioma. Por debajo de 640 px también se oculta el botón.

### Eyebrow
Etiqueta de sección en `{typography.eyebrow}` con un cuadrado rosa de 7 px delante (`.eyebrow::before`). Se «descifra» una vez al aparecer (0,65 s, caracteres aleatorios que se resuelven en el texto).

### Cards & Containers
- **`glass-card`**: las tres tarjetas de perfil, tarjetas de reputación y funciones de equipo. Se inclinan hasta 5° hacia el ratón.
- **`trust-panel`**: las cinco señales de confianza en un solo panel de vidrio con divisores; en móvil, filas con el icono a la izquierda.
- **`screen-panel`**: contenedor claro de las interfaces de ejemplo, con la etiqueta «Vista de ejemplo».

### Inputs & Forms
- **`neu-field`**: el formulario del inicio es una cápsula hundida con borde `{colors.field-border}`; el campo va transparente dentro y el botón, a la derecha (debajo en móvil). En móvil (≤ 640 px) el campo y el botón van separados: el campo es su propia cápsula hundida y el botón queda debajo.
- El formulario del bloque final vive en una pantalla clara: campo blanco y botón grafito.
- Error en `{colors.semantic-error}` (o `semantic-error-on-screen` dentro de pantallas), con `role="alert"`.
- Nota de privacidad bajo cada formulario en `{typography.caption}`.

### Pantallas de carga (app y Catalog)
- **`sk`** (esqueleto): mientras llega una página, bloques `#E9EAE6` con la forma de lo que va a salir (título, recuadros de cifras, lista; en Catalog, cabecera, categorías y tarjetas). Radios de la escala (`r-sm` para líneas, `r-lg` para tarjetas `sk-card` blancas con borde `hairline`).
- Sin degradados ni brillos que barren: solo un parpadeo suave de opacidad (1 → 0,55, 1,4 s). Quieto con `prefers-reduced-motion`.
- En el panel el menú no se mueve: el esqueleto ocupa solo el contenido, con los mismos márgenes que las páginas (`ap-bar` y `ap-section`).
- Accesible: `role="status"` con el texto «Cargando…» para lectores de pantalla; los bloques van ocultos (`aria-hidden`).
- Código: `src/components/Skeleton.tsx`, estilos `.sk*` en `src/app/globals.css`, pantallas en `loading.tsx` (favent-app).

### Route (Así se mueve una reserva)
Cuatro pasos (Acuerdo, Reserva y señal, Canje, Liberación; antes eran seis, se fusionaron reserva, señal y confirmación) unidos por una **curva suave** (SVG, curvas de Bézier): los pasos se alternan a dos alturas (en móvil, a dos sangrías) y la curva ondula de uno a otro. La parte recorrida se rellena en rosa y en su punta va un punto rosa luminoso con halo. Los puntos completados (`route-node-done`) en rosa con halo; los pendientes con relieve y borde `{colors.hairline-strong}`. La curva se calcula en JS a partir de la posición real de los puntos (`routeLayout`). Sin quiebros de circuito. Debajo, el detalle del paso activo en un panel de vidrio con una `status-pill`.

### Statement (texto que se revela)
Frase en `{typography.statement}`: las palabras pasan de `{colors.ink-reveal-dim}` a `{colors.ink}` con el scroll. El texto real vive en un elemento solo para lectores de pantalla y se traduce como el resto.

### Map (mapa de servicios)
**Las secciones «Confianza» (`#confianza`, ranking de fiabilidad) y «Para equipos» (`#equipos`) están ocultas** (`hidden`) mientras se replantean. Para recuperarlas, quitar `hidden`.

**La sección del panel interactivo (`#app`, «La forma profesional de gestionar tus comisiones», con los perfiles «Si recomiendas» / «Si ofreces servicios») está oculta** (`hidden`): la web ya no explica las pantallas de cada perfil. No se borra porque el JavaScript la sigue usando; para recuperarla, quitar `hidden` y volver a alternar confianza (oscura) y equipos (clara).

**La sección «Mapa de servicios» está oculta** (`hidden`): el mapa solo se ve dentro del panel interactivo, en la vista «Buscar servicios». No se borra porque esa vista reutiliza lo que pinta la sección (`fxMap()` toma sus puntos, categorías y lista) y comparte su estado.

**Panel interactivo: dos paneles, uno debajo del otro.** Ya no hay selector de perfil: la sección muestra primero el panel «Si recomiendas clientes» (Hotel Miramar) y debajo, separado por una línea (`.fx-panel + .fx-panel`: borde `#DCDDD8` y 64 px de aire), el panel «Si ofreces servicios» (Velas del Norte). Cada uno (`.fx-panel`) empieza con su presentación (`fx-intro`): una pastilla con número y perfil (`fx-who-l`, Geist Mono 13 px, fondo `{colors.canvas}` para quien recomienda y `{colors.screen-accent}` para quien ofrece servicios), un titular h3 que dice para quién es y una frase con lo que puede hacer; después, sus pestañas, «Ver el recorrido automático» y su ventana. Cada panel tiene su propio estado y su propio recorrido automático, que arranca al verse y se para al tocarlo. Por dentro comparten el código: el panel activo lleva los ids sin sufijo y el otro con `--rec` / `--pro` (`ctxUse()`).

**Menú de los dos paneles (el animado del inicio y el interactivo «Si recomiendas»):** Inicio, Buscar servicios, Reservas, Colaboradores, Mensajes e Informes, y al pie de la barra lateral, separados por una línea, Ajustes y Cuenta (no navegan). El Inicio del panel interactivo repite el del inicio: saludo, cifras de comisión (de ejemplo), últimas reservas y botón «Ver todas las reservas». Sin «Acuerdos», «Socios» ni listas de categorías.

**Colaboradores (los dos perfiles):** dos empresas colaboran solo cuando ambas aceptan la solicitud. La vista «Colaboradores» muestra arriba un bloque «Solicitudes» (`cl-req`, pantalla con tinte `screen-tint` claro): las recibidas con «Aceptar» (botón `fx-btn accent`) y «Rechazar» (`fx-btn ghost`), las enviadas con «Esperando respuesta», y la nota «Las dos empresas deben aceptar la solicitud para colaborar.»; debajo, la tabla de colaboradores con la etiqueta «Colaborador» en `screen-tint` / `screen-accent-deep`, y «+ Invitar empresa» en la barra. En el perfil «Si ofreces servicios», la Agenda termina con «Colaboradores para pasar reservas» (`cl-pass`, tarjetas `cl-card`): solo colegas con estado de colaborador y el botón «Pasar reserva». En «Buscar servicios», el filtro «Solo colaboradores» va en la barra superior, junto al número de servicios; activo va en rosa (es una elección del usuario) y deja en el mapa y en la lista solo las empresas colaboradoras, que llevan la etiqueta «Colaborador» en su tarjeta. Cada empresa publica como máximo 2 servicios a la vez y cada uno es una etiqueta propia (Velas del Norte tiene dos en Port de Pollença). **Informes (perfil «Si ofreces servicios»).** Cuentan todo lo que hay en la agenda, no solo lo de Favent: seis cifras (`fx-kpis6`, 3 columnas; 2 en móvil): ventas totales, vía Favent, reservas propias, comisiones pagadas, ingresos netos y ocupación. «Ventas por mes» usa barras apiladas (`fx-bar-b.st`): vía Favent en azul (`#A9D3F0`, seleccionada `{colors.screen-accent}`) encima de reservas propias en gris (`#E3E5E0`, seleccionada `#8E959C`), con leyenda (`fx-lg`). «Por canal» reparte las ventas entre Favent, Teléfono, Web propia, En persona y Otra agencia; el donut separa reservas propias, Favent neto y comisiones (rosa); «Vía Favent, por socio» va al final a todo el ancho. Las reservas propias llevan importe (por defecto, el precio del servicio). **Escanear QR (perfil «Si ofreces servicios»).** En la barra lateral, justo debajo del nombre de la empresa y encima de Servicios, va el botón más visible del panel (`fx-scanbtn`): fondo `{colors.primary}` con texto `{colors.canvas}`, forma de píldora (radio 999 px), sombra rosa suave, icono de QR, «Escanear QR» y debajo, en pequeño, «o introducir código». En móvil, sin barra lateral, aparece arriba del contenido (`fx-scanm`). Abre el cajón «Escanear QR» (`fq`): visor de cámara oscuro con esquinas y línea de escaneo rosas (de ejemplo, con «Simular escaneo»), separador «o introduce el código» y campo en Geist Mono con «Buscar». Con un código válido muestra la reserva: estado (señal pagada / pago pendiente / ya canjeada), código, cliente, barco y servicio, el recuadro rosa claro «A cobrar en la oficina» con el importe grande, y fecha y horario, personas, quien recomendó, precio total, señal pagada, comisión que se libera y lo que recibe quien presta el servicio; «Confirmar canje y liberar comisión» y «Escanear otro código». El recorrido automático lo usa en la vista Reservas. Cada tarjeta de servicio lleva arriba la foto de su barco (130 px de alto, `img/flota-N.jpg` en el campo `img` de `FPS0`; sin foto, `img/ofreces.jpg`) y se titula con el nombre del barco en negrita y debajo el servicio (`fp-tt`, p. ej. «Zafiro» / «Barco privado · 12 pax · bebida incluida»); en vez de los días lleva el enlace «Disponibilidad en la Agenda →» (`fp-cal`, texto `{colors.screen-accent}`). El formulario pide «Nombre del barco» y «Servicio» y no tiene días: la nota dice «La disponibilidad se marca en la Agenda.». La Agenda es un producto central y se presenta como un calendario profesional (estilo Google Calendar). Barra superior (`ag-top`): etiqueta «AGENDA» en Geist Mono, título grande con el periodo (p. ej. «Abril 2026», «Jue 9 abril 2026») y subtítulo; a la derecha, selector segmentado Día / Semana / Mes (`ag-seg`, fondo `#F0F1ED`, la opción activa en blanco con sombra), «Hoy», flechas «‹ ›» y «+ Nueva reserva» (`fx-btn accent`). Debajo, filtros en píldora (`ag-f`; activa en `{colors.screen-accent-deep}`): «Todos los barcos» y cada barco con su punto de color, y origen Todas / Favent / Propias. Debajo, solo el número de reservas del periodo visible (`ag-kpi`, píldora con el número en un círculo `{colors.screen-tint}`); los ingresos van en Informes (no todos los usuarios tendrán acceso) y la Agenda no muestra importes en las reservas. Cada producto (barco) tiene su color de identidad (punto, borde de la barra y fondo pastel; sin naranjas): Zafiro `#1F4E8C`, Esmeralda `#1E7A5A`, Turquesa `#14808A`, Perla `#5E6494`, Ónix `#2F3640`, Amatista `#7A4FA0` (y Diamante `#3E86C2` al publicarlo); las empresas de barcos suelen tener 5 o 6 productos, por eso el ejemplo tiene 6. **Semana y Día** (`fpGrid2`, `g2`): los productos van en columnas (eje X), con cabecera fija (`g2-bh`: punto, nombre, servicio y «Oculto» si no está publicado), y los días con sus horas hacia abajo (eje Y). En la semana cada día empieza con una franja (`g2-day`, fija al desplazar: número en círculo, día y fecha en Geist Mono, número de reservas y «Ver el día →»; hoy en `{colors.screen-tint}` con el número en `{colors.screen-accent}`) y debajo sus horas de 08:00 a 22:00 (22 px por hora en la semana, 44 px en el día; columna de horas fija a la izquierda). Cada reserva es una barra fina (`g2-ev`, borde izquierdo de 3 px del color del barco, fondo pastel, radio 5 px) de la hora de inicio a la de fin, con cliente y, si cabe, horario, etiqueta «Favent» (`wg-fv`), personas e importe, quien recomendó u origen y notas. Pendiente de pago: fondo blanco con contorno discontinuo rosa; completada, algo apagada. La hora actual es una línea rosa `{colors.primary}` con punto. La rejilla se desplaza dentro de su caja (máx. 620 px de alto), abre en el día de hoy y conserva la posición al apuntar o editar. Tocar una hora libre de un barco abre «Nueva reserva» para ese barco, día y hora. En móvil las columnas se desplazan en horizontal (mín. 108 px cada una) y los filtros se deslizan en una fila. **Pantalla completa, edición y Google Calendar.** En la barra, «Google Calendar» (icono de calendario; con la conexión activa pasa a «Sincronizado» en `{colors.screen-tint}`) y un botón cuadrado de pantalla completa (`ag-fs`, icono de esquinas). En pantalla completa (`fx-win.ag-full`) la ventana ocupa todo el navegador (fija, sin radio), se ocultan el menú lateral, el botón QR y los servicios de colaboradores, la página no se desplaza por detrás y «Esc» la cierra (si hay un cajón abierto, primero cierra el cajón). Las reservas propias se editan arrastrando (`g2-ev.dr`, cursor de mano): se mueven en pasos de 15 minutos a otra hora, otro día u otro barco, y el borde inferior (`g2-rz`, marca del color del barco al pasar el ratón) estira la hora de fin; mientras se arrastra se ve el horario nuevo en una etiqueta `{colors.screen-accent-deep}`. Si choca con otra reserva no se mueve y lo avisa. Las reservas de Favent no se arrastran. Al tocar una reserva se abre su ficha para editarla (en móvil, solo así). El cajón «Sincronizar con Google Calendar» (`gc-opt`) ofrece conectar la cuenta de Google en los dos sentidos o copiar un enlace iCal de solo lectura; con la conexión activa, lo ocupado en Google aparece en gris y en cursiva (`g2-ev.st-g`). Es una vista de ejemplo y lo dice. **Mes** (`mo-`): cuadrícula de lunes a domingo; cada día con su número (hoy en círculo azul), número de reservas y hasta 3 reservas («10:00 Cliente», punto del color del barco) y «+N más»; en móvil solo número y recuento. Las reservas de Favent se apuntan solas; las propias (cajón `fp-own`: servicio y fecha si se crean desde «+ Nueva reserva», desde/hasta, cliente, personas, importe, origen —Teléfono, Web propia, En persona, Otra agencia— y notas) se editan y eliminan, no pasan por Favent ni generan comisión y no pueden solaparse con otra reserva del mismo barco. En la pestaña Servicios, cada tarjeta de servicio lleva dentro su recuadro de comisión y señal (`fp-cs`, tinte `#F7F9FD` con borde `#D3E6F4`, radio 12 px): la comisión con botones «−» y «+» (redondos de 30 px, 1–50 %; el importe debajo en `{colors.screen-accent}`), la señal con dos `fx-chip` («50 % del total» / «100 % del total») y una línea con lo que paga el cliente al reservar, lo que recibe quien ofrece el servicio al canjear y lo que se cobra en la oficina (0 € con el 100 %), en Geist Mono. Los cambios valen para las reservas nuevas (lo dice la nota bajo las cifras). El recorrido automático sube una comisión y cambia una señal. En la pestaña Servicios la cifra «Servicios publicados» muestra «N / 2 · máximo a la vez», con la nota de la regla debajo; intentar publicar un tercero, o guardar uno nuevo con 2 ya publicados, muestra un aviso en `fx-ok` y el servicio queda oculto. En «Buscar servicios» cada servicio visible lleva una etiqueta pequeña azul (`fx-tag`, fondo `{colors.screen-accent}`, sin foto) de una sola línea, «precio | %» en Geist Mono, con una flecha hacia su punto; el lugar se ve en la ficha. `placeTags()` coloca cada etiqueta arriba, abajo o desplazada a un lado para que no se pisen. La seleccionada pasa a rosa. Al seleccionar un servicio, la columna derecha cambia la lista por una pestañita de detalle (`fx-detail`, borde rosa): foto o icono (foto de portada en el campo `img` de `SVCS`: `img/nautica-N.jpg` para Náutica, `img/traslado-N.jpg` para Traslados, `img/ciclismo-N.jpg` para Ciclismo y `img/privado-N.jpg` para Servicios privados; un servicio náutico sin foto propia usa `img/ofreces.jpg` y el resto, el icono de su categoría), nombre, servicio y lugar, descripción, precio total, comisión, señal y valoración, con «Ir al chat para reservar» (abre o crea la conversación con esa empresa en Mensajes) y «Ver todos» para volver a la lista; en móvil aparece bajo el mapa. Con «Solo colaboradores» activo solo quedan las etiquetas de las empresas colaboradoras. El panel animado del inicio empieza con dos pantallas antes del panel (`#hx-pre`, sobre fondo `#F6F6F3`, la tarjeta se escala para caber siempre): **1) Entrar** (`hp-login`): a la izquierda un bloque oscuro `{colors.canvas}` con la palabra «favent.» (punto rosa), «B2B SERVICE», el lema «Cada cliente que envías, cobrado.» y «El canal de ventas profesional entre empresas.»; a la derecha «PASO 1 DE 2» en Geist Mono rosa oscuro, «Entra en tu cuenta», campos Empresa y Contraseña, «Entrar como» con dos tarjetas (`hp-role`: Usuario / Administrador, icono y frase; la elegida con borde `{colors.primary}`, fondo `#FFF5F9` e icono rosa) y el botón «Entrar» (gris hasta elegir, luego `#1E2226`). En móvil el bloque oscuro queda arriba, solo con la palabra. **2) Categorías** (`hp-cats`): «PASO 2 DE 2», «¿Qué servicios quieres ofrecer a tus clientes?», una tarjeta por categoría (`hp-cat`: icono en su color, nombre, número de servicios en Geist Mono y casilla redonda; marcada en rosa) en 4 columnas (2 en móvil) y «Continuar · N». El cursor entra como Usuario, marca Náutica y Servicios privados y continúa; el mapa muestra solo esas categorías. Después el panel animado va a Buscar servicios con las etiquetas de todos los servicios a la vista, pulsa «Náutica» (quedan las náuticas), pulsa «Solo colaboradores» (quedan las náuticas de sus colaboradores; las etiquetas que quedan entran con `fx-tag.in`), prueba dos opciones (Velas del Norte y Mar Blau Yachting: la etiqueta pulsada pasa a rosa y a la derecha del mapa se abre su ficha con foto, `fx-detail` + `hx-detail` de 250 px, igual que en el mapa interactivo; sin selección, la columna muestra «Mejor valorados»: los servicios visibles ordenados de mejor a peor valoración, con foto o icono, nombre, valoración y lugar, y «precio | %»). Las categorías del mapa animado son las mismas que las del interactivo: Todas, Náutica, Traslados, Ciclismo y Servicios privados, elige Cala d’Or Charters y pulsa «Ir al chat para reservar»: en Mensajes se acepta el acuerdo y luego el Inicio muestra la reserva y su recorrido hasta liberar la comisión. En el perfil «Si ofreces servicios», la pestaña Colaboradores termina con «Servicios de tus colaboradores»: el mismo mapa que «Buscar servicios» (etiquetas `fx-tag`, lista a la derecha y pestañita `fx-detail`) con solo los servicios de sus colegas colaboradores, y en el detalle «Recomendar a un cliente» y «Pasar reserva». La Agenda termina con «Servicios disponibles de tus colaboradores» (`cl-svc`): las tarjetas de la lista del mapa, solo de servicios náuticos, con la señal y «Pasar reserva».

**Señal:** la ficha del mapa, las tarjetas de servicio y las fichas de reserva muestran la señal elegida por quien presta el servicio («50 % del total» o «100 % del total») y, en las reservas de quien presta el servicio, el desglose: comisión del socio, lo que recibe al canjear y lo que queda por cobrar en su oficina.

Solo filtros por categoría (sin botones de orden): Todas, Náutica, Traslados, Ciclismo y Servicios privados (chef a domicilio, limusina con chófer, masaje a domicilio, cena en finca). **Todo va en azul** (`{colors.screen-accent}`). Al cargar no hay nada en rosa: la categoría y el punto seleccionados por defecto van en azul (`{colors.screen-accent}` / `{colors.screen-accent-deep}`). En cuanto el usuario pulsa una categoría o un punto (`S.mapPink`), el **rosa marca solo lo seleccionado** (en el mapa del panel de ejemplo del inicio, lo que selecciona la animación también va en rosa): la categoría elegida, el punto pulsado (fondo `{colors.primary}` con texto `{colors.canvas}`), el borde de su ficha emergente, su tarjeta en la lista y la etiqueta de comisión de la barra inferior. El mapa es una pantalla clara con la etiqueta «Servicios de ejemplo» (`map-badge`) arriba a la izquierda. En escritorio, la lista de servicios va a la derecha; en móvil se oculta, el mapa ocupa todo el ancho y las categorías van en una sola fila deslizable, sin contador.

### Footer
Palabra gigante «favent.» en Michroma (clamp(52px, 14.5vw, 205px), interlineado 1,25 para que no se corte) con el punto rosa, el lema y «B2B SERVICE · MALLORCA». Debajo, el logotipo pequeño y «Contacto: info@favent.es» (enlace `mailto:` en `{colors.ink-2}`, 13 px). Los enlaces legales están ocultos hasta que existan las páginas. El mensaje de error del formulario de acceso también ofrece escribir a info@favent.es.

## Motion

| Elemento | Disparador | Detalle |
|---|---|---|
| Entrada del titular | Carga | Líneas que suben desde una máscara, 900 ms |
| Rejilla del inicio | Continuo mientras se ve | Dos ondas (radial desde el centro y diagonal) más un anillo brillante cada 3,2 s; se para fuera de pantalla, con la pestaña oculta o con el botón de pausa |
| Panel inicial | Scroll | De inclinado 12° en 3D a plano |
| Frase que se revela | Scroll | Palabra a palabra |
| Línea de recorrido | Scroll | Fija en escritorio (200vh); vertical en móvil |
| Etiquetas | Al aparecer | Descifrado de 0,65 s, una vez |
| Tarjetas de vidrio | Ratón | Inclinación de hasta 5° |

- Curva estándar `cubic-bezier(.23,1,.32,1)` (ease-out). Nunca `ease-in` en la interfaz.
- **Más rápido (27 nov 2026, Rodrigo: «añade todo»).** La pantalla de carga (`#pl`) ya no espera 0,9 s como mínimo ni a que lleguen todas las imágenes: se va en cuanto están las letras (0,25 s como mínimo, 1,5 s como mucho; antes hasta 3,2 s) y se funde en 0,35 s. El resalte del menú (`.nl-hl`) y la pastilla de la barra del móvil (`.mtab-t`) tardan 0,3 s (antes 0,5). En la app, la entrada de cada pantalla cabe en 0,28 s (antes hasta 0,7) y la pastilla de las pestañas tarda 0,25 s (antes 0,5): son cosas que se ven decenas de veces al día.
- **Movimiento donde faltaba (27 nov 2026, con las skills de Emil Kowalski).** Regla: solo se anima lo que evita un salto brusco o marca un momento importante; nunca lo que se usa decenas de veces al día (aceptar, rechazar, cambiar de pestaña) ni las cifras que se leen. Web: el panel «Solicitar acceso» (`.rq-dlg`) ya entraba subiendo un poco (`rqin`, 0,35 s); ahora su fondo oscuro se funde a la vez en lugar de aparecer de golpe. App (`panel.css`, «Movimiento donde faltaba»): los desplegables salen del botón que los abre (`pop-in`, 0,15 s, desde su esquina); lo que se despliega (`details[data-fold]`) funde su contenido en 0,15 s sin moverse; «Guardado» y los errores entran en 0,2 s; y «Canje confirmado» crece un poco y dibuja un visto (0,35 s + 0,3 s), el único sitio con algo de celebración. Nada parte de escala 0 y todo queda quieto con `prefers-reduced-motion`.
- **App (1 dic 2026, Rodrigo).** Al abrir la app, una vez por sesión, la pantalla de carga `.ap-splash`: fondo de la superficie, el logotipo «favent.» en el centro (entra en 0,45 s) y el punto rosa latiendo (escala 1,6, cada 1 s); como poco 0,7 s, se va con un fundido de 0,3 s y, si algo falla, a los 6 s. Entre pantallas no sale. Con `prefers-reduced-motion`, sin latido ni entrada.
- **Botón «Volver» de la app (`.ap-back`, 1 dic 2026).** Un «<» de 14 px en un círculo de 28 px con borde fino (`--c-line`), a la izquierda de la cabecera; zona de toque de 44 px en pantallas táctiles. Solo sale si hay a dónde volver dentro de la app en esa sesión. Sin animación.
- Animar solo `transform` y `opacity` (y el color de las palabras de la frase). Nada de animar `width`, `top` o `box-shadow` en bucle.
- Nada se mueve solo durante más de 5 s sin control para pausarlo (WCAG 2.2.2): la rejilla del inicio y el panel de ejemplo se pausan con el botón de icono `motion-btn`. Con `prefers-reduced-motion` todo queda estático, y las animaciones se paran fuera de pantalla y con la pestaña oculta.
- Con `prefers-reduced-motion`: nada se fija, la rejilla se dibuja estática, la frase aparece completa, la línea del recorrido dibujada entera y sin inclinaciones.

## Do's and Don'ts

### Do
- Oscuro solo en el inicio, la llamada final y el pie; claro (como la app) en todo lo demás.
- Rosa solo en el punto del logotipo (y en «businesses.» del titular del inicio); azul solo dentro de las pantallas dibujadas.
- Explicar cada idea con un título, una línea y una pantalla dibujada (`.mini`) con datos de ejemplo coherentes.
- Escribir datos, códigos y estados en Geist Mono.
- Marcar siempre los datos inventados como «Vista de ejemplo», «Servicios de ejemplo» o «Ejemplo».
- Comprobar el contraste: 4.5:1 en texto normal, 3:1 en texto grande y en bordes de controles.

### Don't
- No volver a la rejilla de puntos, el grano, el vidrio, los relieves ni el azul eléctrico (identidad anterior), ni a la transición de día y noche ni a los circuitos de procesador.
- No usar naranja ni ningún color de acento más en la página.
- No usar el rosa en párrafos ni como fondo de secciones.
- No usar `#000000` puro ni degradados de color visibles como fondo.
- No añadir apariciones con fundido en cada sección.
- No inventar cifras, clientes, testimonios ni condiciones de Favent (tarifas, plazos) en ningún componente.

## Responsive Behavior

### Breakpoints

| Nombre | Ancho | Cambios clave |
|---|---|---|
| Desktop | ≥ 1021px | Menú completo, recorrido horizontal fijo |
| Tablet | ≤ 960px | Panel de confianza en filas |
| Tablet-sm | ≤ 860px | Recorrido vertical sin fijar; en el panel interactivo la barra lateral pasa a ser una fila deslizable de pestañas en píldora dentro de la ventana (sin nombre de empresa ni Ajustes/Cuenta; la activa queda a la vista) y se ocultan las tarjetas de pestañas de encima |
| Mobile-lg | ≤ 720px | Perfiles en una columna |
| Mobile | ≤ 640px | Separación de 80 px, sin botón en el menú, mapa a todo el ancho sin lista lateral |
| Mobile-sm | ≤ 440px | Desaparece la cápsula «B2B SERVICE» |

### Touch Targets
- Botones principales de 44–52 px de alto; cápsulas de filtro de 38–44 px.
- Pins del mapa con área táctil ampliada de 28 px.
- Sin efectos hover en pantallas táctiles: todo `:hover` va dentro de `@media (hover:hover) and (pointer:fine)` (27 nov 2026; en táctil se quedaban puestos después de tocar). Un `:hover` nuevo, igual.
- **Tacto (27 nov 2026, web y app):** sin el destello gris del navegador al tocar (`-webkit-tap-highlight-color: transparent`); a cambio, enlaces y botones responden al poner el dedo (`:active` con opacidad 0,72 en `pointer:coarse`). `touch-action: manipulation` en lo que se toca y el texto de los botones no se selecciona al mantener el dedo. Campos a 16 px como mínimo en pantallas táctiles (con menos, el iPhone acerca la página al escribir). Nunca se bloquea el zoom.

### Collapsing Strategy
- Menú: sin enlaces a secciones en ningún tamaño; por debajo de 640 px tampoco el botón.
- Recorrido: de 4 columnas fijas a lista vertical con la línea a la izquierda.
- Panel inicial: se escala para que quepa y pasa a un diseño compacto por debajo de 760 px.
- Nunca scroll horizontal, ni siquiera a 320 px.

### Image Behavior
- Fotos con `object-fit: cover` y `loading="lazy"`, con texto alternativo descriptivo.
- El mapa de Mallorca es SVG propio con la atribución «© OpenStreetMap» siempre visible.

## Iteration Guide

1. Antes de diseñar algo nuevo, elegir su nivel de elevación (lienzo, tarjeta o pantalla dibujada).
2. Referenciar componentes por su nombre de token (`glass-card`, `neu-field`, `route-node`…).
3. Usar las variables CSS (`--bg`, `--ink`, `--ink-2`, `--ink-3`, `--line`, `--card`, `--eyebrow`, `--chipline`, `--signal`, `--glass`) en vez de colores escritos a mano.
4. Todo texto nuevo, también los `aria-label`, necesita su entrada en el diccionario `EN` del script.
5. Verificar en 1280 px y 390 px, en español y en inglés, y con movimiento reducido.
6. Si cambia un token, actualizar este archivo en el mismo cambio.

## Known Gaps

- Los favicons e iconos se generan a partir de HTML con las fuentes reales; si cambia el logotipo, hay que regenerarlos.
- No hay páginas legales (privacidad, condiciones): sus enlaces del pie siguen ocultos hasta que existan. El email de contacto (info@favent.es) sí está.
- Las interfaces de ejemplo tienen su propio sistema visual claro, heredado de versiones anteriores; no está documentado componente a componente.
- No se ha validado con `npx @google/design.md lint DESIGN.md`.
