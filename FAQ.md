# FAQ

## Is WSL Chrome Bridge free?

No. It is a paid Gumroad package. This public repository provides support docs, troubleshooting notes, and a public place for buyer questions.

Product page: https://mindstructor.gumroad.com/l/wsl-chrome-bridge

## Does this include the paid Skill source code?

No. This support repo intentionally does not include the paid package contents. Buyers receive the zip through Gumroad.

## Does it support Codex?

Yes. The paid package includes a Codex Skill and a Codex MCP config example.

## Does it support Claude Code?

Yes. The paid package includes a Claude Code Skill and a Claude Code MCP config example.

## Does Chrome need remote debugging enabled?

Yes. Chrome DevTools MCP needs a Chrome instance with remote debugging enabled. WSL Chrome Bridge uses a dedicated Windows Chrome debug profile instead of your everyday default profile.

## Why use a dedicated Chrome profile?

A dedicated profile is safer and more predictable:

- AI browser work is separated from everyday browsing
- login state can persist inside the AI/debug profile
- Chrome remote-debugging behavior is less fragile than using the normal default profile

The default profile path is:

```text
%LOCALAPPDATA%\ChromeDevtoolsMcpProfile
```

## Does it work with WSL mirrored networking and NAT networking?

The package is designed to work with both. Mirrored networking often allows `127.0.0.1`. NAT-based WSL networking may require the Windows host or gateway IP.

Firewall, VPN, or corporate endpoint restrictions may still block the debug port.

## Will this use my normal Chrome cookies?

No. It uses a dedicated debug profile by default. If you need a logged-in session, sign in once inside that dedicated Chrome window.

## Does it bypass CAPTCHA or 2FA?

No. It does not bypass CAPTCHA, 2FA, consent gates, paywalls, anti-bot systems, or website security controls.

## Why does my AI tool not see the browser tools?

Common causes:

- MCP config is in the wrong Codex or Claude Code location
- the AI tool was not restarted after config changes
- `npx` or npm access is broken in WSL
- the Chrome debug endpoint is unreachable from WSL
- the MCP command path contains an unexpanded `~`

Start with `TROUBLESHOOTING.md`.

## What is the refund policy?

7-day money back guarantee through Gumroad.

## What should I include in a support issue?

Include:

- Windows version
- WSL version
- Codex or Claude Code version
- whether the Chrome debug endpoint works from WSL
- exact error output
- relevant config snippets with secrets removed

Do not include passwords, cookies, session tokens, or private browsing data.
