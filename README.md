# Don't Blink Omarchy Theme

An Omarchy theme inspired by Doctor Who's *"Blink"*. Cherry-red security tape on a black-plum ground, pale stone-pink text, rose terminal colours, and the walls' own electric pale cyan highlights.

Every wallpaper is a frame from the same security camera — each time you cycle backgrounds, the tape glitches and the angel is one step closer.

## Preview

<!-- Drop your desktop screenshot at preview.png and uncomment the lines below:
<p align="center">
  <img src="preview.png" alt="Don't Blink Omarchy theme">
</p>
-->

### Chained Wallpaper Intros

Every background switch plays a tape-glitch transition as the angel moves closer — until the empty hallway.

<p align="center">
  <img src="preview-intros.gif" alt="Don't Blink chained wallpaper intros">
</p>

### Optional Live Wallpaper (`extras/breaking-out.mp4`)

An optional seamless CRT/VHS live wallpaper lives in `extras/` so it doesn't break the 6-wall intro cycle:

<p align="center">
  <img src="preview-live.gif" alt="Breaking Out live wallpaper preview"><br>
  <sub>Made with <a href="https://github.com/OldJobobo/chromoth">Chromoth</a></sub>
</p>

To use it directly:

```bash
omarchy-theme-bg-set ~/.config/omarchy/themes/dont-blink/extras/breaking-out.mp4
```

## Install

```bash
omarchy theme install https://github.com/Devis99/omarchy-dont-blink-theme
```

## What's Included

- Core Omarchy palette in `colors.toml` plus a hand-tuned `shell.toml` for the bar, launcher, menu, notifications, popups, and lock screen.
- Hand-tuned themes for Discord (`vencord.theme.css`), GTK (`gtk.css`), Zen (`zen.css`), Zed (`zed.json`), `btop`, `cava`, and `cliamp` with electric cherry and pale cyan accents.
- Base24 palette definition in `dont-blink-base24.yaml` and palette notes in `DESIGN.md`.
- Six 4K CRT/dither wallpapers in `backgrounds/`, each paired with a chained tape-glitch intro in `backgrounds/intros/`.
- One optional seamless 1440p live wallpaper in `extras/breaking-out.mp4`.

## Wallpapers

<table>
  <tr>
    <td><img src="backgrounds/01-far.png" alt="Weeping Angel far down the dark hallway"><br><sub>01 Far</sub></td>
    <td><img src="backgrounds/02-hall.png" alt="Weeping Angel standing under the hanging bulb"><br><sub>02 Hall</sub></td>
    <td><img src="backgrounds/03-mid.png" alt="Weeping Angel closer in the room, covering her face"><br><sub>03 Mid</sub></td>
  </tr>
  <tr>
    <td><img src="backgrounds/04-near.png" alt="Weeping Angel lunging forward with outstretched hands"><br><sub>04 Near</sub></td>
    <td><img src="backgrounds/05-face.png" alt="Weeping Angel face pressed right up against the lens"><br><sub>05 Face</sub></td>
    <td><img src="backgrounds/06-behind-you.png" alt="Empty hallway under the single bulb"><br><sub>06 Behind You</sub></td>
  </tr>
</table>

Released under the [MIT License](LICENSE). This is an unofficial fan tribute; Doctor Who and the Weeping Angels belong to the BBC.
