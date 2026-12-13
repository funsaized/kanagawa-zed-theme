# Kanagawa for Zed

Seven Zed themes from the [Kanagawa](https://github.com/rebelot/kanagawa.nvim) palette, based on Hokusai's *Great Wave off Kanagawa*.

## Themes

### Wave

Dark. The original Kanagawa look: sumi-ink `#1F1F28`, fuji-white text, violet keywords, crystal-blue functions, spring-green strings. Use this as the default dark theme.

![Wave Dark Theme](./art/wave_dark.png)

### Wave Blur

Same syntax as Wave, but chrome is transparent with `background.appearance: blurred`. Needs a compositor that actually blurs (Hyprland, macOS). Popovers stay solid so menus stay readable.

![Wave Blur Theme](./art/wave_blur.png)

### Dragon

Darker and warmer than Wave (`#181616`), with lower saturation. Same syntax roles, quieter colors. Built for long sessions.

![Wave Dragon Theme](./art/wave_dragon.png)

### Lotus

Light only. Warm parchment (`#f2ecbc`) with ink-violet keywords and muted gold chrome. Set it as your light theme; dark mode will not use it.

![Lotus Light Theme](./art/wave_light.png)

```json
"theme": {
  "mode": "system",
  "light": "Kanagawa Lotus",
  "dark": "Kanagawa Dragon"
}
```

### Kanagawa Lotus Contrast

Based on Kanagawa Lotus, with warm parchment (`#f2ecbc`), ink-violet syntax, and bordered parchment cards for your prompts. Zed uses the same background color for the Project and Agent docks.

- **Kanagawa Lotus Contrast Steel Blue** uses pale steel-blue docks (`#ccd9e4`) and a sumi-ink terminal (`#1f1f28`).

<img width="1860" height="1305" alt="image" src="https://github.com/user-attachments/assets/aea8c810-1aec-481f-94e7-dd515c760aa7" />

```json
"theme": {
  "mode": "light",
  "light": "Kanagawa Lotus Contrast Steel Blue",
  "dark": "Kanagawa Lotus Contrast Dark"
}
```

- **Kanagawa Lotus Contrast Foam White** uses near-white foam docks (`#f6faf7`) sampled from the painting and a muted navy terminal (`#142a50`).

<img width="1862" height="1308" alt="image" src="https://github.com/user-attachments/assets/50f7f7af-6584-4357-a17b-e7aaa3110605" />

```json
"theme": {
  "mode": "light",
  "light": "Kanagawa Lotus Contrast Foam White",
  "dark": "Kanagawa Lotus Contrast Dark"
}
```

### Kanagawa Lotus Contrast Dark

A Solarized-style deep teal editor (`#002b36`) with Foam White docks (`#f6faf7`) and a sumi-ink terminal (`#1f1f28`).

<img width="1854" height="1079" alt="image" src="https://github.com/user-attachments/assets/6bcabd4b-9d60-4926-9df0-928a96d01826" />

```json
"theme": {
  "mode": "dark",
  "light": "Kanagawa Lotus Contrast Foam White",
  "dark": "Kanagawa Lotus Contrast Dark"
}
```

## Install

1. Command Palette → `zed: extensions`
2. Search `Kanagawa`

While developing: Extensions → **Install Dev Extension** → this folder.

To use this checkout as a local theme on macOS or Linux, copy [themes/kanagawa.json](./themes/kanagawa.json) to `~/.config/zed/themes/`. Reload Zed and select a theme by name.

## Activate

Open `theme selector: toggle` from the Command Palette and select a theme by name.
