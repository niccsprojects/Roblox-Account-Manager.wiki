# Nexus Account Control

Nexus is RAM's account-control websocket layer.

It is designed for command routing and live connection state between RAM and client-side control flows.

## What it does well

- Tracks account connection state
- Routes commands to online clients
- Exposes live logs/events in RAM UI

## Connection model

Nexus websocket clients connect with query metadata (account identifiers) and then exchange text messages.

From the server side, RAM tracks:

- online/offline state
- last ping
- current job/server metadata
- command-ready status

## Practical usage

- Use Nexus when you need command-style control over connected clients.
- Use Web API when you need plain HTTP request/response automation.
- Use Script Manager when you want RAM-native logic with UI, settings, and logs.

Many setups use all 3 together.

## Safety reminders

- Keep Nexus local where possible.
- Do not expose Nexus blindly to public networks.
- Validate all external command payloads.

## Typical workflow

1. Start Nexus server in RAM.
2. Confirm connections appear in Nexus dialog.
3. Send a simple no-risk test command.
4. Watch returned logs/events.
5. Scale up only after stable behavior.
