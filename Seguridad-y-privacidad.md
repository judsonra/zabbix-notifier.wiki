# Seguridad y privacidad

- **Solo lectura:** usa `problem.get` y `trigger.get`; nunca modifica datos en Zabbix.
- **HTTPS obligatorio.** El token se envía solo a la API configurada (`Authorization: Bearer`), sin cookies, y las **redirecciones están bloqueadas**.
- El token se guarda en el almacenamiento local de la extensión, sin sincronización y sin cifrado adicional, restringido a contextos de confianza cuando el navegador lo admite.
- Sin telemetría y sin bibliotecas externas en tiempo de ejecución.
- Use un token dedicado, de un usuario con los mínimos permisos de lectura.
- Los permisos concedidos pueden revocarse en la página de gestión de la extensión; el token debe revocarse en el propio Zabbix.
