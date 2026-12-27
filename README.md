# Song Sorter

A desktop app for ranking your music through head-to-head comparisons, instead
of guessing where a song belongs in a flat list.

This repo hosts **downloads and release notes only**. There's no source code here.

## Download

Grab the latest build from [Releases](../../releases/latest):

| File | For |
|---|---|
| `SongSorter-app.zip` | Windows |
| `SongSorter-app-x86_64.AppImage` | Linux, updates itself |
| `SongSorter-app-linux-x86_64.tar.gz` | Linux, tells you when there is an update |
| `SongSorter.zip`, `SongSorter.tar.gz` | version 5.1.0, only for moving from 5.x |

## Requirements

- Windows 10 or 11, 64-bit, **or** a 64-bit desktop Linux.
- Nothing else to install. It doesn't need Java.

## Coming from Song Sorter 5

**Windows.** Don't download anything. You update twice, inside the app. Open Song Sorter and
take the update: it says 6, but this first one brings 5.1.0. 5.1.0 then offers 6: take that
too. It moves every collection to the new app, then opens it. This can take a minute with no
window: don't open Song Sorter meanwhile. The move can't be undone. If it fails, 5.1.0 says so
and opens as before, with nothing lost.

**Linux.** Close Song Sorter. In the folder that holds your `SongSorter` folder, run
`tar -xzf SongSorter.tar.gz` (5.1.0): it replaces the program and leaves your `data`. Open it
and press **Move**. Then download the AppImage and run it: it brings your collection in.

**On 4.9, and it says Song Sorter is open in another window?** It isn't: 4.9 can't
update itself until one line is added. Close Song Sorter. Open
`%LOCALAPPDATA%\Programs\SongSorter\app\SongSorter.cfg` in Notepad, and under the
line `[Application]` add the line `win.norestart=true`. Save, open Song Sorter and
press **Update and Restart**.

## Running it on Windows

1. Open `SongSorter-app.zip` and run `SongSorter.exe`.
2. Windows will likely show a **“Windows protected your PC”** SmartScreen
   warning. That's expected: the app has no Windows certificate (they cost money,
   and this is a free personal project). Click **More info → Run anyway**.
3. Click **Install**. Song Sorter installs for you alone, in your user folder, with
   no admin rights. It adds itself to the Start menu, to the desktop if you leave that
   ticked, and to **Settings › Apps**, where you can uninstall it.
4. The first window offers **Clean Up**, which moves the download to the Recycle Bin.

Lost a shortcut? Run the download again: it puts it back.

**Just trying it?** **Try Without Installing** runs it from its folder with its own
collection, empty or copied from your installed one, and never installs. A
`portable.txt` beside the exe marks it; delete that to install.

## Running it on Linux

Nothing is installed; put the file anywhere.

```
chmod +x SongSorter-app-x86_64.AppImage
./SongSorter-app-x86_64.AppImage
```

Or unpack `SongSorter-app-linux-x86_64.tar.gz` and run the `SongSorter` in it.

## Your data

Everything you do (rankings, groups, Boop and so on) is saved in your collection:

- **Windows:** `%LOCALAPPDATA%\SongSorter\Collections\Main`
- **Linux:** `~/.local/share/SongSorter/Collections`

**Settings › App** opens the folder. Two services or two people can each have a collection
(**Settings › App › Collections › New**). One is open at a time. Updating, repairing or
uninstalling never touches them unless you ask.

Each time it opens, Song Sorter copies your rankings and settings into the collection's
`safety` folder, keeping the last ten. If a file gets damaged, the app puts back the newest
good copy and tells you.

**It updates itself** (Windows, and the AppImage). A few seconds after it opens, Song Sorter
says when a new version is out. **Update and Restart** swaps it in and opens again. **Later**
leaves an **Update** button on the bottom bar. A copy of each collection is kept first. Every
download is signed, and an update that isn't signed is refused.

## Connecting a music service

Song Sorter ranks songs without one, but importing and publishing playlists needs
Spotify or YouTube Music. **One collection uses one service**; **Settings ▸
Account** is where you log in and switch.

### Spotify

The public download doesn't include Spotify keys. Either:

- ask for a copy that's set up for you (your Spotify account also has to be
  added on the developer side while the app is in early access), or
- create your own app at the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard),
  with the redirect URI `http://127.0.0.1:8888/callback`. Then in Song Sorter, **Settings ▸
  Account ▸ Spotify ▸ Set Up** takes its Client ID and Client secret.

You always log in with **your own** Spotify account. The login is kept by Windows (on
Linux, in your collection's folder) and is never part of a download.

**Playing songs.** Song Sorter plays through whatever device Spotify is already
playing on: your phone, your desktop app, wherever. It needs **Spotify Premium**, and
**something already playing**: start any track first.

If Spotify won't start a song directly, the app plays it through a private
playlist called **Song Sorter Now Playing**.

### YouTube Music

You need a free Google Cloud project with **YouTube Data API v3** enabled,
yourself added as a test user on the consent screen, and an OAuth client of type
**Desktop app**. **Settings ▸ Account ▸ YouTube Music ▸ Set Up** takes its client ID and
client secret.

- Google expires the login after **seven days** while the consent screen is in
  Testing. The app says so and offers to log in again.
- There's a **daily budget** of 10,000 units. Reading is nearly free; adding or
  moving one song costs 50. An update says what each playlist costs before it writes.
- Playing songs from inside the app is Spotify-only.

## Font

The app draws in [Figtree](https://github.com/erikdkennedy/figtree), by Erik
Kennedy, under the SIL Open Font License 1.1.

## Found a bug, or have feedback?

Open an issue on this repo's [Issues](../../issues) tab.

## What's new

See [Releases](../../releases) for version history.

[![Made with Slint](https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-whitebg.png)](https://slint.dev)
