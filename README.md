# MERLINA G STUDIO — actualización de importación

## Archivos
- `index.html`: interfaz con accesos separados para elegir videos desde Fotos y Archivos, y vista previa local.
- `manifest.webmanifest`: configuración PWA.
- `sw.js`: caché versión 2 para activar la actualización publicada.
- `icon.svg`: icono de la aplicación.

## Publicación
Sube estos archivos a la raíz del repositorio y confirma los cambios en la rama `main`. GitHub Pages debe publicar desde `main` y la carpeta `/(root)`.

## Compatibilidad
Los selectores permiten elegir videos desde las fuentes que ofrezca el navegador/dispositivo. La reproducción depende del formato y códec; MP4 con H.264 y AAC suele ofrecer la mejor compatibilidad en iPadOS, iOS y Android. Los videos se previsualizan localmente y no se envían a un servidor.

Esta versión implementa importación y vista previa; no incluye todavía edición avanzada, recorte/exportación, subtítulos ni detección automática de momentos.
