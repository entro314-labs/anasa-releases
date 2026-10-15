# Security policy

Anasa is a local-first desktop app: your notes are Markdown files in a folder you choose, and
nothing leaves your machine unless you switch on an online feature (Anasa AI, a bring-your-own-key
provider, capture sync or end-to-end encrypted vault sync). The things we most want to hear about
are therefore ways that content or the secrets protecting it - API keys, the licence, the vault
encryption key, all kept in the system keychain - could reach someone else: through the app's
webview (script injection from note content, a crafted import, a malicious link or embed), its
native commands, the updater (a release or update not signed with our key), the MCP server it
exposes to other apps, or our sync and AI servers.

## Reporting a vulnerability

Please report privately, not in a public issue:

- [Open a private security advisory](https://github.com/entro314-labs/anasa-releases/security/advisories/new) on this repository, or
- email **hey@anasa.md** (also listed in [security.txt](https://anasa.md/.well-known/security.txt)).

Include the Anasa version, your operating system, and the steps to reproduce. We will acknowledge
your report, keep you informed while we fix it, and credit you in the release notes if you wish.

Only the latest release is supported with security fixes - the in-app updater (or your package
manager) brings it.
