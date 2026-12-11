# Barber Exclusive — Demo de landing page

Demo de landing page para la barbería **Barber Exclusive**, creada por JP Solutions.
Es una página demostrativa, no la página oficial del local.

## Archivos

- `index.html` — la página completa, autocontenida (estilos, guiones, fotos y video del hero en línea).
- `robots.txt`, `sitemap.xml` — rastreo e índice para buscadores y agentes de IA.
- `llms.txt` — resumen del contenido para agentes de IA.
- `llms-full.txt` — contenido completo para agentes de IA.
- `middleware.js`, `vercel.json` — negociación de contenido: quien pide Markdown recibe `llms-full.txt`.

## Notas

- Servicios: corte, arreglo de barba, afeitado clásico y estilo. Sin precios ni horarios publicados.
- Dirección: Centro Comercial Santa Fe, Av. José María Vargas, Caracas 1080. Es un dato de muestra de la demo, aceptado así por JP; se cambia por la dirección real cuando haya un local.
- Reservas por el WhatsApp de JP Solutions (`https://wa.me/jpsolutions`), con mensaje prellenado y selector de servicio.
- Las reseñas son de prueba, marcadas como de prueba; se reemplazan por las reales del local.
- Hero con video en bucle y en silencio (16 s), con la foto del lobby como imagen de reserva.
- Las fotos y el logo los aportó JP Solutions.

## Despliegue

Sitio estático, sin proceso de construcción: basta importar este repositorio en
Vercel (Add New → Project → Import) y desplegar con los valores por defecto.
La URL prevista es `https://barber-exclusive-demo.vercel.app`; si Vercel asigna
otro nombre al proyecto, actualiza esa URL en `robots.txt` y `sitemap.xml`.
