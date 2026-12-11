# CLAUDE.md

Web del Centro en Artes Benito Juárez (Cristo Rey, Santo Domingo). Responder y escribir en español.

## Publicación

- Repo **público**: https://github.com/erickherndza/benito-juarezrd (rama `main`).
- Sitio: https://erickherndza.github.io/benito-juarezrd/ (GitHub Pages desde la raíz de `main`).
- Todo `push` a `main` se publica. No subir `.env`, claves ni datos personales que no deban verse.

## Archivos

- `index.html`: la página del centro. Es autónoma: CSS, JS e imágenes (base64) van dentro; no usa `style.css`.
- `index.html.html`, `para el viernes nah.html`, `style.css`: ejercicios aparte (página personal de un estudiante).
- `anuncio.rtf` y las imágenes sueltas de la raíz no se usan en `index.html`.

- `img/eventos/`: fotos de la carpeta "Eventos escolares" que van como archivo, no en base64.

## Editar `index.html`

Pesa unos 2,5 MB por el base64: no leerlo entero. Para ver solo el código:

    sed -E 's/data:[^"'"'"') ]{100,}/DATA/g' index.html

Sin build ni pruebas. Para probar, abrir el archivo en el navegador y revisar: menú móvil, carrusel,
modo claro/oscuro, carpetas de fotos, visor ampliado y formulario.

## Pendientes

- El formulario de contacto solo valida; no envía nada. Falta un servicio de correo (p. ej. Formspree).

## Fotos y datos

Aparecen estudiantes menores reconocibles. Antes de añadir fotos nuevas, confirmar que hay autorización.
Si piden retirar una, quitarla de `index.html` (seguirá en el historial de git).
