# Wester Drumlins — Design Language

## Core idea

Wester Drumlins is a dark Omarchy theme inspired by Doctor Who's *"Blink"*. Six chained wallpapers treat the desktop like a single security camera watching a stone angel down a dark hallway; every background switch glitches the tape and brings her one step closer until the hallway is empty.

The chrome stays dark and quiet so the security-camera scene carries the mood: black-plum surfaces, pale stone-pink text, electric cherry focus frames, and the wallpapers' own electric pale cyan reserved for sharp highlights and live signals.

## Palette roles

| Role | Material | Colour | Intended use |
|---|---|---:|---|
| Background | Black-plum darkroom | `#1c0e15` | Main desktop and terminal ground |
| Raised surface | Warm plum surface | `#2c1b23` | Cards, inputs, popovers, active editor line |
| Deep surface | Sunken tape shadow | `#15080e` | Launcher, menu, lock card, sidebars |
| Deepest surface | Lens void | `#0e0308` | Scrims, darkest contrast anchors |
| Selection | Deep oxblood | `#650a25` | Active tabs, menu rows, text selection |
| Muted | Dusty plum | `#916f81` | Comments, placeholders, inactive structure |
| Foreground | Pale stone-pink | `#e8d0da` | Primary readable text |
| Bright foreground | Chalk highlight | `#f3e3ea` | Headings, focused labels, bright ANSI white |
| Accent | Electric cherry | `#ff3d70` | Active borders, recording/alerts, primary focus |
| Cyan | Electric pale cyan | `#b4eaed` | Secondary signal, keyboard focus outlines, code constants, selected menu text |
| Bright cyan | CRT glint | `#d4f7f9` | High-contrast active highlights and peak meters |
| Red | Tape crimson | `#de5778` | Errors, destructive actions |
| Orange | Blush coral | `#e58490` | Attributes, warm accents |
| Yellow | Rose parchment | `#e8b5bb` | Warnings, types, modified status |
| Green | Muted mauve | `#bb99ae` | Created/success states in the rose family |
| Blue | Berry plum | `#bb5c84` | Secondary rose-family terminal channel |
| Magenta | Orchid rose | `#cf84a5` | Operators, secondary accents |

## Colour hierarchy

1. **Black-plum ground (`#1c0e15` / `#15080e`)** holds the desktop quiet without falling into flat pitch black.
2. **Electric cherry (`#ff3d70`)** leads focus: active window borders, shell frames, primary buttons, and keywords.
3. **Electric pale cyan (`#b4eaed` / `#d4f7f9`)** answers cherry as the cold CRT glint from the wallpapers: keyboard focus lines, selected launcher/menu text, notification countdowns, visualizer peaks, and code constants.
4. **Rose-tinted ANSI channels** keep terminal output cohesive instead of breaking into an unrelated primary rainbow.

## Wallpapers and motion

- `backgrounds/01-far.webp` through `06-behind-you.webp` are six 4K CRT/dither frames from the same hallway camera.
- `backgrounds/intros/01-far.mp4` through `06-behind-you.mp4` are chained tape-glitch transitions so switching wallpapers plays as a security-feed cut.
- `extras/breaking-out.mp4` is an optional 1440p seamless VHS/CRT live wallpaper (built with [Chromoth](https://github.com/OldJobobo/chromoth)) kept in `extras/` so it never interrupts the 6-wall intro cycle.

## Included assets

| Asset | Role |
|---|---|
| `colors.toml` | Omarchy's core runtime palette |
| `shell.toml` | Omarchy shell bar, launcher, menu, popups, notifications, polkit, lock screen, and image picker |
| `gtk.css` | GTK3/GTK4 styling via THPM |
| `zen.css` | Zen Browser chrome styling via THPM |
| `zed.json` | Zed editor theme via THPM |
| `vencord.theme.css` | Midnight-based Discord/Vesktop theme with cherry and pale cyan accents |
| `btop.theme` | System monitor palette |
| `cava_theme` | Audio visualizer gradient from deep oxblood through electric cherry to pale cyan |
| `cliamp.toml` | Terminal audio player palette |
| `wester-drumlins-base24.yaml` | Named 24-slot palette for Base24-compatible tools |
