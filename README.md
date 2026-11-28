# image-view

A mod for the [Herdr](https://herdr.dev) desktop app. Ctrl+click an image path in a terminal and the
picture opens large over the window, the rest darkened. A click anywhere or Esc closes it.

![A picture in a terminal, with an Open link under it](preview.png)

- Works for terminals on this computer and on your other machines: the image is fetched over Herdr's
  connection (`hc exec`).
- PNG, JPEG, GIF, WebP, BMP and SVG.
- Plain paths (`/tmp/shot.png`, `~/Pictures/a.jpg`, `docs/diagram.svg`) and `file://` links a
  program prints, so a tool can put an "open" link under a picture it shows in the terminal.

The picture inside the terminal above comes from the program running there, not from this mod: here
Claude Code with the [show-image](https://github.com/sahksas/claude-show-image) plugin, which puts an
Open link under each picture. A Ctrl+click on that link opens it:

![The same picture opened large over the dimmed window](docs/enlarged.png)

## Install

Copy `mods/image-view` into `~/.config/herdr-app/mods/` and check it:

```sh
herdr-app check ~/.config/herdr-app/mods/image-view
```

Herdr adds it to your layout's `link_handlers` the first time; on a layout of your own, add
`"image-view"` to the root's `"link_handlers"` list if it isn't there.

## What it runs

Herdr only shows images that are inside its own folder, and a mod can't write files there itself,
so a shell copies the image to `~/.config/herdr-app/data/image-view/` before showing it:

- Windows: PowerShell. From another machine, `hc exec --on <machine> sh -c 'base64 < "$1"'`, decoded
  with `[Convert]::FromBase64String`.
- macOS and Linux: `sh` with `cp`, or the same `hc exec` piped to `base64 -d`.

It reads only the file you clicked, and writes only into that folder. Nothing reaches the network.

## License

MIT. The photo in the preview is by [Jess Loiterton](https://www.pexels.com/@jess-vide) on
[Pexels](https://www.pexels.com/photo/rock-mountains-on-blue-sea-at-sunset-5232444/).
