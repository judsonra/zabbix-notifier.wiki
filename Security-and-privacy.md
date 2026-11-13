# Security and privacy

- **Read-only:** uses `problem.get` and `trigger.get`; it never changes data in Zabbix.
- **HTTPS required.** The token is sent only to the configured API (`Authorization: Bearer`), without cookies, and **redirects are blocked**.
- The token is kept in the extension's local storage, not synced and without extra encryption, restricted to trusted contexts where the browser supports it.
- No telemetry and no external runtime libraries.
- Use a dedicated token from a user with minimal read permissions.
- Granted permissions can be revoked on the extension management page; revoke the token itself in Zabbix.
