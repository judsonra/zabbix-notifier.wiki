# Configuración

Abra el icono de la extensión y use **Configuración**.

## Conexión

| Campo | Descripción |
| --- | --- |
| **URL de Zabbix** | URL de la interfaz web, con subdirectorio si existe, p. ej. `https://servidor.ejemplo/zabbix/`. Debe ser **HTTPS** con certificado de confianza, sin usuario/contraseña, query ni fragmento. Sufijos como `index.php` o `zabbix.php` se normalizan. Viene en blanco. |
| **Token de API** | Token de un usuario con lectura de los hosts y de las APIs `problem.get` y `trigger.get`. El monitoreo respeta los permisos de ese usuario. |
| **Intervalo de consulta** | 30, 45 o 60 segundos. |

**Probar y guardar conexión** valida las credenciales y los permisos antes de reemplazar la conexión anterior; una conexión inválida nunca sustituye a una que funciona. Al editar, introduzca el token de nuevo.

**Desconectar y borrar token** elimina la configuración local (no revoca el token en el servidor).

## Severidades de los problemas

Selecciona qué niveles se usan en la consulta, la lista, el contador y las notificaciones: No clasificado, Información, Advertencia, Media, Alta y Desastre. Todas vienen seleccionadas y debe quedar al menos una. Los cambios se guardan automáticamente, sin reintroducir el token. Cambiar el filtro no genera notificaciones retroactivas.

## Mostrar problemas suprimidos

Desactivado por defecto: los problemas suprimidos quedan fuera de la lista, del contador y de las notificaciones. Al activarlo, se incluyen y se identifican como **Suprimido**. También se guarda automáticamente.

## Permisos del navegador

- Acceso al servidor Zabbix indicado (se solicita al guardar).
- Notificaciones del sistema operativo.
