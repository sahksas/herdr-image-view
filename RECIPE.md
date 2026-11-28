# image-view

Ctrl+click an image path in a terminal to show the image over the whole window. Works for terminals
on this computer and on other machines.

![image-view](preview.png)

## What you see

- An overlay covering the window, no frame, backdrop `#00000066`.
- Padding 64px top, 36px bottom, 48px left and right.
- The image, scaled to fit, centered.
- 14px below it, the full path in 11.5px `#ffffff99` text, one line, truncated.
- If the file can't be read: `Cannot show it: <reason>` in 13px, theme color `blocked`.

## How it behaves

- Triggers on paths ending in `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.bmp`, `.svg` (any case),
  plain or `file://`.
- `~/` is the home on the terminal's machine; relative paths are from the terminal's folder.
- Each click copies the file again, so changed images show current. Only the latest copy is kept.
- Click or Esc closes it.

## Built from

- `mods/image-view/mod.json`:
  `{ "place": "none", "link_handlers": [{ "kind": "file", "pattern": "(?i)\.(png|jpe?g|gif|webp|bmp|svg)$" }] }`.
- `mods/image-view/link.js`, `handleLink({ link, source })`:
  - Path: `link.path`, or for another machine `link.raw` with `file://host` and `:line:col` removed,
    URI-decoded. `~/` via `exec("printenv", ["HOME"], { on: source.machine })`; relative paths
    joined to `source.cwd`.
  - Deletes earlier copies, then copies to `<appHome()>/data/image-view/<Date.now() base 36>.<ext>`:
    - Windows: `powershell` `Copy-Item`, or `hc exec --on <machine> sh -c 'base64 < "$1"'` decoded
      with `[Convert]::FromBase64String` and `[IO.File]::WriteAllBytes`.
    - Elsewhere: `sh` `cp`, or the same `hc exec` piped to `base64 -d`.
    - An empty copy is an error.
  - `openOverlay({ mod: "image-view", kind: "dialog", frame: "none", width: 1, height: 1, props })`,
    `props` `{ name, image }` or `{ name, error }`; returns `"handled"`.
- `mods/image-view/main.js`: draws `props()` with `image(props.image).size_full()`; a click calls
  `closeOverlay`.
- The layout root lists `"image-view"` in `link_handlers`.

## Watch out

- `image()` only shows files inside the app home, so the file is copied there.
- `fs.writeFile` is refused outside granted roots and `mod.json` can't grant one: copy with a shell.
- Use `base64 < "$1"`, not `base64 -w0`: macOS has no `-w`. Join PowerShell's output lines before
  decoding.
- `link.path` is null for a terminal on another machine.

## Done when

- `herdr-app check mods/image-view` passes.
- Ctrl+click on a local PNG path shows it; a click closes it.
- The same on another machine's terminal shows that file, and the copy in `data/image-view/` matches
  it byte for byte.
- A missing file shows `Cannot show it:` with the reason.
