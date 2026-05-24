# WSL Chrome Bridge Support

Support docs for WSL Chrome Bridge, a paid installable Skill that lets Codex or Claude Code running inside WSL2 control Windows host Chrome through Chrome DevTools MCP.

Product page: https://mindstructor.gumroad.com/l/wsl-chrome-bridge

## What Problem This Solves

AI coding tools often run inside WSL, while your real logged-in browser lives on the Windows host. That split can cause browser automation to:

- open a fresh Linux browser instead of Windows Chrome
- lose your normal browser login state
- fail to reach the Chrome DevTools endpoint from WSL
- load MCP config in the wrong Codex or Claude Code context
- launch Chrome too early or repeatedly when an MCP server starts

WSL Chrome Bridge packages the WSL-to-Windows Chrome setup into an installable Skill with launcher scripts, MCP configuration examples, troubleshooting docs, and optional default-routing instructions.

## Who It Is For

- Developers using Codex inside WSL2 on Windows
- Developers using Claude Code inside WSL2 on Windows
- People trying to make `chrome-devtools-mcp` work from WSL
- Frontend developers who want screenshots, DOM snapshots, console logs, and network debugging from their AI coding agent
- Users who want a dedicated persistent Chrome profile for AI-assisted browser work

## What Is Included In The Paid Package

- `wsl-chrome-mcp-browser` Skill for Codex and Claude Code
- Chrome DevTools MCP launcher for Windows Chrome from WSL
- Codex configuration example
- Claude Code MCP configuration example
- Install instructions designed to be followed by the AI coding tool
- Testing checklist and failure-case guidance
- Optional default-routing snippets for `AGENTS.md` and `CLAUDE.md`

The paid package does not bypass logins, CAPTCHA, 2FA, paywalls, or anti-bot systems. It connects your AI tool to a Chrome debug profile you control.

## Manual Setup Checklist

If you want to wire the idea manually, the core shape is:

1. Start Windows Chrome with a dedicated debug profile.

```powershell
chrome.exe --remote-debugging-address=0.0.0.0 --remote-debugging-port=9222 --user-data-dir="%LOCALAPPDATA%\ChromeDevtoolsMcpProfile"
```

2. From WSL, confirm that the endpoint is reachable.

```bash
curl http://127.0.0.1:9222/json/version
```

3. If `127.0.0.1` does not work, test the Windows host or gateway IP from WSL.

4. Configure Chrome DevTools MCP to connect to the reachable browser URL.

5. Restart Codex or Claude Code so MCP tools are reloaded.

The paid package exists for users who want this setup packaged, documented, and integrated with Codex and Claude Code Skill instructions.

## Quick Post-Install Test

After installation, ask your AI coding tool:

```text
Use the WSL Chrome Bridge to open Google in Windows Chrome and search for "latest AI news".
```

The expected result is that the AI tool uses Windows host Chrome through Chrome DevTools MCP, not a separate Linux browser.

## License Options

- Standard License: $9.99, includes WSL Chrome Bridge v1.x, install docs, and compatibility fixes for this major version.
- Supporter License: $19.99, includes everything in Standard plus future major version upgrades.

Refund policy: 7-day money back guarantee.

## Support Boundaries

This support repo can help with:

- WSL-to-Windows Chrome endpoint checks
- Codex and Claude Code MCP setup questions
- dedicated Chrome debug profile behavior
- common install and restart issues
- buyer troubleshooting for the paid package

It cannot fix every local firewall, VPN, corporate endpoint protection, Windows policy, broken npm install, or unrelated Chrome DevTools MCP issue.

## Links

- Buy WSL Chrome Bridge: https://mindstructor.gumroad.com/l/wsl-chrome-bridge
- Troubleshooting: ./TROUBLESHOOTING.md
- FAQ: ./FAQ.md
- Security notes: ./SECURITY.md
