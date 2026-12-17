# OnePost Studio · Redes Sociales Flow

Aplicación web instalable para iPad, iPhone y computadora. Versión 1.0 local.

## Activar GitHub Pages
Settings → Pages → Deploy from a branch → main → /(root) → Save. Abre la URL que muestra GitHub en Safari y selecciona Compartir → Añadir a pantalla de inicio. Tras la primera visita en línea, la interfaz admite uso offline mediante un service worker.

## Funciones
- Importación múltiple de videos, biblioteca, perfiles, calendario y programación en lote.
- Descripciones y hashtags sugeridos mediante reglas locales (no análisis audiovisual ni IA generativa).
- Exportación de calendario ICS y respaldo JSON de textos y fechas; el respaldo no incluye videos.
- Compartir mediante iPadOS si es compatible y marcar como publicado manualmente.

Los videos y registros se guardan en IndexedDB en el dispositivo. Conserva los originales; el almacenamiento web puede ser eliminado por el navegador. No hay sincronización entre dispositivos. No se incluyen credenciales ni claves API.

La conexión a redes y la publicación automática en segundo plano todavía no están implementadas. GitHub Pages solo aloja archivos estáticos. Se necesitará un servicio intermediario autorizado. No se ha probado en un iPad físico.
