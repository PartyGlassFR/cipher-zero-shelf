# Cipher Zero App Shelf

The catalog behind the **Shelf** app on Cipher Zero. Every app here is a CipherScript program; the device reads
`shelf.txt`, shows each app as a record sleeve, and downloads the `.cpz` while the record spins.

Apps run in the CipherScript sandbox: they can draw, beep and read buttons, store files only under `/cipher/` and
`/data/`, and touch only the lab pins (1, 2, 17, 47). Every download is checked against its size and CRC32 before
it's saved.

## Add an app

From the Cipher Zero project:

```
python tools/shelf.py new shelf my_app --from path/to/my_app.csz --title "My App" --author you --kind game
```

Then, in `apps/my_app/`:

- `app.json`: title (max 20 chars), author, kind (`game`, `tool`, `toy` or `music`), about (one line, max 40 chars), version
- `cover.png` (optional): any size, it's squashed to a 32x32 black-and-white sleeve. Bold shapes read best.
  Without one, a pattern is generated from the app's id.

Build and publish:

```
python tools/shelf.py build shelf
git add -A && git commit -m "Add My App" && git push
```

`build` compiles every app to `apps/<id>/<id>.cpz` and rewrites `shelf.txt`. Commit both. Bump `version` in
`app.json` when you change an app, and devices that have it will offer the update.
