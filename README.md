# wawa

A small floating music player for Windows 10 and 11. It brings your local music and your streaming playlists into one library and stays out of the way while you play or work.

## Get it

1. Download **wawa.exe** from the [newest version](https://github.com/ficcc/wawa-app/releases/latest).
2. Put it into a folder of its own that you can write to, for example `Documents\wawa`. Not into `Program Files`: wawa couldn't update itself there.
3. Open it. A small round button appears on your screen, and an icon beside the clock.

**Windows warns you the first time** ("Windows protected your PC"), because wawa isn't signed with a bought certificate. If you got it from this page: **More info**, then **Run anyway**.

To remove wawa:

1. If you connected Spotify or Tidal, disconnect them under **Settings > Accounts**. The sign-ins are kept by Windows (Credential Manager), not in a folder.
2. Quit wawa from the icon beside the clock and delete its folder.
3. Delete `%APPDATA%\wawa` (your library and settings) and `%LOCALAPPDATA%\wawa` (songs from YouTube that were kept to play them again, 500 MB at most, and small copies of covers).

Your music files are never changed or deleted.

## New versions

**Settings > About > Check for updates.** wawa also looks by itself once a day; a dot on the Settings button says there is something. It only looks. The new version is downloaded when you press **Update**, and starts with **Restart now** or the next time you open wawa. You can switch the looking off.

For that, wawa asks GitHub for one public file. Nothing about you or your music is sent; GitHub sees your internet address, as with any page. wawa only takes versions that are signed with the key of its maker.

If a new version doesn't start: beside `wawa.exe` there is `wawa.exe.old`, the version before. Delete `wawa.exe` and rename the old one to `wawa.exe`.

## What goes over the internet

- Playlists you add and songs you play from them: the services themselves, and YouTube for the sound.
- Only if you switch on **Show my song in Discord**: the song goes to Discord, and its title and artist to Deezer to find the cover.
- Looking for new versions, as above.

There are no accounts at wawa, no ads and no statistics.

## Source code

wawa is free software under the GNU General Public License, version 3: you may use, share and change it, and pass it on under the same licence. It comes with no warranty. The source code of each version is beside it on the [releases page](https://github.com/ficcc/wawa-app/releases), as `wawa-<version>-source.zip`. The licences of what is built in are in `LICENCES.txt`.

To build it you need [Rust](https://rustup.rs) 1.95 or newer with the C++ build tools of Visual Studio:

```
cargo build --release --locked
```

The program is then `target\release\wawa.exe`. The versions on the releases page are built with `RUSTFLAGS=-C target-feature=+crt-static`.
