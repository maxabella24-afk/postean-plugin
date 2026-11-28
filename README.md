# Postean para Claude

Postean es una plataforma para agencias y marcas que planifican, aprueban y
programan contenido de redes sociales. Este plugin conecta Claude con Postean
para que las publicaciones que diseñás en la conversación (imágenes, carruseles
y videos) se suban a Postean con su fecha, sus redes y su copy, y queden **En
revisión** para que tu cliente las apruebe o **aprobadas y programadas** en
Instagram, Facebook, TikTok, Threads y LinkedIn. También permite trabajar con lo
que ya está cargado: ver qué pidió el cliente, cambiar fechas o copys,
reemplazar archivos, aprobar, programar y desprogramar.

## Qué trae

- **El conector de Postean** (`.mcp.json`): el servidor MCP remoto
  `https://postean.com/mcp`. Se conecta con tu cuenta de Postean por OAuth; la
  primera vez se abre una pantalla de Postean para dar permiso. Si no tenés
  cuenta, la podés crear ahí mismo.
- **Una skill** (`skills/postean/SKILL.md`): describe el recorrido para usarlo
  bien (qué preguntar antes de subir, cuándo confirmar, cómo tratar los textos
  escritos por terceros).

## Qué hace y qué no

- Lee tus marcas, sus redes conectadas, su base de conocimiento y lo cargado en
  cada mes; sube piezas nuevas; edita, aprueba, programa y desprograma las que
  ya están, siempre con tu confirmación y con los permisos de tu usuario.
- **No** borra piezas ni marcas, **no** toca tu cuenta, tu equipo ni tu plan, y
  **no** genera imágenes: sube lo que ya diseñaste.
- El plugin no ejecuta código propio ni envía datos a otro lugar que no sea
  `postean.com`. Los archivos que subís van al almacenamiento de Postean.

## Ejemplos

- "Programame estos tres posteos con Postean para la semana que viene."
- "Subí este carrusel a Postean para que lo apruebe el cliente."
- "¿Qué cambios pidió el cliente en la publicación del 19? Corregí el copy."
- "Pasá la publicación del 19/11 al 20/11 a la misma hora."

## Enlaces

- Ayuda: https://postean.com/ayuda/conector-ia
- Privacidad: https://postean.com/privacidad
- Términos: https://postean.com/terminos
- Soporte: https://postean.com/contacto · contacto@wearetatt.com (Postean lo hace y lo atiende TATT, wearetatt.com)

## Licencia

MIT. Ver `LICENSE`.
