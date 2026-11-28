# image-view

Ctrl+click an image path in a terminal and the picture opens over the whole window, as large as fits,
with the window dimmed behind it and the path in small text underneath. A click anywhere or Esc closes
it. It works for terminals on this computer and on other machines.

![image-view](preview.png)

## What you see

- Nothing until a click: the mod has no pane of its own.
- After a Ctrl+click on a path ending in `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.bmp` or `.svg`
  (any case): an overlay covering the whole window, with no frame or title bar.
  - Backdrop: `#00000066` over Herdr's own dialog dimming.
  - Padding: 64px top, 36px bottom, 48px left and right.
  - The image in the middle, scaled to fit and keeping its proportions.
  - Under it, 14px below, the full path in 11.5px text, `#ffffff99`, cut short on one line when too
    long.
- When the image can't be read: in place of the image, `Cannot show it: <reason>` in 13px text in the
  theme's `blocked` color.

## How it behaves

- Ctrl+click on a plain path (`/tmp/shot.png`, `~/Pictures/a.jpg`, `docs/diagram.svg`) or a `file://`
  link a program prints. `~/` is the home folder on the terminal's machine; a relative path is taken
  from the terminal's folder.
- Each click copies the file again, so a picture that changed since the last click shows as it is now.
  Only the latest copy is kept.
- A click anywhere on the overlay or Esc closes it.
- Agent status plays no part.

## Built from

- `mods/image-view/mod.json`:
  `{ "place": "none", "link_handlers": [{ "kind": "file", "pattern": "(?i)\\.(png|jpe?g|gif|webp|bmp|svg)$" }] }`.
- `mods/image-view/link.js` exports `handleLink({ link, source })`:
  - Path: `link.path`; when it is null (a terminal on another machine), `link.raw` without a
    `file://host` prefix or a `:line:col` suffix, URI-decoded. `~/` is expanded with
    `exec("printenv", ["HOME"], { on: source.machine })`; a relative path is joined to `source.cwd`.
  - Copy to `<appHome()>/data/image-view/<Date.now() in base 36>.<ext>`.
    Clear the copies of earlier clicks in that folder first, so only the latest is kept.
    - On Windows (`window().platform === "windows"`), `exec("powershell", ...)`: `Copy-Item`, or for
      another machine `hc exec --on <machine> sh -c 'base64 < "$1"' sh <file>`, joined and written
      with `[IO.File]::WriteAllBytes` and `[Convert]::FromBase64String`.
    - Elsewhere, `exec("sh", ...)`: `cp`, or the same `hc exec` piped to `base64 -d`.
    - Either way, fail when the copy is empty.
  - `openOverlay({ mod: "image-view", kind: "dialog", frame: "none", width: 1, height: 1, props })`
    with `props` `{ name, image }` (the path relative to the app home), or `{ name, error }`. Return
    `"handled"`.
- `mods/image-view/main.js` is a `View` that draws the overlay from `props()`: `v_flex`, `div`,
  `image(props.image).size_full()`, and `closeOverlay(props().overlay)` on click.
- Programs it runs: `powershell` or `sh`, `hc`, `base64`, `printenv`.

## Watch out

- `image()` shows only files inside the app home, so the file has to be copied there first.
- A mod can't do the copy itself: `fs.writeFile` is refused outside the mod's granted roots, and
  `mod.json` has no way to grant one. Write through a shell instead.
- Read a file on another machine with `base64 < "$1"`, not `base64 -w0`, because macOS `base64` has no
  `-w`. PowerShell gets the output in lines; join them before decoding.
- `link.path` is null for a terminal on another machine, so the text as clicked has to be resolved.
- A layout uses the mod only once its root lists `"image-view"` in `"link_handlers"`.

## Done when

- `herdr-app check mods/image-view` passes.
- A Ctrl+click on a PNG path in a local terminal opens the overlay with that picture, and a click
  closes it.
- The same click on a terminal of another machine shows that machine's file, and the copy in
  `data/image-view/` matches the original byte for byte.
- A Ctrl+click on a path to a missing file shows `Cannot show it:` and the reason.
