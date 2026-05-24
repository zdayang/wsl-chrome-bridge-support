# Troubleshooting

Use this checklist when Codex or Claude Code cannot control Windows Chrome from WSL.

## 1. Confirm You Are In WSL2

Run:

```bash
uname -a
```

You should be inside WSL2, not a native Windows shell and not a remote Linux server.

## 2. Confirm Windows Chrome Is Installed

From Windows, install Google Chrome if it is missing:

https://www.google.com/chrome/

From WSL, confirm that PowerShell can locate Chrome:

```bash
powershell.exe -NoProfile -Command "Get-Command chrome.exe -ErrorAction SilentlyContinue"
```

If that returns nothing, Chrome may not be installed, or it may not be discoverable from the current Windows PATH.

## 3. Use A Dedicated Debug Profile

Do not use your everyday Chrome profile for remote debugging. Start Windows Chrome with a separate profile:

```powershell
chrome.exe --remote-debugging-address=0.0.0.0 --remote-debugging-port=9222 --user-data-dir="%LOCALAPPDATA%\ChromeDevtoolsMcpProfile"
```

Why this matters:

- it keeps AI browser work separate from everyday browsing
- it avoids relying on default-profile remote debugging behavior
- it lets you sign in once inside the AI/debug profile and reuse that session later

## 4. Test The Debug Endpoint From WSL

In WSL, run:

```bash
curl http://127.0.0.1:9222/json/version
```

If it returns JSON, WSL can reach Windows Chrome on that address.

If it fails, try the Windows host or gateway IP. Common checks:

```bash
ip route | awk '/default/ {print $3}'
grep nameserver /etc/resolv.conf
```

Then test:

```bash
curl http://WINDOWS_HOST_OR_GATEWAY_IP:9222/json/version
```

WSL mirrored networking often works with `127.0.0.1`. Older or NAT-based WSL networking may require the Windows host or gateway IP.

## 5. Check Windows Firewall Or Security Software

If Chrome is running with the debug port but WSL cannot reach it, check:

- Windows Defender Firewall
- VPN software
- corporate endpoint protection
- local security policies
- whether another process already uses the debug port

The bridge can choose reachable endpoints, but it cannot override firewall or endpoint security policy.

## 6. Confirm Node And NPM Access In WSL

Chrome DevTools MCP is distributed through npm. Check:

```bash
node --version
npm --version
npx --version
```

Then confirm npm can reach the package:

```bash
npx -y chrome-devtools-mcp@latest --help
```

If this fails, fix Node/npm/network access in WSL before debugging Codex or Claude Code.

## 7. Restart The AI Tool After MCP Config Changes

Codex and Claude Code usually need a restart or MCP reload after config changes. If Chrome is reachable but tools do not appear:

- restart Codex or Claude Code
- confirm the config is in the correct user or project location
- verify that the command path does not contain a literal unexpanded `~`

## 8. Chrome Opens When The AI Tool Starts

Chrome should not open just because Codex or Claude Code starts. It should open only when a browser task needs it.

If Chrome opens immediately on startup:

- check whether the MCP wrapper eagerly starts Chrome
- check whether the AI tool is probing the MCP server in a way that triggers browser launch
- update to the latest paid package version if you are using an older build

## 9. The AI Tool Uses Another Browser Skill Instead

If Claude Code or Codex keeps using another browser tool, add the optional default-routing instructions only after you are comfortable with the bridge.

Project-level defaults are safer than global defaults. Use global defaults only if you want browser tasks across projects to prefer WSL Chrome Bridge.

## 10. Still Stuck?

Open an issue with:

- Windows version
- WSL version
- Codex or Claude Code version
- whether `curl http://127.0.0.1:9222/json/version` works
- whether a gateway IP works
- the MCP config snippet you used, with secrets removed
- the exact error message

Do not paste passwords, cookies, tokens, or private browsing data.
