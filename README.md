# opencode-flexoki

[Flexoki](https://stephango.com/flexoki) theme for [opencode](https://opencode.ai),
shipped as two separately selectable themes: `flexoki-dark` and `flexoki-light`.
Chrome (borders, panels) stays on Flexoki's monochromatic base ramp; accents are
reserved for syntax and diffs — the [Minimal](https://stephango.com/minimal)
aesthetic translated to a TUI.

Pick either with `/theme` inside opencode, or set `"theme": "flexoki-dark"` /
`"theme": "flexoki-light"` in `tui.json`.

## Install

opencode loads custom themes from `~/.config/opencode/themes/*.json`. Symlink
both files so `git pull` keeps every machine in sync — no copy step.

### macOS / Linux

```sh
mkdir -p ~/.config/opencode/themes
ln -sf "$(pwd)/flexoki-dark.json"  ~/.config/opencode/themes/flexoki-dark.json
ln -sf "$(pwd)/flexoki-light.json" ~/.config/opencode/themes/flexoki-light.json
```

### Windows (PowerShell, as admin or with Developer Mode on)

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.config\opencode\themes"
New-Item -ItemType SymbolicLink `
  -Path "$env:USERPROFILE\.config\opencode\themes\flexoki-dark.json" `
  -Target "$PWD\flexoki-dark.json"
New-Item -ItemType SymbolicLink `
  -Path "$env:USERPROFILE\.config\opencode\themes\flexoki-light.json" `
  -Target "$PWD\flexoki-light.json"
```

If symlinks are a hassle on Windows, just copy the files instead and re-copy
after each `git pull`:

```powershell
Copy-Item flexoki-dark.json,flexoki-light.json "$env:USERPROFILE\.config\opencode\themes\" -Force
```

## Usage

Restart opencode after installing, then run `/theme` and pick `flexoki-dark` or
`flexoki-light`.

## Color source

Palette and UI/syntax role mapping taken directly from the official Flexoki
spec. Flexoki is MIT licensed by [Steph Ango](https://stephango.com/flexoki).
