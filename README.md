# PDD Manager — VS Code Extension

Distribution repository for the **PDD Manager** VS Code extension.

PDD Manager orchestrates [Prompt-Driven Development](https://github.com/promptdriven/pdd)
workflows from inside your editor — asset and dev-unit discovery, dependency
tracking, staleness detection, and running `pdd` jobs from a queue.

Releases live under [**Releases**](../../releases). This repository holds the
packaged extension only; there is no source here.

## Install

1. Download the `.vsix` for your platform from the
   [latest release](../../releases/latest).
2. Install it:
   - **VS Code UI** — Extensions (`⇧⌘X` / `Ctrl+Shift+X`) → the `…` menu →
     *Install from VSIX…*
   - **Command line** — `code --install-extension <file>.vsix`
3. Open a project folder.

The extension provisions its own private uv + Python 3.12 environment under
`~/.pddm-vscode-extension/` on first activation and installs the `pdd-manager`
wheel bundled inside the `.vsix`. There is no separate `pip install` step, and
nothing is fetched from a Python package index for PDD Manager itself.

**The first activation is slow.** It downloads a large dependency tree
(roughly 1.3 GB) into that managed environment. It is cached afterwards, so
only the first run pays the cost. Progress appears in **Output → PDD**.

### Platforms

Each release is platform-specific, because the bundled wheel is. Check the
release notes for which targets are published; a `.vsix` tagged for one
platform will not install on another.

## Uninstall

Order matters — the managed environment lives outside the extension directory
and is not removed by uninstalling.

1. Run **PDD: Reset All Extension Data** from the Command Palette
   (`⇧⌘P` / `Ctrl+Shift+P`). This deletes `~/.pddm-vscode-extension/`.
2. Uninstall the extension from the Extensions view, or
   `code --uninstall-extension JamesDLevine.pddm-vscode-extension`.

If you uninstall first, the reset command goes away with it — remove the
leftovers by hand:

```bash
rm -rf ~/.pddm-vscode-extension
```

That directory holds only extension-managed state (uv, Python, virtualenvs,
caches). Your project files are never stored there.

## Builds expire

Pre-release builds carry an expiry date, shown in each release's notes. Past
that date the extension refuses to run and points you at a newer release.
Update to the latest `.vsix` to clear it.

## Issues

Please file bugs and feature requests against
[jamesdlevine/pdd-vscode-extension](https://github.com/jamesdlevine/pdd-vscode-extension/issues).
