# Neon for T3 Code

A neon-gas orange theme for [T3 Code](https://github.com/pingdotgg/t3code) (web & desktop), inspired by the warm incandescent glow of a real glass neon tube against a dark smoked-umber wall.

## Install

### Option 1: One-line CLI install (recommended)

**macOS / Linux:**

```bash
curl -fsSL https://raw.githubusercontent.com/itsthecsguy/t3code-neon-theme/main/neon.json -o /tmp/neon.json && t3 theme set /tmp/neon.json && rm -f /tmp/neon.json
```

**Windows (PowerShell):**

```powershell
irm https://raw.githubusercontent.com/itsthecsguy/t3code-neon-theme/main/neon.json -OutFile "$env:TEMP\neon.json"; t3 theme set "$env:TEMP\neon.json"; rm "$env:TEMP\neon.json"
```

`t3 theme set` publishes the theme to your T3 Code themes directory and switches to it immediately.

> **Cloned this repo?** Run `t3 theme set ./neon.json` from the repo root.

### Option 2: Import in the T3 Code UI (no terminal)

1. Download [`neon.json`](https://raw.githubusercontent.com/itsthecsguy/t3code-neon-theme/main/neon.json) (right-click → **Save Link As…**).
2. In T3 Code, open **Settings → Appearance → Import theme** and select the file.

### Switch back or uninstall

Use the theme switcher shortcut — **Cmd+Option+A** (macOS) or **Ctrl+Alt+A** (Linux/Windows) — or restore the default theme via CLI:

```bash
t3 theme set t3-code
```

## Highlights

- **True neon-gas palette:** Smoked obsidian-umber canvas (`#0b0705`) lit by incandescent neon orange (`#ff6a1a`), ember falloff, and cream-hot (`#ffe7c4`) highlights.
- **Glowing composer bar:** Layered neon-tube glow on the prompt bar with a subtle focus hum (`opacity`-only GPU-composited animation that respects `prefers-reduced-motion`).
- **Light & dark modes:** Ships with a warm alabaster light variant (`#fdf8f3`) and burnt-orange (`#d94b0c`) accents.
- **Release-safe styling:** Uses only T3 Code's documented semantic color roles and stable `data-*` selectors.

## Palette

| Role | Dark | Light |
| --- | --- | --- |
| `canvas` | `#0b0705` | `#fdf8f3` |
| `sidebar` / `chrome` | `#100906` | `#f8efe6` |
| `surface` | `#140c08` | `#fffaf5` |
| `accent` | `#ff6a1a` | `#d94b0c` |
| `messageSurface` | `#24130b` | `#f7e6d7` |
| `codeBackground` | `#130b07` | `#f7ede3` |
| `terminalBackground` | `#090503` | `#fcf4ec` |
| `terminalCursor` | `#ffe7c4` | `#d94b0c` |

## License

[MIT](./LICENSE)
