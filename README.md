# Herdr mods

Switch between recently used tabs across Herdr spaces, or check your Codex
subscription limits in the sidebar. You can install either feature separately.

## Install

Start Herdr once so it creates its configuration. Copy the folders you need
into `~/.config/herdr-app/mods/` (on Windows, `%USERPROFILE%\.config\herdr-app\mods\`).
Keep the folder names and copy all files, including `codex.svg`.

- **Tab switcher:** install both `tab-history` and `space-switcher`.
- **Codex usage:** install `subscription-limits`.

Add the corresponding blocks below to your active layout's `children` arrays.
See [main-navigation.json](https://github.com/tshm/dotfiles/blob/main/herdr-app/layouts/main-navigation.json)
for an example. That layout also uses other mods, so copy only the blocks you need.

## Switch tabs across spaces

Add `tab-history` to a persistent part of the layout. It tracks recently
focused tabs and panes locally. `space-switcher` opens as an overlay and
needs no layout block.

```json
{
  "id": "work-bottom",
  "type": "row",
  "size": { "px": 8 },
  "children": [
    { "id": "navigation-space", "type": "block", "content": { "mod": "tab-history" } }
  ]
}
```

Merge these bindings into `keys.json`. Replace `main-navigation` with your
layout name, and keep your other bindings in each section.

```json
{
  "layout:main-navigation": {
    "ctrl-tab": "tab-history.next",
    "ctrl-shift-tab": "tab-history.prev"
  },
  "mod:space-switcher": {
    "ctrl-tab": "space-switcher.next",
    "ctrl-shift-tab": "space-switcher.prev"
  }
}
```

Hold **Ctrl** and press **Tab** or **Shift+Tab** to cycle. The overlay shows
the space, host, tab status and a terminal preview when available. Use the
arrow keys to move, release **Ctrl** or press **Enter** to select, or press
**Esc** to cancel. Selecting a tab restores its last focused pane if it still exists.

## Show Codex subscription limits

Add this block to the sidebar:

```json
{
  "id": "subscription-limits",
  "type": "block",
  "content": { "mod": "subscription-limits" },
  "size": { "px": 100 }
}
```

The panel needs Python 3 and a Codex ChatGPT login. On Windows, both must be
available in the default WSL distribution. Every five minutes a Python helper
reads `$CODEX_HOME/auth.json` (default `~/.codex/auth.json`) and requests
usage directly from `chatgpt.com`. No token goes in the layout or key bindings.

Bars show **used** quota. When the `sidebar` is narrower than 160 px, compact
pies show **remaining** quota rounded to the nearest quarter. Hover over a
limit for both percentages and its local reset time, or over the Codex icon
for all limits. If usage is unavailable, check Python and sign in to Codex again.
