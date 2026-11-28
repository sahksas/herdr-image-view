# Recipe: image-view

Build a Herdr mod named `image-view` that opens an image large when the person Ctrl+clicks its path
in a terminal.

## Behaviour

- `mod.json`: `{ "place": "none", "link_handlers": [{ "kind": "file", "pattern": "(?i)\\.(png|jpe?g|gif|webp|bmp|svg)$" }] }`.
- `link.js` exports `handleLink({ link, source })`:
  - Take the path from `link.path`; when it is null (a remote terminal), from `link.raw`, without a
    `file://host` prefix and a `:line` suffix, URI-decoded. Expand `~/` with `printenv HOME` on
    `source.machine`; join a relative path to `source.cwd`.
  - Copy the file to `<appHome>/data/image-view/<time>.<ext>`, a new name per click. A mod's
    `fs.writeFile` is refused outside granted roots, so a shell does it: on Windows PowerShell
    (`Copy-Item`, or for another machine `hc exec --on <machine> sh -c 'base64 < "$1"' sh <file>`
    joined and written with `[IO.File]::WriteAllBytes` and `[Convert]::FromBase64String`), elsewhere
    `sh` (`cp`, or the same `hc exec` piped to `base64 -d`). Fail when the copy is empty.
  - Open `openOverlay({ mod: "image-view", kind: "dialog", frame: "none", width: 1, height: 1,
    props: { image, name } })`, or with `{ error }` when anything failed, and return `"handled"`.
- `main.js` draws the overlay: the whole window in `#00000066` (Herdr's dialog dimming shows under
  it), padding 64 top, 36 bottom, 48 at the sides; `image(props.image).size_full()` in the middle
  (it keeps its proportions); the path in 11.5 px `#ffffff99` under it; the error in the theme's
  `blocked` color instead of the picture. A click anywhere closes it with `closeOverlay(props().overlay)`.
