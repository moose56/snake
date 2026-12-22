# Snake

A classic Snake game that runs in your browser.

## Play

**[Play Snake in your browser](https://moose56.com/snake/)**

There's nothing to install. It works in any up-to-date version of Chrome, Edge, Firefox or Safari.

## Download

Every version is listed on the [Releases](https://github.com/moose56/snake/releases) page. The newest one is marked **Latest**.

Each release includes:

| File | What it is |
|---|---|
| `snake-web-vX.Y.Z.zip` | The browser version, for playing offline |
| `snake-web-vX.Y.Z.zip.sha256` | A checksum to check the download isn't damaged |

Releases marked **Pre-release** are test builds and may have bugs.

GitHub also adds "Source code" downloads to every release. These only contain this README, not the game.

## Play offline

1. Download and unzip `snake-web-vX.Y.Z.zip`.
2. Open `index.html` in your browser.

## Check your download (optional)

Put the `.zip` and `.sha256` files in the same folder, then run:

```bash
# Linux
sha256sum -c snake-web-vX.Y.Z.zip.sha256

# macOS
shasum -a 256 -c snake-web-vX.Y.Z.zip.sha256
```

If you see `OK`, the file is fine.

## Problems

If the game doesn't load, try a hard refresh (**Ctrl+Shift+R**, or **Cmd+Shift+R** on a Mac). Your browser may still be using an older version.
