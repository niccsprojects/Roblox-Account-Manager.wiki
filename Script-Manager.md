# Script Manager

Script Manager is the built-in automation layer in RAM v4.

It is meant for advanced users who want to automate account flows without maintaining a separate app for every idea.

## Language

- Runtime language: **JavaScript**
- Execution model: isolated worker per running script

Each script has its own runtime and log stream. If one script crashes, it does not take down the whole UI.

## Trust mode and permissions

This is the most important concept.

- **Untrusted script**: cannot use high-risk operations.
- **Trusted script**: can use command calls + network features (if permission toggles are enabled).

Permission toggles:

- Invoke Rust commands
- HTTP requests
- WebSocket connections
- Window snapshot access
- Modal access
- Script settings access
- Custom UI access

Trust + permission must both allow an action.

## Script API (`ram.*`)

Core helpers:

- `ram.info()`, `ram.warn()`, `ram.error()`
- `ram.sleep(ms)`
- `ram.now()`

Command API:

- `ram.invoke(commandName, args)`

Window data API:

- `ram.window.snapshot()`
- `ram.window.accounts()`
- `ram.window.selected()`

HTTP API:

- `ram.http.request({...})`
- `ram.http.get(url, options?)`
- `ram.http.post(url, body?, options?)`

WebSocket API:

- `ram.ws.connect({ url, protocols? })`
- `ram.ws.send(connectionId, data)`
- `ram.ws.close(connectionId?, { code?, reason? })`
- `ram.ws.list()`
- `ram.ws.on((event) => { ... })`

Modal API:

- `ram.modal.alert(...)`
- `ram.modal.confirm(...)`
- `ram.modal.prompt(...)`
- `ram.modal.json(...)`

Script settings API (namespaced under `Script.<scriptId>`):

- `ram.settings.get(key, defaultValue?)`
- `ram.settings.set(key, value)`
- `ram.settings.all()`

Custom UI API:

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

## Operating advice

- Keep scripts focused. One script should do one job well.
- Use script-scoped settings for endpoints/tokens/intervals.
- Keep logs readable and actionable.
- Fail loudly but recover cleanly.

## Common mistakes

- Trusting imported scripts too quickly
- Overusing broad invoke calls when one specific command would do
- Building loops without backoff
- Not handling socket close/error events
