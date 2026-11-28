# OpenMusic

OpenMusic es una aplicación web gratuita y sin publicidad propia para descubrir partituras abiertas y practicar archivos MIDI con instrumentos General MIDI y un teclado sincronizado.

## Características
- Catálogo multi-proveedor y enlaces a fuentes originales.
- Reproductor MIDI con pistas/canales independientes.
- Teclado visual de 88 teclas con notas activas resaltadas.
- Selección de fragmentos para practicar secciones concretas.
- Visor MusicXML y PDF e importación local de MIDI, MusicXML, MXL y PDF.
- Favoritos locales sin cuenta.

## Desarrollo
Requiere Node.js 20.19+ o 22.12+.

```bash
npm install
npm run dev
```

Comprobaciones:
```bash
npm run typecheck
npm run build
```

## Publicación
El workflow de GitHub Actions en `.github/workflows/deploy.yml` compila y publica en GitHub Pages al hacer push a `main`. Activa GitHub Pages usando GitHub Actions en Settings → Pages.

## Fuentes y derechos
OpenMusic enlaza a los proveedores originales y no redistribuye partituras de terceros. La licencia puede variar por composición, edición y grabación; revisa las condiciones en la ficha del proveedor. Los sitios externos pueden mostrar publicidad o requerir una cuenta.

## Estado
Esta es una primera versión experimental. La sincronización de partitura con audio requiere un MIDI alineado con la edición musical; el PDF por sí solo no contiene datos de reproducción.
