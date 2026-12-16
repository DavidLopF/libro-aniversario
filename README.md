# Libro de aniversario

Página estática (un solo `index.html` con GSAP desde CDN) que se hojea como un libro, pensada primero para celular.

## Editar el contenido

Todo el contenido está en el objeto `LIBRO`, al inicio del `<script>` de `index.html`: nombres, fecha de inicio, pies de foto, preguntas del quiz, premio de la tarjeta para rascar y la carta.

## Fotos

Pon las fotos en `fotos/` (JPEG comprimido, ~1200 px el lado mayor y sin datos de ubicación) y referencia cada una en `LIBRO.fotos[i].src`, por ejemplo `"fotos/mexico.jpg"`.

## Despliegue

GitHub Pages: Settings → Pages → Deploy from a branch → `main` / root.
