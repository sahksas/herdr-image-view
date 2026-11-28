# image-view

A [Herdr](https://herdr.dev) mod: Ctrl+click an image path in a terminal to see it large over the
dimmed window. Click or Esc closes it.

![A picture opened large over the dimmed window](preview.png)

Works for local and remote terminals, plain paths and `file://` links. With
[show-image](https://github.com/sahksas/claude-show-image), Claude Code's pictures get a link to it:

![A picture shown in Claude Code, with an Open link under it](docs/in-terminal.png)

## Install

Copy `mods/image-view` into `~/.config/herdr-app/mods/`. Herdr adds it to your layout's
`link_handlers`.

## Runs

PowerShell or `sh` to copy the image into `~/.config/herdr-app/data/image-view/`, `hc exec` for
remote files. No network.

## License

MIT. Photo by [Jess Loiterton](https://www.pexels.com/@jess-vide) on [Pexels](https://www.pexels.com).
