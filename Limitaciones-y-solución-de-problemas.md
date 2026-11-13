# Limitaciones y solución de problemas

## Limitaciones

- El navegador debe estar en ejecución. El intervalo es una programación solicitada, sin garantía de puntualidad (suspensión, ahorro de energía y límites del navegador pueden retrasar las consultas).
- Los problemas que aparecen y se resuelven entre dos consultas no se detectan (solo se consultan problemas activos).
- Los paquetes de Opera, Vivaldi y Brave aún necesitan validación manual con un servidor real.

## Problemas comunes

| Síntoma | Qué verificar |
| --- | --- |
| Error de autorización al guardar | Conceda el permiso de acceso al servidor cuando se solicite. |
| Error de URL | Use `https://`, sin usuario, query ni fragmento. |
| Error de HTTP/API | Revise la URL, el token y que el usuario tenga acceso a `problem.get`/`trigger.get`. |
| El contador muestra `!` | Falló la última consulta; vea el mensaje en el panel. La lista es la de la última consulta correcta. |
| Sin notificaciones | Revise No molestar, la pausa, el filtro de severidades y el permiso de notificaciones del sistema. |
| "Host no disponible" | El usuario del token no tiene acceso al host del trigger. |
