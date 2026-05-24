# Security

WSL Chrome Bridge connects an AI coding tool running in WSL to a Windows Chrome debug profile through Chrome DevTools MCP. Treat that as a powerful local debugging capability.

## What The Bridge Does

- starts or connects to a Windows Chrome instance with remote debugging enabled
- uses a dedicated Chrome profile for AI browser work
- lets Codex or Claude Code use Chrome DevTools MCP tools when configured

## What The Bridge Does Not Do

- bypass CAPTCHA
- bypass 2FA
- bypass logins
- bypass paywalls
- bypass website anti-bot systems
- collect your cookies or passwords for the seller
- require your everyday Chrome profile

## Recommended Profile Practice

Use the dedicated debug profile:

```text
%LOCALAPPDATA%\ChromeDevtoolsMcpProfile
```

Do not use your everyday Chrome profile unless you understand the risk. A dedicated profile keeps AI browser work separated and makes it easier to clear or reset the environment.

## Remote Debugging Port

The Chrome DevTools endpoint should be reachable from your local WSL environment. Do not expose the remote debugging port to untrusted networks.

If your firewall, VPN, or corporate endpoint policy blocks this behavior, follow your local security rules.

## Reporting Security Issues

If you believe WSL Chrome Bridge has a security issue, open a GitHub issue with non-sensitive reproduction details, or contact the seller through Gumroad.

Do not include:

- passwords
- cookies
- tokens
- private browser data
- screenshots containing secrets
