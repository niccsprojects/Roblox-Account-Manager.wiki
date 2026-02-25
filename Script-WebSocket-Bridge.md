# Script WebSocket Bridge

This page is for the exact automation pattern many people ask for:

> "Post online account status to my Discord bot and let the bot choose who should go online/offline."

You can do this cleanly with Script Manager using HTTP + WebSocket.

## Architecture (recommended)

1. RAM Script runs locally.
2. Script connects to your local bot bridge service.
3. Script sends status payloads.
4. Bridge sends action payloads back (`launch`, `close`, etc).
5. Script executes RAM commands via `ram.invoke(...)`.

This keeps Discord logic outside RAM and keeps RAM focused on account operations.

Because RAM blocks private-network targets by default, local bridge URLs must opt in with `allowPrivateNetwork: true`.

## Why use WebSocket in this setup

- lower latency than polling
- cleaner command push from bot to RAM
- easier live status stream

Use HTTP as fallback for environments where WS is blocked.

## Suggested message contract

From RAM -> bridge:

```json
{
  "type": "status",
  "payload": {
    "sentAt": 1730000000000,
    "accounts": [],
    "selectedUserIds": [],
    "presenceByUserId": {},
    "launchedUserIds": []
  }
}
```

From bridge -> RAM:

```json
{
  "actions": [
    { "type": "launch", "userId": 123, "placeId": 987654321 },
    { "type": "close", "userId": 456 }
  ]
}
```

## Script template (WS-first with fallback)

```js
const wsEndpoint = await ram.settings.get("wsEndpoint", "ws://127.0.0.1:3847/ram");
const httpEndpoint = await ram.settings.get("endpoint", "http://127.0.0.1:3847/ram/bridge");
const authToken = await ram.settings.get("token", "");
const intervalMs = Number(await ram.settings.get("intervalMs", 5000));

let wsConnectionId = "";

async function runAction(action) {
  if (action.type === "launch" && typeof action.userId === "number") {
    await ram.invoke("launch_roblox", {
      userId: action.userId,
      placeId: Number(action.placeId || 0),
      jobId: String(action.jobId || ""),
      launchData: String(action.launchData || ""),
      followUser: false,
      joinVip: false,
      linkCode: "",
      shuffleJob: false,
    });
  }

  if (action.type === "close" && typeof action.userId === "number") {
    await ram.invoke("cmd_kill_roblox", { userId: action.userId });
  }
}

ram.ws.on(async (evt) => {
  if (evt.connectionId !== wsConnectionId) return;
  if (evt.event !== "message") return;
  if (!evt.json || !Array.isArray(evt.json.actions)) return;
  for (const action of evt.json.actions) {
    await runAction(action);
  }
});

try {
  const ws = await ram.ws.connect({
    url: wsEndpoint,
    allowPrivateNetwork: true,
  });
  wsConnectionId = ws.connectionId;
  ram.info("WS connected", wsConnectionId);
} catch (err) {
  ram.warn("WS connect failed, using HTTP fallback", err);
}

while (true) {
  try {
    const snapshot = await ram.window.snapshot();
    const payload = {
      sentAt: Date.now(),
      accounts: snapshot.accounts,
      selectedUserIds: snapshot.selectedUserIds,
      presenceByUserId: snapshot.presenceByUserId,
      launchedUserIds: snapshot.launchedUserIds,
    };

    if (wsConnectionId) {
      await ram.ws.send(wsConnectionId, { type: "status", payload });
    } else {
      const res = await ram.http.request({
        url: httpEndpoint + "/status",
        method: "POST",
        allowPrivateNetwork: true,
        headers: {
          "content-type": "application/json",
          ...(authToken ? { authorization: "Bearer " + authToken } : {}),
        },
        body: payload,
      });
      if (res.json && Array.isArray(res.json.actions)) {
        for (const action of res.json.actions) {
          await runAction(action);
        }
      }
    }
  } catch (err) {
    ram.error("Bridge loop error", err);
  }

  await ram.sleep(intervalMs);
}
```

## Production hardening tips

- Add reconnect backoff (`1s -> 2s -> 4s -> ... max 30s`).
- Add dedupe IDs on actions to avoid replay.
- Add command allowlist in bridge server.
- Validate `userId/placeId` types before invoking.
- Keep a clear audit log for who requested what action.
- Require and verify a signed token on bridge requests.

## Permissions needed in RAM script

- Trusted mode: **ON**
- Allow Invoke: **ON**
- Allow WebSocket: **ON**
- Allow HTTP: **ON** (for fallback)
- Allow Window: **ON**
- Allow Settings: **ON** (if script reads endpoint config)

Remember: scripts start with permissions OFF, so enable these toggles explicitly for bridge scripts.
