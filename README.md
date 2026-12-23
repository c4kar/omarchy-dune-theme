# Dune — Omarchy Theme

A dark desert theme inspired by Denis Villeneuve's *Dune* trilogy: Arrakis spice amber, sand gold, eclipse red, the blue of the Eyes of Ibad, and Caladan teal.

![Dune theme preview](preview.png)

## Install

```bash
omarchy theme install https://github.com/c4kar/omarchy-dune-theme.git
omarchy theme set Dune
```

## What's in the theme

| File | Purpose |
| --- | --- |
| `colors.toml` | Full Omarchy palette; every app's colors are generated from it |
| `backgrounds/` | Six film-inspired wallpapers (Arrakis, sandworms, Giedi Prime, Caladan) |
| `btop.theme` | Transparent desert btop theme |
| `shell.bar.toml` | Slightly taller shell bar |
| `keyboard.rgb` | Spice amber for ASUS ROG, Razer and Framework keyboards |
| `vscode-theme.json` | Tuned VS Code color theme |
| `preview.png` | Theme preview |

## Palette

| Role | Hex | Meaning |
| --- | --- | --- |
| `background` | `#1a120b` | Desert night umber |
| `foreground` | `#e6d5b8` | Sand |
| `accent` | `#e39a45` | Spice amber |
| `yellow` | `#d9b36a` | Ochre gold |
| `orange` | `#dd8338` | Arrakis dusk |
| `red` | `#c94b2e` | Eclipse / holy war |
| `blue` | `#6b93c4` | Eyes of Ibad |
| `cyan` | `#58a9b5` | Water of Life |
| `green` | `#7d9464` | Caladan sage |
| `magenta` | `#c07a86` | Fremen coral dye |
| `brown` | `#8a6a45` | Earth umber |

## Optional desktop extras

Omarchy ignores code from git-installed themes (`*.lua`, terminal configs, `vscode.json`), so this repo ships only colors, config tokens and art. To match the author's desktop:

**Transparent foot** — add to `~/.config/foot/foot.ini`:

```ini
[colors-dark]
alpha=0.90
alpha-mode=matching
```

**Gradient border** — add to `~/.config/hypr/looknfeel.lua`:

```lua
local dune_active = { colors = { "rgba(e39a45ff)", "rgba(c94b2eff)" }, angle = 45 }
hl.config({ general = { col = {
  active_border = dune_active,
  inactive_border = "rgba(8f7c5eaa)",
} } })
```

**Transparent Neovim** — add `transparent = true` to the `aether.nvim` opts in your LazyVim colorscheme config.

## Credits

Wallpapers are *Dune* (2021) and *Dune: Part Two* stills gathered from [Wallhaven](https://wallhaven.cc); film imagery remains © Warner Bros. / Legendary Pictures and is not covered by the theme's MIT license. Theme files (colors, configs, docs) are MIT-licensed — see [LICENSE](LICENSE).
