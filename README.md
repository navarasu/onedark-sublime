<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/navarasu/onedark.nvim/master/.github/logo/lockup-light.svg">
  <img height="70" alt="One Dark Classic" src="https://raw.githubusercontent.com/navarasu/onedark.nvim/master/.github/logo/lockup-dark.svg">
</picture>

Sublime Text colour schemes from [onedark.nvim](https://github.com/navarasu/onedark.nvim): six dark styles,
each with a light version.

| Dark | Light |
|------|-------|
| One Dark Classic | One Light Classic |
| One Darker | One Light Darker |
| One Dark Cool | One Light Cool |
| One Dark Deep | One Light Deep |
| One Dark Warm | One Light Warm |
| One Dark Warmer | One Light Warmer |

## Install

With [Package Control](https://packagecontrol.io): run **Package Control: Install Package** and choose
**One Dark Classic**. Then pick a scheme with **UI: Select Color Scheme**.

To follow the system appearance, set a dark and a light scheme in your settings:

```json
{
  "color_scheme": "auto",
  "dark_color_scheme": "One Dark Classic.sublime-color-scheme",
  "light_color_scheme": "One Light Classic.sublime-color-scheme"
}
```

## Also available

The same themes are made for Neovim, VS Code, and terminals and tools (Ghostty, kitty, Alacritty,
WezTerm, iTerm2, Windows Terminal, tmux, fzf, lazygit, delta). See
[onedark.nvim](https://github.com/navarasu/onedark.nvim#extras).

The schemes are generated from the onedark.nvim palette by its `scripts/extras.lua`. Please open issues
and pull requests in [onedark.nvim](https://github.com/navarasu/onedark.nvim/issues).

## License

[MIT](LICENSE)
