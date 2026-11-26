# Inkgrid for T3 Code

A crisp, tactile neo-brutalist theme for [T3 Code](https://github.com/pingdotgg/t3code) (web & desktop), combining graph-paper surfaces, bold ink outlines, pastel mint chrome, and soft lavender accents for a playful yet focused tool feel.

Supports both **Light** and **Dark** appearances in a single file — switch T3 Code between Light, Dark, and System and Inkgrid adapts automatically.

## Highlights

- **Graph-paper canvas & crisp outlines:** Soft cool-gray grid (`#f5f7f8`) with bold charcoal ink frames (`#1f2224`) in Light mode, and charcoal ink grid (`#121417`) with mint outlines (`#5cd0a8`) in Dark mode.
- **Mint & lavender balance:** Mint header chrome and active highlights paired with lavender user bubbles and vivid violet focus states.
- **Tactile composer bar:** Crisp bordered prompt card with a solid offset shadow that shifts to violet on focus (respecting `prefers-reduced-motion`), preserving Stash tabs and attached banners cleanly.
- **Dual-mode ready:** Includes a full `variants.dark` palette (`#121417` charcoal grid with mint `#aef5d1` and lavender `#a78bfa` accents), tuned for contrast across core text, surfaces, controls, and status states.
- **Clean selector layering:** Built on T3 Code's semantic color roles and stable `data-*` selectors, with a few guarded internal hooks that degrade gracefully.

## Install

### Option 1: Publish as an environment theme (recommended)

```bash
mkdir -p ~/.t3/userdata/themes
curl -fsSL https://raw.githubusercontent.com/juninaba/t3code-inkgrid-theme/main/inkgrid.json \
  -o ~/.t3/userdata/themes/inkgrid.json
t3 theme set inkgrid
```

> **Note:** `t3 theme set` updates the server default for connected clients. To switch only your current browser/desktop window—or if the `t3` CLI is not in `PATH`—drop `inkgrid.json` into `~/.t3/userdata/themes/` and press **Cmd+Option+A** (macOS) / **Ctrl+Alt+A** (Linux/Windows), or open **Settings → Appearance**, to select **Inkgrid** (and switch Light / Dark / System as you like).

### Option 2: Import in the T3 Code UI

1. Download [`inkgrid.json`](./inkgrid.json).
2. Open **Settings → Appearance → Add theme → Choose files**, select `inkgrid.json`, and confirm with **Add theme** (it applies automatically).

### Switch back / uninstall

Press **Cmd+Option+A** (macOS) or **Ctrl+Alt+A** (Linux/Windows) to pick another theme, or run:

```bash
t3 theme set t3-chat
```

To remove the installed environment theme file:

```bash
rm -f ~/.t3/userdata/themes/inkgrid.json
```

To remove a theme imported via the UI, select it in **Settings → Appearance** and choose **Remove theme**.

## Palette

| Role | Light | Dark |
| --- | --- | --- |
| `canvas` | `#f5f7f8` | `#121417` |
| `sidebar` | `#f5f7f8` | `#15181c` |
| `surface` | `#ffffff` | `#1b1f24` |
| `toolbar` | `#c8f5df` | `#162923` |
| `accent` | `#7f3bf3` | `#a78bfa` |
| `messageSurface` | `#eeecff` | `#26203d` |
| `codeBackground` | `#f3f6f8` | `#0f1114` |
| `terminalBackground` | `#f5f7f8` | `#0e1013` |
| `terminalCursor` | `#7f3bf3` | `#aef5d1` |

## License

[MIT](./LICENSE)
