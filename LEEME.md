# Mucho de Todo — paquete completo

Entrega: jueves 19 de noviembre de 2026

## Qué hay en este zip

- `normal/` — versión con el CSS dentro de cada HTML. Archivos:
  `index.html` (inicio de sesión), `registro.html` (crear cuenta),
  `inicio.html`, `catalogo.html`, `contacto.html`, `producto.html`
  y `legal.html` (legales y privacidad), más la carpeta `img/` con
  las 8 fotos de los productos.
- `modular/` — misma tienda, con el CSS en archivos aparte
  (`css/base.css`, `css/login.css`, `css/registro.css`,
  `css/inicio.css`, `css/catalogo.css`, `css/contacto.css`,
  `css/producto.css`, `css/legal.css`) para una mejor estructura.
  Incluye su propio `README.md` con las reglas de edición, y
  también trae la carpeta `img/` con las 8 fotos.
- `guion-demo.md` — guion corto de 6 pasos para presentar la tienda.

La tienda ya no pide entrar antes de verla: se abre directo en
`inicio.html`. El inicio de sesión y crear cuenta están en un
apartado a la derecha (en el encabezado de todas las páginas y en
el panel de la derecha del inicio), con dos botones distintos.
Arriba hay tres botones que llevan a las tres páginas: Inicio,
Catálogo y Contacto. El catálogo tiene los 8 productos con sus
fotos reales, el detalle se abre en pestaña nueva, el carrito es
lateral con foto, aviso animado al agregar y compra con pago,
dirección y folio. Al pie de todas las páginas hay un botón
“Legales y privacidad” que abre `legal.html` en una pestaña nueva
(aviso de privacidad, términos y condiciones, políticas de compra
o devolución, tratamiento de datos personales e información de
contacto), como en las páginas web en línea. En Contacto están el
formulario que responde (simulado), el botón flotante de WhatsApp,
el correo y las redes sociales, el seguimiento de pedido por folio
y la encuesta de satisfacción con estrellas. Los botones y las
tarjetas tienen animaciones al pasar el cursor.

## Cómo abrirla

Descomprime todo, entra a la carpeta de la versión que vayas a
entregar (`normal/` o `modular/`) y abre `inicio.html`.
Los archivos de cada carpeta van juntos: no muevas un HTML solo.

Cuenta de demostración:
- Correo: `demo@muchodetodo.mx`
- Contraseña: `1234`

## Cuentas y compra

- El inicio de sesión ya no es obligatorio: la tienda se ve sin
  entrar. Si entras, el encabezado saluda con tu correo y en el
  inicio aparece tu panel con "Ver carrito" y "Cerrar sesión".
- En el login hay opción de crear cuenta (`registro.html`). Es
  simulada: la cuenta se guarda en el navegador y con ella ya
  puedes entrar. La cuenta demo sigue funcionando.
- Al pulsar "Realizar compra" se abre el formulario de pago:
  contacto (nombre, correo, teléfono), dirección de envío y
  método de pago (tarjeta, Mercado Pago, transferencia o
  efectivo). Los datos vienen llenos con un registro de ejemplo
  (Adriana, adri09@gmail.com, Av. calle 123, método TDD);
  con "Guardar mis datos para la próxima compra" se guardan en
  el navegador y se rellenan solos la siguiente vez. Nada se
  cobra de verdad. Si cambias los datos de ejemplo en el código
  (`DATOS_DEMO` en `catalogo.html`) y la página sigue mostrando
  los viejos, pulsa "Restablecer datos de ejemplo" en el pago:
  borra los guardados y vuelve a llenar con los del código.

## Imagen de la portada

La portada usa la imagen `img/logo.png` como fondo: llena todo el
recuadro y se recorta lo que sobra, sin deformarse (`object-fit:
cover`). El nombre "Mucho de Todo" aparece encima, en un recuadro
oscuro semitransparente para que se lea sobre cualquier foto. Si no
hay imagen, se ve el nombre sobre el fondo gris.
Si tu imagen es cuadrada, se recorta arriba y abajo para llenar el
recuadro; para que se vea completa, usa una imagen apaisada (más
ancha que alta).

## La barra de arriba

La barra (Inicio, Catálogo, Contacto, Carrito, cuenta) se queda fija
al bajar y ya no deja que las imágenes se le pongan encima: lleva
`z-index: 30` en `base.css`. Además, al bajar se esconde
deslizándose hacia arriba y al subir vuelve a aparecer
(`header.oculto` + el código de desplazamiento en cada página).
En la parte de arriba de la página siempre se ve.

## Fotos de los productos

Las 8 fotos ya están en la carpeta `img/` junto a los HTML (mismo
nivel que `css/` en la versión modular). Nombres:
`img/termo-rose.jpg`, `img/termo-blue.jpg`, `img/termo-peachy.jpg`,
`img/termo-toy.jpg`, `img/bolsa-alo-duffel.jpg`,
`img/mochila-kipling-seoul.jpg`, `img/bolsa-art-mini.jpg`,
`img/chamarra.jpg`. Cada foto se usa en dos lugares: la tarjeta
en `catalogo.html` y el campo `foto` en `producto.html`. La foto del
termo azul llegó como `blue.png` y se convirtió a JPG para que
todas queden en el mismo formato.

## Contacto de la tienda (datos reales)

- WhatsApp: 55 2575 0330
- Correo: muchodetodo@gmail.com
- Horario: 8:00–18:00
- Redes sociales: @muchodetodo (Instagram, Facebook, TikTok) siguen
  como cuentas de demostración; cuando tengas las reales, se cambian
  en `contacto.html` y `legal.html`.

## Pendientes

- El logo: falta la imagen `img/logo.png`; sin ella se ve el nombre
  con letras.
- El formulario de contacto y la encuesta son simulados: se guardan
  solo en el navegador (`mdt_mensajes` y `mdt_encuesta`).
- Para probar el seguimiento de pedido sin comprar, usa el folio de
  ejemplo `MDT-0001`. Cada compra simulada guarda su propio pedido
  con su folio (`mdt_pedidos`) y se puede seguir en la página de
  Contacto.
- El método de pago del registro de ejemplo es "TDD": en el formulario
  se comporta como Tarjeta (los campos de tarjeta se muestran), pero
  ningún método queda marcado al abrir el pago. Si lo quieres como
  "Tarjeta", se cambia en `DATOS_DEMO` en `catalogo.html`.
- En la página de legales se dejó la nota de que es una tienda
  demostrativa para el proyecto escolar; si también se quita, dime.
