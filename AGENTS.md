# Agente de terminal

Antes de actuar, recupera y aplica el único documento central de `codefusion-repo/project-os-v3`, `PROJECT_OS.md`.

Ejecuta `luchtar --methodology` y comprueba que la lectura verificada termine correctamente y muestre el SHA central. Si dispones de `methodology_context()`, puedes usar su respuesta completa para la misma revisión. Sin instalación, verifica el archivo en la revisión integrada aplicable del repositorio canónico.

Si no puedes verificar la procedencia y la revisión, detén las mutaciones e informa el motivo.

## Notas técnicas del proyecto

- Usa `docs/functional/Trabajo 3 web.pdf` para las reglas y `docs/mockups/approved/` para la interfaz. Conserva las maquetas originales.
- Mantén PHP sin framework, MySQL o MariaDB y recursos web nativos. Valida la entrega en Windows con Apache de XAMPP. Usa PDO con consultas preparadas, `password_hash`, `password_verify` y `htmlspecialchars`. Verifica los formularios y roles de administración en PHP.
