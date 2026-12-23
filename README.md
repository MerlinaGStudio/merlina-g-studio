# MERLINA G STUDIO 2.7

Aplicación web para importar videos, revisar momentos sugeridos y organizar clips en iPad/iPhone, Android y escritorio.

- Importación local desde Fotos o Archivos.
- Vista previa del video.
- Análisis preliminar de cambios visuales para sugerir momentos; no es reconocimiento semántico de jugadas o escenas.
- Selección de fragmentos y edición de sus tiempos.
- Exportación de clips individuales y montajes.
- Normalización final de las exportaciones a MP4 con H.264 Main, YUV420P, AAC-LC, 30 FPS y metadatos optimizados para reproducción progresiva (fast start).
- Guardado de la selección como proyecto JSON.

**Compatibilidad:** la captura inicial sigue usando MediaRecorder y canvas.captureStream del navegador. Antes de ofrecer el archivo para guardar, la aplicación ejecuta una conversión local con FFmpeg WebAssembly para normalizar el contenedor y los códecs. La primera exportación necesita conexión para descargar desde jsDelivr el motor FFmpeg y su núcleo WebAssembly (aprox. 30 MB); el video de origen se procesa dentro del navegador y no se envía a un servidor de MERLINA G STUDIO. La conversión puede requerir bastante memoria y tiempo en iPad, especialmente con videos largos o resoluciones altas.

**Estado de validación:** la configuración H.264 Main + AAC se probó manualmente con un archivo de 41,6 segundos y se importó correctamente en el editor de TikTok. La integración FFmpeg de esta rama todavía necesita una prueba completa en iPad y validación de compilación/despliegue antes de considerarse publicada.
