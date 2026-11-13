# Features

## Toolbar

From left to right:

| Control | Effect |
| --- | --- |
| **Start/Stop automatic checks** | Pauses or resumes periodic polling. While paused, the previous list stays visible. On resume, the current list is loaded without retroactive notifications. |
| **Refresh now** | Manual query, even while paused, without re-enabling automatic checks. |
| **Do Not Disturb** | Keeps polling and updating the list and counter, but blocks new notifications. Events seen during that time are not notified later. Notifications already shown are not removed. |
| **Settings** | Opens/closes the connection and filter settings. |

Pause and Do Not Disturb are stored locally and kept when the panel is reopened or the browser restarts. Defaults: checks active, Do Not Disturb off.

## List and counter

- **Active problems** list with host, severity and time.
- The toolbar badge shows the number of active problems. `!` means the query failed; the previous list remains, marked as possibly outdated.

## Notifications

- The first query shows existing problems **without** notifying; later queries notify only new ones.
- Several simultaneous problems produce **one** summary notification (the list contains all of them).
- Clicking a notification or a list item opens the event details in Zabbix (`tr_events.php`). The web interface may ask for your normal login; the extension token does not authenticate the web session.

## Languages

Brazilian Portuguese (default), English and Spanish, following the browser language (fallback: pt-BR). Error messages returned by the Zabbix API stay in the server's language.
