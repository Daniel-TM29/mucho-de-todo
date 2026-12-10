# Mucho de Todo — versión modular (CSS aparte)

La misma tienda, pero con el CSS en archivos separados para que tenga
mejor estructura. El HTML, los textos, los precios, el login demo y el
carrito son exactamente los mismos que en la versión de un solo archivo.

## Estructura

```
index.html          → inicio de sesión (usa base.css + login.css)
registro.html       → crear cuenta (usa base.css + registro.css)
inicio.html         → portada, cómo comprar, nosotros y envío
                      (usa base.css + inicio.css)
catalogo.html       → catálogo y carrito (usa base.css + catalogo.css)
contacto.html       → contacto, seguimiento y encuesta
                      (usa base.css + contacto.css)
producto.html       → detalle de producto (usa base.css + producto.css)
legal.html          → legales y privacidad (usa base.css + legal.css)
css/
  base.css          → lo común: colores en :root, encabezado y
                       navegación por páginas, cuenta, botones,
                       carrito, pago, etiquetas, precios, stock,
                       pie, WhatsApp flotante y animaciones
  login.css         → solo el inicio de sesión
  registro.css      → solo crear cuenta
  inicio.css        → solo el inicio: portada con el logo, panel de
                       cuenta a la derecha, cómo comprar y envío
  catalogo.css      → solo el catálogo: rejilla y tarjetas
  contacto.css      → solo contacto: formulario, seguimiento y encuesta
  producto.css      → solo el detalle: vista de detalle y relacionados
  legal.css         → solo la página de legales
```

La tienda ya no pide entrar antes de verla: se abre directo en
`inicio.html`. El inicio de sesión y crear cuenta están en un
apartado a la derecha (en el encabezado de inicio, catálogo y
contacto, y en el panel de la derecha del inicio), con dos botones
distintos. Arriba hay tres botones que llevan a las tres páginas:
Inicio, Catálogo y Contacto.

## Reglas para editar

- **Colores:** solo en `css/base.css`, en `:root`. Cambian en toda la tienda.
- **Estilos de una sola página:** en su archivo (`inicio.css`,
  `catalogo.css`, `contacto.css` o `producto.css`). Lo que está en
  `base.css` afecta a todas las páginas.
- **Textos y precios:** en el HTML, como antes.
- **Fotos:** cambia solo el `src` de cada `<img>`.
- **Imagen de portada:** guarda la imagen como `img/logo.png` y
  llena toda la portada como fondo; el nombre "Mucho de Todo"
  aparece encima, en un recuadro oscuro para que se lea. Si no
  hay imagen, se ve el nombre sobre el fondo gris.

## Cómo abrirla

Descomprime todo manteniendo las carpetas `css/` e `img/` junto a
los HTML y abre `inicio.html`. Los 7 HTML y las carpetas `css/` e
`img/` siempre van juntos.
Cuenta demo: `demo@muchodetodo.mx` / `1234`. También puedes crear tu
propia cuenta en `registro.html` (simulada, se guarda en el navegador).

## Las fotos

Las 8 fotos ya están en `img/` con los nombres que usa la tienda:
`termo-rose.jpg`, `termo-blue.jpg`, `termo-peachy.jpg`,
`termo-toy.jpg`, `bolsa-alo-duffel.jpg`, `mochila-kipling-seoul.jpg`,
`bolsa-art-mini.jpg` y `chamarra.jpg`. Cada foto se usa en dos
lugares: la tarjeta en `catalogo.html` y el campo `foto` en
`producto.html`.

## La barra de arriba

La barra se queda fija al bajar y ya no deja que las imágenes se le
pongan encima (`z-index: 30` en `base.css`). Al bajar se esconde
deslizándose hacia arriba y al subir vuelve a aparecer
(`header.oculto` + el código de desplazamiento en cada página).
En la parte de arriba de la página siempre se ve.

## El carrito

El carrito ya no está en medio de la página: es un panel lateral que se
abre con el botón "Carrito" del encabezado (está en inicio, catálogo y
contacto). Al agregar un producto ya no se abre solo: sale abajo un
aviso animado ("✓ ... agregado al carrito") y el botón del carrito
"late" una vez. Se cierra con la ✕, pulsando fuera del panel o con
Escape. Desde el detalle, "Ver carrito" también lo abre
(`catalogo.html#carrito`).
Cada producto del carrito muestra su foto. Los botones del panel
(cantidad, Quitar, Realizar compra, Vaciar) tienen el mismo tamaño y
sombra para que se vean simétricos. En el detalle, los botones +/− de
cantidad también son cuadrados con sombra.

## La compra

Al pulsar "Realizar compra" se abre el formulario de pago dentro del
mismo panel: contacto (nombre, correo, teléfono), dirección de envío
y método de pago (tarjeta, Mercado Pago, transferencia o efectivo).
Los datos vienen llenos con un registro de ejemplo; con el checkbox
"Guardar mis datos para la próxima compra" se guardan en el navegador
y se rellenan solos la siguiente vez. Al confirmar sale el folio.
Nada se cobra de verdad: es una simulación.

## Relación con el cliente y legales

- **Contacto:** el formulario responde al enviar (simulado: el mensaje
  se guarda solo en el navegador). También hay WhatsApp (botón flotante
  verde, abajo a la derecha), correo y redes sociales.
- **Seguimiento de pedido:** con el folio de la compra (o el de ejemplo
  `MDT-0001`) se ve el estado del pedido: Recibido → Preparando →
  En camino → Entregado. Cada compra simulada guarda su pedido en el
  navegador.
- **Encuesta de satisfacción:** 5 estrellas y comentario opcional; se
  guarda en el navegador y se muestra la calificación si ya opinó.
- **Legales y privacidad:** al pie de todas las páginas hay un botón
  que abre `legal.html` en una pestaña nueva, con aviso de privacidad,
  términos y condiciones, políticas de compra o devolución,
  tratamiento de datos personales e información de contacto.
