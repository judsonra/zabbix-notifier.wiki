# Limitations and troubleshooting

## Limitations

- The browser must be running. The interval is a requested schedule with no punctuality guarantee (suspend, power saving and browser throttling can delay queries).
- Problems that appear and resolve between two queries are not detected (only active problems are queried).
- The Opera, Vivaldi and Brave packages still need manual validation against a real server.

## Common issues

| Symptom | What to check |
| --- | --- |
| Authorization error when saving | Grant the server access permission when prompted. |
| URL error | Use `https://`, with no username, query or fragment. |
| HTTP/API error | Check the URL, the token, and that the user can access `problem.get`/`trigger.get`. |
| Badge shows `!` | The last query failed; see the message in the panel. The list is from the last successful query. |
| No notifications | Check Do Not Disturb, pause, the severity filter and the system notification permission. |
| "Host unavailable" | The token's user has no access to the trigger's host. |
