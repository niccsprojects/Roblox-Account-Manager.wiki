# Troubleshooting

If something breaks, this page is your fast triage list.

## Launch issues

### Accounts do not launch

Check:

- account is valid
- `Place ID` is set
- Roblox client is not stuck in a dead process state
- required mode settings (Multi Roblox, etc) are configured correctly

### Multi Roblox fails

- close all Roblox processes
- relaunch RAM
- try one account first, then scale back up

## Web API issues

### `connection refused`

- server not running
- wrong port
- binding mismatch

### password/permission failures

- wrong password parameter
- endpoint permission disabled in WebServer settings

## Script issues

### Script runs but does nothing

- check if script is **enabled**
- check trust state (trusted vs untrusted)
- check permission toggles
- open log tab and read from top

### `Permission denied` errors

- action requires a toggle you did not enable
- some actions also require trusted mode

### WebSocket does not connect

- verify `ws://` or `wss://` URL
- confirm bridge server is actually listening
- confirm firewall/local proxy is not blocking

## Nexus issues

### No account connection appears

- confirm client query params are correct
- confirm account exists in RAM list
- confirm Nexus server is started

## Performance issues

- reduce number of concurrent launches
- reduce script loop frequency
- disable heavy polling where websocket push is possible
- clear old logs periodically

## Last resort sanity reset

1. Stop RAM.
2. Backup your data files.
3. Start RAM with minimal settings.
4. Re-enable advanced features one by one.
