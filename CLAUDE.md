# PolTaug-Web

Web de portfolio de Pol Taugourdeau en un solo index.html con imágenes y vídeos.

## Reglas
Las reglas de `.claude/rules/` (estilo visual, accesibilidad, JavaScript, verificación) son vinculantes: cúmplelas y no las rehagas. Se cargan solas al leer o editar un fichero de ese tipo (llevan `paths`); si vas a crear un fichero nuevo, léelas antes. Las generales viven en el cerebro, `config-claude/plantillas/reglas-web/`; las propias de esta web, en otro fichero de `.claude/rules/`.

## Por dentro
- Sin build: `index.html`, `imagenes/`, `videos/` y fuentes de Google Fonts (Syne, DM Sans, Space Mono).
- Para verla, sirve la carpeta: `python -m http.server`. No hay pruebas automáticas de la web: se cumple `.claude/rules/verificacion.md`.

## Idioma
Habla y escribe en español.
