# Web API

RAM includes a local HTTP API for external tools.

This is great for dashboards, local bots, or orchestration scripts, but it should be configured carefully.

## Enable it

1. Open `Settings -> Developer` and enable Web Server.
2. Open `Settings -> WebServer`.
3. Set a password.
4. Enable only the permissions you need (`GetAccounts`, `LaunchAccount`, etc).
5. Keep external connections disabled unless required.

## Endpoint style

RAM supports legacy and v2 style endpoints. Typical examples:

- `/GetAccounts`
- `/v2/GetAccounts`
- `/LaunchAccount`
- `/v2/LaunchAccount`

## Recommended request pattern

- Send password where required.
- Use short timeouts.
- Retry carefully for transient errors.
- Log both request and response in your integration.

## Typical use cases

- Sync account list to a local panel
- Trigger launch/close actions from another app
- Pull account metadata for automation decisions

## Security checklist

- [ ] Password set and not trivial
- [ ] Only required permissions enabled
- [ ] External connections disabled when not needed
- [ ] Local firewall rules verified

## Basic example (JavaScript)

```js
const baseUrl = "http://127.0.0.1:7963";
const password = "your-password";

async function getAccounts() {
  const url = new URL(baseUrl + "/v2/GetAccountsJson");
  url.searchParams.set("Password", password);
  const res = await fetch(url, { method: "GET" });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();
}
```

## Troubleshooting quick hits

- `connection refused`: server not running or wrong port
- `failed password`: mismatch or missing password parameter
- empty data: relevant permission toggle is off
