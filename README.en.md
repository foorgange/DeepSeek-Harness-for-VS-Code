# DeepSeek Harness for VS Code

foorgange's personal fork: use DeepSeek Harness in VS Code, with editor-tab chat, `@dsh`, two-way sync with the web UI, and turn-level Git rollback.

<p align="center">
  <a href="README.md">简体中文</a> | <a href="README.en.md">English</a>
</p>

<p align="center">
  <img src="media/icon.svg" width="72" height="72" alt="DeepSeek Harness for VS Code">
</p>

<p align="center">
  <a href="https://github.com/foorgange/DeepSeek-Harness-for-VS-Code/releases"><img src="https://img.shields.io/badge/version-0.12.6-2563EB?style=flat-square&labelColor=555555" alt="Version: 0.12.6"></a>
  <a href="https://marketplace.visualstudio.com/items?itemName=foorgange.dsh-vscode-pro"><img src="https://img.shields.io/badge/VS%20Code-%5E1.90.0-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white" alt="VS Code: ^1.90.0"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-22C55E?style=flat-square" alt="License: MIT"></a>
  <a href="https://github.com/foorgange/DeepSeek-Harness-for-VS-Code"><img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-181717?style=flat-square" alt="Platform: Windows, macOS, Linux"></a>
</p>

<p align="center">
  <a href="#installation">Installation</a> ·
  <a href="#features">Features</a> ·
  <a href="#compatibility-and-settings">Compatibility</a> ·
  <a href="#development">Development</a> ·
  <a href="#changelog">Changelog</a> ·
  <a href="#related-links">Related links</a>
</p>

> **Fork notice**
>
> This repository is a personal fork of [NEXTINDIE/DeepSeek-Harness-for-VS-Code](https://github.com/NEXTINDIE/DeepSeek-Harness-for-VS-Code), not the upstream main repository. It contains personal customizations on top of the original; some changes have been contributed upstream via PRs #3–#6.
>
> Contributor stats may look unusual in the fork network; see [Insights → Contributors](https://github.com/foorgange/DeepSeek-Harness-for-VS-Code/graphs/contributors) for the full record.

## Features

| Capability | Description |
|---|---|
| **Session UI** | The sidebar manages sessions per workspace, with search and collapsing; each session can open independently in an editor tab |
| **Native Chat participant** | Type `@dsh` in the VS Code native Chat panel; supports `/new`, `/session <ID>`, and `/preset <name>` |
| **Two-way web sync** | Syncs session history, models, reasoning levels, permission presets, workspaces, and task progress |
| **Turn-level Git rollback** | Restores the workspace from checkpoints, shows per-file diffs first, and supports `/undo`, `/redo`, `/checkpoints` |
| **Settings panel** | Six tabs: General, Models, Agent presets, Plugins, Skills, and Server; synced with the web settings |
| **Other capabilities** | Generate SCM commit messages, interject while running, live queue, long-history replay, Chinese/English UI, and reduced-motion support |

## Installation

### Option 1: VS Code Marketplace

Search for `DeepSeek Harness` in the Extensions view, published by `foorgange`; or open the [Marketplace page](https://marketplace.visualstudio.com/items?itemName=foorgange.dsh-vscode-pro) directly.

### Option 2: Install a VSIX

Download the latest `.vsix` from [Releases](https://github.com/foorgange/DeepSeek-Harness-for-VS-Code/releases), then choose:

VS Code → Extensions → `...` in the top-right corner → **Install from VSIX...**.

### Requirements

- VS Code `^1.90.0`
- A working DeepSeek Harness server
- The extension tries to start `dsh web` automatically; when `dsh` is not found, it falls back to `npx --yes @deepseek-ai/dsh@latest`

## Usage

1. Open a folder; the extension uses it as the DSH workspace.
2. Click the DeepSeek Harness icon in the activity bar or secondary sidebar, and use `+` to create a session.
3. Chat in the editor tab, or type `@` in the native Chat panel and select `dsh`.
4. Click the gear button to open the settings panel and switch languages or manage models, presets, and plugins.

## Keyboard shortcuts

| Action | Shortcut |
|---|---|
| Send a message | `Enter`; `Shift+Enter` for a new line |
| Interject and interrupt the current turn | `Ctrl+Enter`, or `Cmd+Enter` on macOS |
| Stop the reply | Button on the right side of the input box |

## Compatibility and settings

The extension supports two generations of the dsh protocol and selects one automatically via capability detection:

- **dsh 0.1.1**: dot-style routing, `events.mux` and `events.host`, no authentication.
- **dsh 0.1.5+**: slash-style routing, a single multiplexed `remote.mux` stream, and `/api` routes that require a browser session cookie.

Normally no configuration changes are needed; use the following settings only for troubleshooting:

| Setting | Description |
|---|---|
| `dsh.protocol` | Defaults to `auto`, which detects the protocol the server actually supports; can be forced to `legacy` or `modern` |
| `dsh.deriveAuthFromCredentials` | Enabled by default. When the server is started from an external terminal, reads only the `client-connection/browser-session` record from `<DSH_HOME>/.credentials.yaml` and issues a cookie for local loopback addresses; the cookie is sent only to the same local server. When disabled, the file is not read |
| `dsh.authToken` | Advanced troubleshooting option; manually specifies the full browser session cookie, overriding other authentication methods. Leave empty for normal use |

## Development

Requires Node.js and npm:

```bash
npm install
npm run typecheck
npm test
npm run build
npm run package
```

`npm run package` builds the extension and outputs the `.vsix` to `Releases/`.

## Changelog

<details>
<summary>Expand recent updates</summary>

| Version | Main changes |
|---|---|
| **0.12.6** | Protocol detection now uses multiple candidate endpoints, avoiding false negatives when a single endpoint is renamed; gateway errors include the method name; added offline tests for protocol detection |
| **0.12.5** | Supports dsh 0.1.5 while retaining dsh 0.1.1; adds dual-protocol auto-detection, local cookie derivation, and manual authentication settings; fixes compatibility issues in session following, connection retries, and checkpoints |

See [CHANGELOG.md](CHANGELOG.md) for the full record.

</details>

## Related links

- [Fork repository](https://github.com/foorgange/DeepSeek-Harness-for-VS-Code)
- [Upstream repository](https://github.com/NEXTINDIE/DeepSeek-Harness-for-VS-Code)
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)
- [Marketplace](https://marketplace.visualstudio.com/items?itemName=foorgange.dsh-vscode-pro)
- [Releases](https://github.com/foorgange/DeepSeek-Harness-for-VS-Code/releases)
- [Upstream pull requests](https://github.com/NEXTINDIE/DeepSeek-Harness-for-VS-Code/pulls)

## License

[MIT License](LICENSE)
