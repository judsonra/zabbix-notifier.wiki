# Funciones

## Barra de controles

De izquierda a derecha:

| Control | Efecto |
| --- | --- |
| **Iniciar/detener verificaciones automáticas** | Pausa o reanuda las consultas periódicas. En pausa, la lista anterior sigue visible. Al reanudar, se carga la lista actual sin notificaciones retroactivas. |
| **Actualizar ahora** | Consulta manual, incluso en pausa, sin reactivar las automáticas. |
| **No molestar** | Sigue consultando y actualizando la lista y el contador, pero bloquea nuevas notificaciones. Los eventos vistos en ese período no se notifican después. No elimina notificaciones ya mostradas. |
| **Configuración** | Abre/cierra la conexión y los filtros. |

La pausa y No molestar se guardan localmente y se mantienen al reabrir el panel o reiniciar el navegador. Valores iniciales: verificaciones activas y No molestar desactivado.

## Lista y contador

- Lista de **problemas activos** con host, severidad y hora.
- El icono muestra el número de problemas activos. `!` indica fallo en la consulta; la lista anterior permanece, marcada como posiblemente desactualizada.

## Notificaciones

- La primera consulta muestra los problemas existentes **sin** notificarlos; las siguientes notifican solo los nuevos.
- Varios problemas simultáneos generan **una** notificación-resumen (la lista contiene todos).
- Al hacer clic en una notificación o en un elemento de la lista se abren los detalles del evento en Zabbix (`tr_events.php`). La interfaz web puede pedir su inicio de sesión normal; el token de la extensión no autentica la sesión web.

## Idiomas

Portugués de Brasil (predeterminado), inglés y español, según el idioma del navegador (alternativa: pt-BR). Los mensajes de error devueltos por la API de Zabbix permanecen en el idioma del servidor.
