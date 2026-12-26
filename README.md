<div align="center">

<img src="docs/images/icon.png" width="96" height="96" alt="The Bloodstream icon: a red drop with a Play triangle cut out of it, on a dark rounded square">

# Bloodstream

**Find a film or a show, press Play, and watch it while it comes in.**

A Mac app for films and shows that looks like the services you know. It is made in [Blood](https://blood-lang.org), runs on its own, and needs no browser.

[Install](#install) · [The first minutes](#the-first-minutes) · [What it plays](#what-it-plays) · [Your privacy](#what-leaves-your-mac)

<!-- check: docs/images/home.png and docs/images/film.png are there -->
<img src="docs/images/home.png" width="728" alt="Bloodstream's home page: rows of film and show posters, with a sidebar on the left">

</div>

## Install

There is no download yet, so you build it, which takes about a minute. You need a Mac with Apple silicon, macOS 15 or later, Apple’s command line tools (`xcode-select --install`), and [Blood](https://blood-lang.org) 0.0.23, the language Bloodstream is written in.

```sh
git clone https://github.com/erik-kroon/bloodstream.git
cd bloodstream
scripts/bundle --install
open /Applications/Bloodstream.app
```

`scripts/bundle` alone leaves the app in `build/Bloodstream.app`, so that you can try it before you install it. `scripts/bundle --help` tells what else it can do, such as make a disk image for another Mac.

<!-- check: the Local Network question appears, and only when televisions are looked for -->
The first time Bloodstream looks for televisions, macOS asks whether it may find devices on your network. Say yes to send films to a television, or no if you watch only on the Mac. You can change your mind in **System Settings › Privacy & Security › Local Network**.

## The first minutes

<!-- check: each step below, once the pages and the window are done -->

1. Open Bloodstream. The home page shows what is popular, in films and in shows.
2. Type in **Search** to find something by its name.
3. Pick a poster to see what it is about, who is in it, and for a show its seasons and episodes.
4. Press **Play**. Bloodstream finds a source, fetches the start of the film, and plays as soon as it has enough. The rest comes in while you watch.
5. Close it whenever you like. Your **Library** keeps where you stopped, so that you can go on later.

<!-- check: docs/images/film.png -->
<img src="docs/images/film.png" width="728" alt="The page of a film: a wide picture, the title, a short story, the cast, and a red Play button">

Subtitles come from the film itself, or from OpenSubtitles, in the language you choose in **Settings**. You can also send a film to a Chromecast or a television with Google TV on your network, or open it in IINA, VLC or mpv instead. <!-- check: casting and other players work end to end -->

## What it plays

Bloodstream plays with macOS’s own player, so it plays what macOS can. A film in an MP4 file plays as it is. One in an MKV file is repacked while it plays, which takes nothing away from it.

| | Plays | Does not play |
|---|---|---|
| Picture | H.264, H.265 (HEVC), AV1, HDR10 and HLG | VP9, XviD and DivX, Dolby Vision with no picture for other screens |
| Sound | AAC, Dolby Digital, Dolby Digital Plus, Opus, FLAC, MP3 | DTS, Dolby TrueHD |
| Subtitles | SRT and WebVTT files, and text subtitles inside an MKV (also ASS and SSA, as plain text) | Subtitles that are pictures, such as those from a DVD or a Blu-ray |
| File | MP4, M4V, MOV, MKV, WebM | AVI, WMV, MPEG and TS files, disc images |

When there are several sources, Bloodstream picks one that it can play, in the quality you chose, that many people have.

AV1 needs a Mac that decodes it: one with an M3 chip or later. <!-- check: AV1 on an M1 or M2 is refused, or fails kindly -->

## Where films come from

Bloodstream does not have films of its own. It asks add-ons: small web services that speak the protocol of [Stremio](https://www.stremio.com), and tell of titles, of sources, or of subtitles. It comes with four:

- **Cinemeta**, for what is popular, and who is in what. It has no films.
- **Torrentio**, for sources. It is a separate service that lists what other people share. Bloodstream does not run it and does not check what it lists, and much of that is under copyright.
- **Public Domain Movies**, for films whose copyright has run out, which belong to everybody.
- **OpenSubtitles**, for subtitles.

In **Settings** you can turn each of them off, remove it, or add another one by pasting its address. Watch only what you have the right to watch where you live.

Sources are torrents. While you watch, Bloodstream fetches the film from the other people who have it, piece by piece, in the order you need, and shares the pieces it has with them.

## What leaves your Mac

- **To the add-ons,** Torrentio among them: what you search for, and the id of each title whose page you open. That is how they know what to answer.
- **To the other people who have a film,** while it is fetched: your IP address, and the pieces of the film that you have. Anyone in that group can see the address. Use a VPN if you do not want that.
- **To televisions on your network,** if you send a film to one.
- **To nobody else.** There is no account and no tracking. Your library, your settings and what you have watched stay on this Mac.

Requests from Bloodstream do not say who you are or what app asks. <!-- check: no User-Agent or other header names the app -->

Connections to the add-ons are encrypted with Blood’s own TLS. It works, but it has not been audited by security experts yet, so it may have flaws that a skilled attacker on your network could use to read or change what an add-on answers. What they could read is what you search for. What they could change is which titles and sources you are shown. Nothing that Bloodstream sends is a password or a payment.

## Where files are kept

<!-- check: the folders that the app really uses -->

- Films that are being watched, in Bloodstream’s own folder, or in the one you pick in **Settings**. It is kept within the room you give it there (20 GB to begin with), and what you watched longest ago makes room first.
- Your library and settings, in `~/Library/Application Support/Bloodstream`.
- What the add-ons answered, kept for when there is no network, in `~/Library/Caches/Bloodstream`.

To remove Bloodstream completely, move it to the Bin, along with those folders.

## How it is made

Bloodstream is one program in Blood. When it starts, it starts itself a second time as the torrent engine, in a process of its own, so that if the engine ever falls, the film stops and the app does not. The player is macOS’s own, AVFoundation. Between the two, a small server on this Mac hands the film to the player, and repacks an MKV file while it plays.

```sh
blood test app                               # one package, while you work
build/bloodstream look home home.png         # any page as a picture, without a window
scripts/check                                # everything, before a change is done
scripts/bundle                               # the app
```

[AGENTS.md](AGENTS.md) tells how the code fits together, and the rules it keeps.

## Built on

- [BloodTorrent](https://github.com/Illyism/bloodtorrent), the torrent engine, by Ilias Ism. MIT license.
- [Blood](https://github.com/anomalyco/blood) and its packages: `ui` for the window, `http` and `tls` for the web, `image` for the posters and the icon. MIT license.
- [mackit](https://github.com/erik-kroon/mackit), for talking to macOS. MIT license.
- The add-ons above, which are services of their own, with their own terms.

Bloodstream is not made by, or connected with, Stremio, OpenSubtitles or any film studio.
