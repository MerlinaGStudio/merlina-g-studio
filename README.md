# MERLINA G STUDIO 0.8

Aplicación web para importar videos, revisar momentos sugeridos y organizar clips en iPad/iPhone, Android y escritorio.

- Importación local desde Fotos o Archivos.
- Vista previa del video.
- Análisis preliminar de cambios visuales para sugerir momentos; no es reconocimiento semántico de jugadas o escenas.
- Selección de fragmentos y edición de sus tiempos.
- Exportación individual de clips como archivo de video mediante las capacidades de grabación del navegador (MP4 o WebM, según compatibilidad).
- Guardado de la selección como proyecto JSON.

**Compatibilidad:** la exportación depende de MediaRecorder y canvas.captureStream del navegador. El audio se incorpora cuando el navegador permite capturar la pista de audio del video; si no, el clip exportado puede quedar sin audio. En iPad, el navegador puede descargar el archivo o mostrar opciones para guardarlo/compartirlo.

El video se procesa localmente en el navegador; esta versión no sube grabaciones a un servidor.
