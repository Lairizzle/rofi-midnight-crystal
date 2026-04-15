# rofi-midnight-crystal

A modern [Rofi](https://github.com/davatorium/rofi) theme inspired by the [midnight-crystal](https://github.com/lairizzle/midnight-crystal) Neovim colorscheme. Deep maroon-to-purple backgrounds with vibrant, high-contrast crystal accents — designed to feel at home alongside terminals using the midnight-crystal palette.

---

## Palette

Colors are sourced directly from the midnight-crystal Neovim colorscheme.

## Theme Colors

| Role            | Hex       | Preview |
|-----------------|-----------|---------|
| Main editor     | `#271224` | ![](https://placehold.co/14x14/271224/ffffff) |
| Floats/sidebar  | `#291E37` | ![](https://placehold.co/14x14/291E37/ffffff) |
| Status line     | `#3B2A46` | ![](https://placehold.co/14x14/3B2A46/ffffff) |
| Current line    | `#361B30` | ![](https://placehold.co/14x14/361B30/ffffff) |
| Selections      | `#3D355F` | ![](https://placehold.co/14x14/3D355F/ffffff) |

### Accents

| Role         | Hex       | Preview |
|--------------|-----------|---------|
| Default text | `#C0CAF5` | ![](https://placehold.co/14x14/C0CAF5/000000) |
| Keywords     | `#BB9AF7` | ![](https://placehold.co/14x14/BB9AF7/000000) |
| Functions    | `#61AFEF` | ![](https://placehold.co/14x14/61AFEF/000000) |
| Comments     | `#9AA8FE` | ![](https://placehold.co/14x14/9AA8FE/000000) |
| Strings      | `#73DACA` | ![](https://placehold.co/14x14/73DACA/000000) |
| Operators    | `#7DCFFF` | ![](https://placehold.co/14x14/7DCFFF/000000) |
| Errors       | `#F7768E` | ![](https://placehold.co/14x14/F7768E/000000) |
| Warnings     | `#E0AF68` | ![](https://placehold.co/14x14/E0AF68/000000) |
| Types        | `#2AC3DE` | ![](https://placehold.co/14x14/2AC3DE/000000) |
| Parameters   | `#FAB387` | ![](https://placehold.co/14x14/FAB387/000000) |
| Properties   | `#F5C2E7` | ![](https://placehold.co/14x14/F5C2E7/000000) |

---

## Design Highlights

- **Window** — 14px rounded corners with a violet (`#BB9AF7`) glow border
- **Input bar** — Pill-shaped search box with a `›` prompt separator and placeholder text
- **List items** — 8px rounded rows, alternating between `#271224` and `#291E37`
- **Selection** — `#3D355F` background with `#BB9AF7` violet highlight text
- **Scrollbar** — Slim 4px rail with an 8px violet handle
- **Mode switcher** — Rounded pill buttons, active state matches selection style

---

## Requirements

- [Rofi](https://github.com/davatorium/rofi) `>= 1.6.0`
- A terminal or compositor supporting true color
- (Optional) A Nerd Font for icon support in launcher scripts

---

## Installation

### Manual

```bash
# 1. Create the Rofi themes directory if it doesn't exist
mkdir -p ~/.config/rofi/themes/

# 2. Copy the theme file
cp midnight-crystal.rasi ~/.config/rofi/themes/

# 3. Launch Rofi with the theme
rofi -show drun -theme midnight-crystal
```

### Set as default

Add the following to your `~/.config/rofi/config.rasi`:

```rasi
configuration {
    theme: "midnight-crystal";
}
```

### curl (one-liner)

```bash
curl -Lo ~/.config/rofi/themes/midnight-crystal.rasi \
  https://raw.githubusercontent.com/Lairizzle/midnight-crystal/master/midnight-crystal.rasi
```

---

## Usage Examples

```bash
# Application launcher
rofi -show drun -theme midnight-crystal

# Window switcher
rofi -show window -theme midnight-crystal

# Run command
rofi -show run -theme midnight-crystal

# File browser
rofi -show filebrowser -theme midnight-crystal
```

---

## Pairing Recommendations

This theme pairs seamlessly with:

- **Terminal emulator** — [Kitty](https://sw.kovidgoyal.net/kitty/), [Alacritty](https://alacritty.org/), or [WezTerm](https://wezfuture.com/) with the midnight-crystal terminal palette
- **Neovim** — [midnight-crystal.nvim](https://github.com/Lairizzle/midnight-crystal)
- **Waybar / Polybar** — Use `#271224` as background and `#BB9AF7` as accent color
- **Window manager** — Hyprland border color `#BB9AF7` / inactive `#291E37`

---

## Related Projects

- [midnight-crystal (Neovim)](https://github.com/lairizzle/midnight-crystal) — The Neovim colorscheme this theme is based on

---

## License

MIT — see [LICENSE](LICENSE)
