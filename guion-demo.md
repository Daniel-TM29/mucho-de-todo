# Guion corto para la demo — Mucho de Todo
Entrega: jueves 19 de noviembre de 2026

## Paquete
`mucho-de-todo-completo.zip` trae todo junto:
- `normal/` — versión con el CSS dentro de cada HTML:
  `index.html` (inicio de sesión), `registro.html` (crear cuenta),
  `inicio.html`, `catalogo.html`, `contacto.html`, `producto.html`
  y `legal.html` (legales y privacidad), más la carpeta `img/` con
  las 8 fotos de los productos.
- `modular/` — versión con el CSS en archivos aparte (`css/`),
  misma tienda, mejor estructura, también con la carpeta `img/`.
- `guion-demo.md` — este guion.
Descomprime y abre `inicio.html` de la carpeta que vayas a entregar.

## Demo en 6 pasos (2 minutos)
1. **Entrar sin login:** abre `inicio.html`: la tienda se ve sin
   entrar. Arriba están los botones Inicio, Catálogo y Contacto.
   A la derecha, el apartado de cuenta con dos botones distintos:
   "Iniciar sesión" y "Crear cuenta". Entra con la cuenta demo
   - Correo: `demo@muchodetodo.mx`
   - Contraseña: `1234`
   - O crea una cuenta en "Crear cuenta" (`registro.html`).
2. **Inicio:** la portada muestra la imagen de fondo con el nombre
   Mucho de Todo encima, en un recuadro oscuro (la imagen va en
   `img/logo.png`). Abajo: cómo comprar, nosotros y envío. A la
   derecha, el panel de tu cuenta.
3. **Catálogo:** en `catalogo.html` están los 8 productos con sus
   fotos reales, precios en MXN y entrega local rápida. Pasa el
   cursor por las tarjetas: se levantan con animación.
4. **Detalle en pestaña nueva:** haz clic en un producto (no en el botón)
   y se abre `producto.html?id=...` en otra pestaña.
5. **Agregar al carrito y comprar:** desde el detalle o desde el
   catálogo, pulsa "Agregar al carrito". Sale abajo un aviso animado y
   el botón del carrito late. Abre el carrito, pulsa "Realizar compra"
   y completa el formulario: contacto, dirección de envío y método de
   pago (los datos vienen llenos con un registro de ejemplo). Confirma
   y muestra el folio. No se cobra nada: es una compra simulada.
6. **Contacto y legales:** en `contacto.html` muestra el formulario
   (responde al enviar), el botón flotante de WhatsApp (abajo a la
   derecha), el seguimiento de pedido (prueba el folio de ejemplo
   `MDT-0001`) y la encuesta de satisfacción con estrellas. Al pie
   de la página, pulsa el botón "Legales y privacidad": se abre
   `legal.html` en una pestaña nueva, con aviso de privacidad,
   términos y condiciones, políticas de compra o devolución,
   tratamiento de datos personales e información de contacto.

## Si algo falla en la demo
- Al volver del detalle al catálogo ya no te saca al login: la sesión
  vale para todas las pestañas del mismo navegador, y además ya no es
  obligatoria.
- Si abres `producto.html` directamente sin `?id=...`, verás
  "Producto no encontrado": vuelve al catálogo y elige un producto.

## Pendientes que NO están en el paquete
- El logo: falta la imagen `img/logo.png`; sin ella se ve el nombre
  con letras.
- Redes sociales (@muchodetodo) siguen como cuentas de demostración:
  cuando tengas las reales, se cambian.
- Justificación tecnológica: sigue pendiente elegir entre la versión
  original (`justificacion-tecnologica.md`, pila propuesta React/Vercel/
  Supabase) y la adaptada (`justificacion-tecnologica-adaptada.md`,
  entrega actual en HTML/CSS + React como propuesta a futuro).
  No se pegó nada en el Google Doc sin tu aprobación.
