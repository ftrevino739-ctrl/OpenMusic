# OpenMusic

OpenMusic es un sitio estático: no necesita Node.js, servidor propio, cuenta ni instalación para que los visitantes lo usen. Se publica directamente desde GitHub Pages.

## Incluye
- Búsqueda de piezas por título, compositor y familia de instrumento.
- Catálogo inicial de demostración con enlaces a fuentes públicas/editoriales.
- Ficha de cada pieza con autor, instrumento, nivel, duración, ediciones y proveedor.
- Reproductor de vista previa sintetizada en el navegador y resaltado sincronizado de notas.
- Vista de instrumento: teclado para instrumentos de teclas/viento y posiciones de cuerda/traste para instrumentos de cuerda.
- Repetición de fragmentos A/B, favoritos locales e interfaz para importar archivos.
- Diseño responsive, minimalista y glass/paper-inspired, sin publicidad propia.

## Publicación
GitHub Actions publica los archivos estáticos desde la raíz del repositorio. No ejecuta npm, Node.js ni un backend. El navegador del visitante ejecuta el JavaScript y Web Audio API.

## Alcance y datos musicales
El catálogo incluido es una demostración inicial, no una biblioteca exhaustiva de todos los instrumentos o canciones. Los enlaces conducen a los proveedores originales; disponibilidad, derechos, formatos y condiciones varían por obra y edición. No se copian ni redistribuyen partituras de terceros. Las vistas de notas son una visualización de demostración; para sincronización editorial precisa se requiere un archivo MIDI o MusicXML alineado con la edición.

## Licencia
Consulta la licencia de este repositorio. Las obras enlazadas conservan sus propias licencias y derechos.
