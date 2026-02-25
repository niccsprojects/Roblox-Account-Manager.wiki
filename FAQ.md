# FAQ

## Is RAM v4 stable?

It is usable, but still under active development. Expect occasional behavior changes across beta releases.

## Can I use this with Discord bot automation?

Yes. The recommended pattern is:

- Script Manager in RAM
- local bridge service for Discord bot logic
- HTTP/WebSocket between RAM and bridge

See [Script WebSocket Bridge](Script-WebSocket-Bridge).

## What language should I write scripts in?

JavaScript. It is the built-in runtime and the best fit for network and async orchestration.

## Why does untrusted mode block my script?

By design. Untrusted mode is safety-first and blocks high-risk actions.

Enable trusted mode only for scripts you have reviewed.

## Can scripts open their own UI?

Yes. Scripts can define UI elements through `ram.ui.*` and react to UI events with `ram.ui.on(...)`.

## Can scripts call all RAM commands?

No.

`ram.invoke(...)` is intentionally allowlisted to runtime-safe commands (account actions, launch/close, presence, botting/web server/nexus controls, theme).

Script CRUD and other high-impact maintenance commands are blocked from scripts.

## Can I expose RAM to other devices on my LAN?

Yes, but do it carefully. Use strong passwords, strict endpoint permissions, and firewall rules.

## Where should I report bugs?

Use GitHub Issues on the project repository and include:

- what you tried
- what you expected
- what happened instead
- relevant logs and screenshots
