# habitosfixhoy-web

Sitio de Hábitos Fix Hoy (habitosfixhoy.online), publicado con GitHub Pages.

## Estructura
- `index.html` — página principal (catálogo, test, plan gratis, FAQ)
- `gracias.html` — página de entrega del plan gratis de 7 días
- `blog/` — blog: índice, artículos y `blog.css`
- `sitemap.xml`, `robots.txt`, `CNAME`

## Cómo actualizar precios y datos
Todo el catálogo está en un solo bloque dentro de `index.html`:
busca `<script id="site-data" type="application/json">`.

Campos importantes:
- `usdArs`: tipo de cambio para mostrar el precio aproximado en pesos a los visitantes de Argentina. **Conviene revisarlo una vez por mes.**
- `fxDate`: la fecha que se muestra junto a ese precio de referencia.
- `metaPixelId`: al pegar el ID del píxel de Meta, se activa solo (PageView, InitiateCheckout y Lead).
- `ga4Id`: lo mismo para Google Analytics 4.
- `ebooks`: título, precio, enlace de pago e imagen de cada guía.

Para probar cómo ve la página alguien de Argentina desde otro país, agregá `?ars=1` a la URL.
