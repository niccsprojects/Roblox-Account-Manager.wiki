# Script Manager

Script Manager is RAM v4's built-in automation layer.

Use it when you want local automation without building a separate desktop app around RAM.

## Runtime model

- Language: **JavaScript**
- Execution: isolated Web Worker per script
- Failure isolation: one script crash does not take down the whole app

Each running script gets its own runtime state, UI elements, and log stream.

## Trust mode and permissions

This is the core safety model.

- New scripts start **untrusted** with all permission toggles **off**.
- Sensitive actions require both trust and explicit permission.
- If trust/permissions change, RAM stops the running script so the new policy takes effect immediately.

Permission toggles:

- Invoke commands
- HTTP requests
- WebSocket connections
- Window snapshot access
- Modal access
- Script settings access
- Custom UI access

Trust is required for:

- `ram.invoke(...)`
- `ram.http.*`
- `ram.ws.*`
- `ram.settings.set(...)`

## Script API (`ram.*`)

Core helpers:

- `ram.info()`, `ram.warn()`, `ram.error()`
- `ram.sleep(ms)`
- `ram.now()`

Command bridge:

- `ram.invoke(commandName, args)`
- Only an allowlisted set of runtime-safe commands is exposed.

Current invoke allowlist:

- `get_accounts`, `update_account`
- `launch_roblox`, `launch_multiple`
- `cmd_kill_roblox`, `cmd_kill_all_roblox`
- `get_presence`
- `start_botting_mode`, `stop_botting_mode`
- `start_web_server`, `stop_web_server`
- `start_nexus_server`, `stop_nexus_server`, `nexus_send_command`
- `get_theme`

Destructive maintenance commands such as script CRUD and encryption-password commands are intentionally blocked from scripts.

Window data:

- `ram.window.snapshot()`
- `ram.window.accounts()`
- `ram.window.selected()`

HTTP:

- `ram.http.request({...})`
- `ram.http.get(url, options?)`
- `ram.http.post(url, body?, options?)`

HTTP private-network guard:

- Local/private targets are blocked by default.
- Use `allowPrivateNetwork: true` only when you explicitly need localhost/LAN access.

WebSocket:

- `ram.ws.connect({ url, protocols?, allowPrivateNetwork? })`
- `ram.ws.send(connectionId, data)`
- `ram.ws.close(connectionId?, { code?, reason? })`
- `ram.ws.list()`
- `ram.ws.on((event) => { ... })`

WebSocket private-network guard follows the same policy as HTTP.

Modal:

- `ram.modal.alert(...)`
- `ram.modal.confirm(...)`
- `ram.modal.prompt(...)`
- `ram.modal.json(...)`

Script settings (script-scoped storage managed by RAM):

- `ram.settings.get(key, defaultValue?)`
- `ram.settings.set(key, value)`
- `ram.settings.all()`

Custom UI:

- `ram.ui.set(elements)`
- `ram.ui.patch(id, patch)`
- `ram.ui.clear()`
- `ram.ui.on((event) => { ... })`

## Minimal script example

```js
ram.info("Starting script");

const snapshot = await ram.window.snapshot();
ram.info("Selected users:", snapshot.selectedUserIds);

ram.ui.set([
  { id: "refresh", type: "button", text: "Refresh" },
  { id: "status", type: "badge", text: "Ready", tone: "success" },
]);

ram.ui.on(async (evt) => {
  if (evt.id === "refresh" && evt.action === "click") {
    const next = await ram.window.snapshot();
    ram.info("Accounts:", next.accounts.length);
  }
});
```

## Practical advice

- Keep one script focused on one job.
- Turn on only the permissions the script actually needs.
- Use script settings for endpoints, tokens, and intervals.
- Add reconnect/backoff logic for long-running loops.
