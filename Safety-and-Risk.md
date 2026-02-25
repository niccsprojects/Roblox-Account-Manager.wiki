# Safety and Risk

RAM can do powerful things. That is useful, but it also means mistakes can hurt fast.

## Never share these

- `.ROBLOSECURITY` cookies
- raw auth tickets
- generated `rbx-player` links

If somebody asks for those, treat it as account takeover risk.

## High-risk features

- **Web API** with broad permissions
- **External Web Server connections**
- **Trusted scripts** with `invoke/http/websocket` access
- **Nexus control** if exposed beyond localhost

## Trusted script model (important)

RAM has two script states:

- **Untrusted**: read-focused behavior only
- **Trusted**: can call command APIs and network features

Do not trust scripts just because they "look clean". Read them line by line.

Also note:

- Script permissions default to OFF.
- `ram.invoke(...)` is allowlisted; scripts cannot call every internal command.

## Safer defaults

- Keep servers bound to `127.0.0.1` unless you really need LAN access.
- Use strong passwords for API endpoints.
- Enable only permissions a script actually needs.
- Keep a private allowlist of scripts you trust.

## Before running a new integration

1. Run it on one low-value account first.
2. Watch logs in real time.
3. Confirm expected command payloads.
4. Confirm shutdown and reconnect behavior.
5. Only then apply it to all accounts.

## If you think something leaked

1. Revoke old tokens/cookies immediately.
2. Rotate any API passwords/secrets.
3. Disable Web API and Scripts temporarily.
4. Audit `RAMSettings.ini` and running automation.
