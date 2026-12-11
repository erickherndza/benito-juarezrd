# CLAUDE.md

Web del Centro en Artes Benito Juárez (Cristo Rey, Santo Domingo). Responder y escribir en español.

## Publicación

- Repo **público**: https://github.com/erickherndza/benito-juarezrd (rama `main`).
- Sitio: https://erickherndza.github.io/benito-juarezrd/ (GitHub Pages desde la raíz de `main`).
- Todo `push` a `main` se publica. No subir `.env`, claves ni datos personales que no deban verse.

## Archivos

- `index.html`: la página del centro. CSS, JS y casi todas las imágenes (base64) van dentro; no usa `style.css`.
- `index.html.html`, `para el viernes nah.html`, `style.css`: ejercicios aparte (página personal de un estudiante).
- `anuncio.rtf` y las imágenes sueltas de la raíz no se usan en `index.html`.
- `img/eventos/`: fotos de la carpeta "Eventos escolares" que van como archivo, no en base64.

## Editar `index.html`

Pesa unos 2,5 MB por el base64: no leerlo entero. Para ver solo el código:

    sed -E 's/data:[^"'"'"') ]{100,}/DATA/g' index.html

Sin build ni pruebas. Para probar, abrir el archivo en el navegador y revisar: menú móvil, carrusel,
modo claro/oscuro, ventanas de las técnicas, carpetas de fotos, visor ampliado (anterior/siguiente) y formulario.

## Contenido

- Las técnicas (Multimedia, Artes visuales, Música, Teatro) abren un `<dialog>`; el texto resume la sección 10 del currículo del Bachillerato en Artes (MINERD). Falta que el centro confirme que lo imparte así.
- Valores (Respeto, Responsabilidad, etc.) es una lista propuesta; falta la oficial.
- La sección "Cifras del centro" se quitó a petición del usuario.
- Instagram: https://www.instagram.com/centroenartesbenitojuarez_/

## Pendientes

- El formulario de contacto solo valida; no envía nada. Falta un servicio de correo (p. ej. Formspree).

## Fotos y datos

Aparecen estudiantes menores reconocibles. Antes de añadir fotos nuevas, confirmar que hay autorización.
El 11/12/2026 el usuario confirmó que el centro tiene autorización para las 40 fotos de Instagram añadidas; no cubre fotos futuras.
Si piden retirar una, quitarla de `index.html` y borrar su archivo en `img/eventos/` si lo tiene (seguirá en el historial de git).
