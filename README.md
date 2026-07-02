# opencode-flexoki

[Flexoki](https://stephango.com/flexoki) theme for [opencode](https://opencode.ai), with
`dark` and `light` variants in a single file. Chrome (borders, panels) stays on
Flexoki's monochromatic base ramp; accents are reserved for syntax and diffs —
the [Minimal](https://stephango.com/minimal) aesthetic translated to a TUI.

Switch modes with `/theme` inside opencode, or set `"theme": "flexoki"` in
`tui.json`.

## Install

opencode loads custom themes from `~/.config/opencode/themes/*.json`. Symlink
this file so `git pull` keeps every machine in sync — no copy step.

### macOS / Linux

```sh
mkdir -p ~/.config/opencode/themes
ln -sf "$(pwd)/flexoki.json" ~/.config/opencode/themes/flexoki.json
```

### Windows (PowerShell, as admin or with Developer Mode on)

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.config\opencode\themes"
New-Item -ItemType SymbolicLink `
  -Path "$env:USERPROFILE\.config\opencode\themes\flexoki.json" `
  -Target "$PWD\flexoki.json"
```

If symlinks are a hassle on Windows, just copy the file instead and re-copy
after each `git pull`:

```powershell
Copy-Item flexoki.json "$env:USERPROFILE\.config\opencode\themes\flexoki.json" -Force
```

## Usage

Restart opencode after installing, then run `/theme` and pick `flexoki`.

## Color source

Palette and UI/syntax role mapping taken directly from the official Flexoki
spec. Flexoki is MIT licensed by [Steph Ango](https://stephango.com/flexoki).
