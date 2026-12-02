# agy-capsule

[中文](./README.md) | **English**

agy-capsule is an Antigravity desktop app plugin for checking conversation context, model quotas, and request state from the input footer. Hover for details, click to pin a panel, or open the extension sidebar to configure the display and inspect token usage.

This fork of [Lumidarin/agy-capsule](https://github.com/Lumidarin/agy-capsule) can mount capsules in multiple visible Split panes at once. Each pane follows its own conversation and releases its capsules when it is hidden.

For the separate Antigravity IDE editor, install `agy-capsule-ide` from Open VSX. [IDE installation and features](./ide/README.md) · [Desktop and IDE comparison](./docs/ide-preview.md)

![Antigravity footer capsules and detail panels](assets/readme/hero.gif)

## Installation

Download or clone this repository and run the installer for your platform from the repository root. It copies `agy-capsule/` into your user plugin directory. Enable agy-capsule in the Antigravity Plugins panel on first install.

| Platform | Command | Launch and troubleshooting |
| --- | --- | --- |
| Windows | `install.bat` | [Windows installation](./docs/windows-install.md#english) |
| macOS | `sh install.sh` | [macOS installation](./docs/macos-install.md#english) |
| Linux | `sh install.sh` | [Linux installation](./docs/linux-install.md#english) |

The sidebar works with a normal launch. For footer capsules, launch Antigravity with `--remote-debugging-port=0` so the plugin can connect to the desktop window. Other programs on the same machine can reach that debugging port, so use it in a trusted environment.

## Use and configure

From the conversation menu, choose **… → Extensions → agy-capsule** to open the Stats, Settings, and Models tabs.

- **Context and generation** shows context usage, cache status, and the latest request's timing and speed. Cache-hit figures and whole-turn metrics are optional.
- **Quota** displays available five-hour and weekly quota pools and their reset times. Quota is hidden when Antigravity identifies usage-based Vertex AI billing and supplies no plan quota.
- **Request alerts** report errors and first-token waits that exceed the configured threshold. An active error takes priority over a wait alert. [First-token waits](./docs/first-token-wait.md)
- **Models** can use the native control or the plugin's picker with a configurable model list, effort menu, and optional slider.
- **Usage history** can be enabled to show local token activity and model totals by day, week, or month. It includes cache reads and uses a different accounting basis from quota and billing.

Subagent conversations use their own execution metrics and display their model read-only. Side-chat capsules are opt-in. Cloud-project windows can show available footer metrics and share preferences with the local sidebar.

## Storage and updates

The desktop plugin uses Antigravity's Sidecar SDK for its sidebar and Chrome DevTools Protocol for footer rendering. Node.js modules open conversation SQLite files read-only, aggregate usage on demand, and keep the computed results in memory. Deleting conversations removes their usage from subsequent totals. Generation speed divides a request's total output by its first-token wait plus streaming time. Cache-expiry alerts are estimates based on elapsed time.

Preferences live at `~/.gemini/config/agy-capsule/settings.json`, or `%USERPROFILE%\.gemini\config\agy-capsule\settings.json` on Windows. Updates and uninstall keep that file, and missing settings use their defaults.

The sidebar updater checks releases from Lumidarin and can replace the installed plugin with an upstream build. To stay on this fork, obtain the desired revision here and run `sh update.sh` or `update.bat`. To remove the plugin, run `sh uninstall.sh` or `uninstall.bat`.

## Development tests

From the repository root, use a Node.js version with `node:sqlite` support:

```sh
node --test "test/*.test.mjs"
python3 scripts/package-ide.py --list
```

With Playwright and Chromium available, run `node test/browser-regressions.mjs` to check footer and sidebar behavior. To package the IDE extension, run `python3 scripts/package-ide.py` with pnpm available. [Contributing](./CONTRIBUTING.md#english)

## Notices

1. **Inspired by @z21100644 ([PR #1](https://github.com/Lumidarin/agy-capsule/pull/1))**: Thanks for the ideas behind multilingual support, parts of the panel design, click-to-pin, active-model highlighting, generation metrics and speed effects, consistent `K` / `M` token formatting, cache and quota tooltips, context overload alerts, request error classification, and hiding absent quota windows. This version also drew on style isolation, SQLite read caching, incremental CDP updates, installation and maintenance, and Sidecar auto-reload, reimplemented to fit this project. It does not include seven-category context estimates or attachment scanning. Separate settings and display languages, independent appearance controls, the request failure capsule, the new footer's collapse order, turn metrics, and Sidebar interactions were designed separately for this release.
2. **Inspired by @Krwaby123 ([PR #2](https://github.com/Lumidarin/agy-capsule/pull/2))**: Thanks for reporting quota panel overflow with page-translation extensions and proposing shared column alignment with widths that adapt to longer translations. This version uses a different grid across quota groups and marks percentages and countdowns as not translatable. Chinese countdowns are still available in Settings.
3. **Inspired by [antigravity-Codex-Claude-effort-slider](https://github.com/LLYSH-HANNARI/antigravity-Codex-Claude-effort-slider)**: Thanks for the approach of reading host model options from the Antigravity model button's React fiber tree and submitting a model + effort pair in one step. Reimplemented here on top of agy-capsule's CDP injector with Antigravity 2.33 and new-conversation support, hover effort submenus, effort inheritance, and customizable model visibility.
   The optional effort bar incorporates the original starfield, dot matrix, and slider motion with the author's permission. Model selection still uses agy-capsule's integration. See the [third-party license](agy-capsule/THIRD-PARTY-NOTICES.md).
4. **Inspired by [wycocoyu/agy-context-dashboard](https://github.com/wycocoyu/agy-context-dashboard) (MIT)**: The daily / weekly activity map and usage-by-model bars of the usage history follow the idea of that project's usage window, reimplemented to fit this project: it reads the local conversation databases directly, without calling the local API or keeping a ledger of its own.

## License

[MIT](./LICENSE)
