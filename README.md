# rofi-midnight-crystal

A modern [Rofi](https://github.com/davatorium/rofi) theme inspired by the [midnight-crystal](https://github.com/lairizzle/midnight-crystal) Neovim colorscheme. Deep maroon-to-purple backgrounds with vibrant, high-contrast crystal accents — designed to feel at home alongside terminals using the midnight-crystal palette.

---

## Palette

Colors are sourced directly from the midnight-crystal Neovim colorscheme.

### Backgrounds

| Role          | Hex       | Preview |
|---------------|-----------|---------|
| Main editor   | `#271224` | ![](https://via.placeholder.com/14/271224/271224) |
| Floats/sidebar | `#291E37` | ![](https://via.placeholder.com/14/291E37/291E37) |
| Status line   | `#3B2A46` | ![](https://via.placeholder.com/14/3B2A46/3B2A46) |
| Current line  | `#361B30` | ![](https://via.placeholder.com/14/361B30/361B30) |
| Selections    | `#3D355F` | ![](https://via.placeholder.com/14/3D355F/3D355F) |

### Accents

| Role        | Hex       | Preview |
|-------------|-----------|---------|
| Default text | `#C0CAF5` | ![](https://via.placeholder.com/14/C0CAF5/C0CAF5) |
| Keywords    | `#BB9AF7` | ![](https://via.placeholder.com/14/BB9AF7/BB9AF7) |
| Functions   | `#61AFEF` | ![](https://via.placeholder.com/14/61AFEF/61AFEF) |
| Comments    | `#9AA8FE` | ![](https://via.placeholder.com/14/9AA8FE/9AA8FE) |
| Strings     | `#73DACA` | ![](https://via.placeholder.com/14/73DACA/73DACA) |
| Operators   | `#7DCFFF` | ![](https://via.placeholder.com/14/7DCFFF/7DCFFF) |
| Errors      | `#F7768E` | ![](https://via.placeholder.com/14/F7768E/F7768E) |
| Warnings    | `#E0AF68` | ![](https://via.placeholder.com/14/E0AF68/E0AF68) |
| Types       | `#2AC3DE` | ![](https://via.placeholder.com/14/2AC3DE/2AC3DE) |
| Parameters  | `#FAB387` | ![](https://via.placeholder.com/14/FAB387/FAB387) |
| Properties  | `#F5C2E7` | ![](https://via.placeholder.com/14/F5C2E7/F5C2E7) |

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
