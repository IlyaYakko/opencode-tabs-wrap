# OpenCode TUI — multi-row session tabs

A small patch for [OpenCode](https://github.com/anomalyco/opencode) that wraps the TUI session
tab strip into several rows when the terminal is too narrow for all titles to fit on one line.

On a phone terminal (40–60 columns) a single row squeezes every session tab down to a couple of
letters, so you cannot tell tabs apart. With `tabs.rows` the strip wraps into extra rows only
when needed and only as far as configured.

Screenshots below are real terminal captures (Alacritty) of the patched v2.5.0 TUI running in a
phone-sized 50-column window with 7 demo sessions.

**Full view — `tabs.rows: 2` (default), wrapped into two rows; start screen with the logo,
3 sessions with a running spinner (pending input) and 1 finished but unread session (dot):**

![Phone view with two tab rows](screenshot-phone.png)

**Tab strip close-up — single row (`tabs.rows: 1`), titles collapse:**

![Single row](screenshot-top-1row.png)

**Tab strip close-up — two rows (`tabs.rows: 2`, default):**

![Two rows](screenshot-top-2rows.png)

**Settings → Tabs → Max rows (full phone screen, over the new-session logo screen):**

![Settings: Max rows](screenshot-settings.png)

## What it changes

- New TUI setting **`tabs.rows`** (1–5, default `2`; `1` disables wrapping and keeps the current
  single-row behaviour) with a **Max rows** item in *Settings → Tabs*.
- `wrappedSessionTabLayout(tabs, available, maxRows)` in `packages/tui/src/context/session-tabs-model.ts`:
  when a single row would leave less than 13 columns per tab (`SESSION_TAB_WRAP_WIDTH`), tabs are
  spread over additional rows, added only as needed up to `maxRows`, with the width split across
  rows. If the tabs still do not fit at 8 columns each within the row limit, the existing
  `‹N … N›` overflow window is used.
- In multi-row mode drag-to-reorder and hold-to-close are disabled; click, selection, close and
  the context menu keep working.
- Tests: `packages/tui/test/context/session-tabs-model.test.ts` and
  `packages/tui/test/component/session-tabs-wrap.test.tsx`.

## Try a prebuilt binary

Linux x64 build of OpenCode **v2.5.0** with the patch applied (CLI/TUI, without the embedded web
UI) is attached to the [release](../../releases):

```sh
chmod +x opencode-linux-x64
./opencode-linux-x64 --version   # opencode v2.5.0
```

Enable it in `~/.config/opencode/cli.json` (default is 2 rows):

```json
{
  "tabs": {
    "rows": 2
  }
}
```

This is an unofficial patched build of the MIT-licensed OpenCode binary. The upstream project is
at [anomalyco/opencode](https://github.com/anomalyco/opencode).

## Build from source

Apply `tabs-wrap-v2.5.0.patch` to the `v2.5.0` tag, or `tabs-wrap-dev.patch` to `dev`:

```sh
git clone https://github.com/anomalyco/opencode.git
cd opencode
git checkout v2.5.0
git apply /path/to/tabs-wrap-v2.5.0.patch
bun install
cd packages/cli
OPENCODE_CHANNEL=latest OPENCODE_VERSION=2.5.0 \
  bun run script/build.ts --single --skip-web-ui
```

The build produces `packages/cli` output with the `opencode` binary (`--version` = `2.5.0`).

Tests and typecheck (from `packages/tui`):

```sh
bun test test/context/session-tabs-model.test.ts test/component/session-tabs-wrap.test.tsx
bun run typecheck
```

## Upstream status

- Feature request: [anomalyco/opencode#53881 — support displaying tabs across multiple rows?](https://github.com/anomalyco/opencode/issues/53881)
  ([proposal comment](https://github.com/anomalyco/opencode/issues/53881#issuecomment-7867703389))
- Working branch in the fork: [`IlyaYakko/opencode:feat/tui-tabs-wrap`](https://github.com/IlyaYakko/opencode/tree/feat/tui-tabs-wrap)
  (`feat(tui): wrap session tabs into rows when titles do not fit`)

Per the upstream `CONTRIBUTING.md`, the implementation is proposed as a feature request first
and a pull request will be opened after design review.

## License

MIT. Upstream OpenCode — Copyright (c) 2025 opencode, see [LICENSE](LICENSE).
Patch and documentation — Copyright (c) 2026 Ilya Yakovenko.
Not affiliated with or endorsed by the OpenCode project.
