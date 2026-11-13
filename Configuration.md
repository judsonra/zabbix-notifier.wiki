# Configuration

Open the extension icon and use **Settings**.

## Connection

| Field | Description |
| --- | --- |
| **Zabbix URL** | URL of the web interface, including a subdirectory if any, e.g. `https://server.example/zabbix/`. Must be **HTTPS** with a trusted certificate, with no username/password, query or fragment. Suffixes such as `index.php` or `zabbix.php` are normalized. Blank by default. |
| **API token** | Token of a user with read access to the hosts and to the `problem.get` and `trigger.get` APIs. Monitoring respects that user's permissions. |
| **Polling interval** | 30, 45 or 60 seconds. |

**Test and save connection** validates the credentials and permissions before replacing the previous connection; an invalid connection never overwrites a working one. When editing, enter the token again.

**Disconnect and delete token** removes the local configuration (it does not revoke the token on the server).

## Problem severities

Selects which levels are used by the query, the list, the counter and notifications: Not classified, Information, Warning, Average, High and Disaster. All are selected by default and at least one must remain selected. Changes are saved automatically, without re-entering the token. Changing the filter does not trigger retroactive notifications.

## Show suppressed problems

Off by default: suppressed problems are left out of the list, the counter and notifications. When on, they are included and labeled **Suppressed**. Also saved automatically.

## Browser permissions

- Access to the Zabbix server you entered (requested when saving).
- Operating-system notifications.
