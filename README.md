# Movistar Chile EPG

Fuente exclusiva: Movistar TV Chile (API de contenido de Telefónica, región `cl`, catálogo `26`, locale `es-CL`).

## Archivos publicados

- `epg.xml`
- `epg.xml.gz`
- `validation.json`

## Actualización

GitHub Actions ejecuta la extracción automáticamente cada 3 horas y publica los archivos en la rama `gh-pages`. También se puede iniciar manualmente desde la pestaña Actions.

## Identificadores

Los canales se identifican con el prefijo `movistar.cl.` y un identificador normalizado derivado del nombre del canal.

## Características

- Horarios XMLTV en UTC (`+0000`), sin desplazamientos manuales.
- Etiquetas `<icon src>` para logos de canales y fotogramas de programas cuando la API los proporciona.
- Eliminación de duplicados exactos.
- Validación de solapamientos y conteos.
- Si la API falla, conserva la última guía válida publicada; si no existe respaldo válido, cancela la publicación.

Este repositorio es independiente de `mov.pe`, `mov.co` y los demás proyectos.
