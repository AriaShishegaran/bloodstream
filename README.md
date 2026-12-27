<div align="center">

<img src="docs/images/icon.png" width="96" height="96" alt="The Bloodstream icon: a Play triangle of square dots in the middle of a black rounded square, light on its left and red toward its tip">

# Bloodstream

**Find a film or a show, press Play, and watch it while it comes in.**

A Mac app for films and shows that looks like the services you know. It is made in [Blood](https://blood-lang.org), runs on its own, and needs no browser.

[Install](#install) · [What it can do](#what-it-can-do) · [Keys](#keys) · [What it plays](#what-it-plays) · [Your privacy](#what-leaves-your-mac)

<img src="docs/images/home.png" width="728" alt="Bloodstream's home page: the film you were watching in large, with a button to go on, and a sidebar on the left">

</div>

## Install

**[Download Bloodstream](https://github.com/erik-kroon/bloodstream/releases/latest)**, open the disk image, and drag Bloodstream to Applications. You need a Mac with Apple silicon and macOS 15 or later.

The download has no certificate from Apple yet, so macOS stops it the first time you open it. To allow it, open **System Settings › Privacy & Security**, scroll down to the line about Bloodstream, and choose **Open Anyway**. You do this once for each version. If you would rather not, build it yourself: then macOS does not ask.

### Not in the download yet

This page describes the newest code. The download is version 0.1.1, and these came after it. To have them now, build it yourself.

- The large window can be closed while a film floats, and the film plays on.
- Of several sources it takes the one with the best picture that your connection carries. Version 0.1.1 takes the one that begins first.
- A jump to a far part of a film takes a few seconds. In 0.1.1 one could wait for a minute.
- Posters and pictures are sharper.
- The small window can be sized by its edges too, and the pointer shows where.
- Bloodstream brings its own ffmpeg, so that a film can go to a television as an MKV, with 5.1 sound, or while it is still coming in. When an episode is over there, the next one follows, and the Mac stays awake for it. This is new, and has not been tried with a television yet.
- A film whose sound is DTS or Dolby TrueHD plays, from an MKV: that ffmpeg makes the sound into Dolby Digital Plus while it plays. Version 0.1.1 took another source for such a film. The sound menu also says what sort each sound is.

### Build it yourself

This takes about a minute. You need Apple’s command line tools (`xcode-select --install`), and [Blood](https://blood-lang.org) 0.0.23, the language Bloodstream is written in.

```sh
git clone https://github.com/erik-kroon/bloodstream.git
cd bloodstream
scripts/bundle --install
open /Applications/Bloodstream.app
```

`scripts/bundle` alone leaves the app in `build/Bloodstream.app`, so that you can try it before you install it. `scripts/bundle --help` tells what else it can do, such as make a disk image for another Mac.

To send more than an MP4 to a television, and to hear DTS and Dolby TrueHD, run `scripts/ffmpeg` once before `scripts/bundle`. It builds ffmpeg from its source, with only what Bloodstream uses, in about a minute.

The first time Bloodstream looks for televisions, macOS may ask whether it may find devices on your network. Say yes to send films to a television, or no if you watch only on the Mac. You can change your mind in **System Settings › Privacy & Security › Local Network**.

## What it can do

- **Search by typing, on any page.** Return opens the first thing it found, and Command-Return plays it right away.
- **Go on where you stopped.** Every film and episode keeps its place, and the home page begins with the last one.
- **Watch a show through.** When the credits begin, a card offers the next episode, and it plays by itself when this one is over. An intro can be skipped if the file says where it is. After three episodes that nobody touched, Bloodstream asks whether you are still there.
- **Let the film float.** Press P, and it plays on in a small window over all your apps, while you look around for the next one or do something else. Drag it anywhere, and make it larger or smaller by any edge or corner.
- **Jump without fear.** While you hold the bar, the picture follows it. Command-Z brings you back to where a far jump began.
- **Subtitles that fit.** They come from the film itself or from OpenSubtitles, in the language you choose in **Settings**. When they are early or late, `[` and `]` move them. What you choose for one show is kept for that show.
- **Media keys, headphones and Control Center** do what they do with music.
- **Light or dark,** with more or fewer posters on each row.
- **Live channels and events,** if you add an add-on that has them. Bloodstream brings none.

<img src="docs/images/show.png" width="728" alt="The page of a show in Bloodstream: its poster, what it is about, a button to go on with the episode you were in, and its seasons and episodes">

## The first minutes

1. Open Bloodstream. The home page shows what is popular, in films and in shows.
2. Start typing, on any page, to find something by its name.
3. Pick a poster to see what it is about, who is in it, and for a show its seasons and episodes.
4. Press **Play**. Bloodstream finds a source, fetches the start of the film, and plays as soon as it has enough. The rest comes in while you watch, and you can skip to a part that is not here yet.
5. Close it whenever you like. Your **Library** keeps where you stopped, so that you can go on later.

<img src="docs/images/film.png" width="728" alt="The end of an episode in Bloodstream, with subtitles, the controls at the bottom, and a card that offers the next episode">

If you would rather watch in IINA, VLC or mpv, choose that player in **Settings**.

## Keys

Everything can be done without a mouse. Arrows go to the nearest thing, Return presses it, Escape goes back, and letters search.

| On the pages | |
|---|---|
| Command-Return | Play a poster right away, or choose the source of a title or an episode |
| Command-1 to 4 | Home, Films, Shows, Library |
| Command-, | Settings |
| Command-S, Command-E | Save it, or mark it as seen |

| While a film plays | |
|---|---|
| Space | Play and pause |
| Left and Right | 10 seconds. With Shift a minute, with Option a chapter |
| 0 to 9 | To that tenth of the film |
| Up and Down, M | Louder and quieter, mute |
| F, P | Full screen, small window |
| C, S | Subtitles on and off, other sources |
| N | The next episode |
| Command-Z | Back to where a far jump began |

The rest of them, and why each page works as it does, is in [docs/ux.md](docs/ux.md).

## What it plays

Bloodstream plays with macOS’s own player, so it plays what macOS can. A film in an MP4 file plays as it is. One in an MKV file is repacked while it plays, which takes nothing away from it.

| | Plays | Does not play |
|---|---|---|
| Picture | H.264, H.265 (HEVC), AV1, HDR10 and HLG | VP9, XviD and DivX, Dolby Vision with no picture for other screens |
| Sound | AAC, Dolby Digital, Dolby Digital Plus, Opus, FLAC, MP3, and DTS and Dolby TrueHD in an MKV | DTS and Dolby TrueHD in an MP4 |
| Subtitles | SRT and WebVTT files, and text subtitles inside an MKV (also ASS and SSA, as plain text) | Subtitles that are pictures, such as those from a DVD or a Blu-ray |
| File | MP4, M4V, MOV, MKV, WebM | AVI, WMV, MPEG and TS files, disc images |

When there are several sources, Bloodstream picks one that it can play in the quality you chose: the one with the best picture that your connection carries easily. How fast that is, it learns from the films you watch.

AV1 needs a Mac that decodes it: one with an M3 chip or later.

macOS does not play DTS and Dolby TrueHD. Bloodstream makes them into Dolby Digital Plus as the film plays, with the ffmpeg that it brings along, so a film with them begins a moment later.

### Not tried yet

Bloodstream is new, and some of it has only been tried in parts: films in IINA, VLC or mpv, AV1 on a Mac with an M1 or M2 chip, and DTS and Dolby TrueHD, which were tried with 5.1 sound made for the test and not yet with a film from a disc. If one of these does not work for you, please [say so](https://github.com/erik-kroon/bloodstream/issues).

**Films on a television are new.** There is a button for a Chromecast or a television with Google TV. Version 0.1.1 sends only an MP4 whose sound is in stereo, and only once all of it is here. With the ffmpeg that Bloodstream now brings along, an MKV, 5.1 sound and a film that is still coming in can go too, but that has not been tried with a television yet. The subtitles and the sound that you chose go along.

## Where films come from

Bloodstream does not have films of its own. It asks add-ons: small web services that speak the protocol of [Stremio](https://www.stremio.com), and tell of titles, of sources, or of subtitles. It comes with four:

- **Cinemeta**, for what is popular, and who is in what. It has no films.
- **Torrentio**, for sources. **It is off until you turn it on in Settings.** It is a separate service that lists what other people share. Bloodstream does not run it and does not check what it lists, and much of that is under copyright.
- **Public Domain Movies**, for films whose copyright has run out, which belong to everybody.
- **OpenSubtitles**, for subtitles.

In **Settings** you can turn each of them on or off, remove it, or add another one by pasting its address. Watch only what you have the right to watch where you live.

Sources are torrents. While you watch, Bloodstream fetches the film from the other people who have it, piece by piece, in the order you need, and shares the pieces it has with them.

## What leaves your Mac

- **To the add-ons that are on:** what you search for, and the id of each title whose page you open. That is how they know what to answer.
- **To the other people who have a film,** while it is fetched: your IP address, and the pieces of the film that you have. Anyone in that group can see the address. Use a VPN if you do not want that.
- **To televisions on your network,** if you send a film to one.
- **To nobody else.** Bloodstream has no account and no tracking. Your library, your settings and what you have watched stay on this Mac.

Bloodstream asks the add-ons the way every Mac app reaches the web, over an encrypted connection that macOS checks. It sends no cookies, and does not say who you are, which languages you use, or which app asks.

## Where files are kept

- Films that are being watched, in `~/Library/Caches/Bloodstream/films`. They are kept within the room you give them in **Settings** (20 GB to begin with), and what you watched longest ago makes room first.
- What the add-ons answered, kept for when there is no network, in `~/Library/Caches/Bloodstream/answers`.
- Your library and settings, in `~/Library/Application Support/Bloodstream`.

To remove Bloodstream completely, move it to the Bin, along with those folders.

## How it is made

Bloodstream is one program in Blood. When it starts, it starts itself a second time as the torrent engine, in a process of its own, so that if the engine ever falls, the film stops and the app does not. The player is macOS’s own, AVFoundation. Between the two, a small server on this Mac hands the film to the player, and repacks an MKV file while it plays.

```sh
blood test app                               # one package, while you work
build/bloodstream look home home.png         # any page as a picture, without a window
scripts/check                                # everything, before a change is done
scripts/pictures                             # the pictures on this page, taken anew
scripts/ffmpeg                               # once: Bloodstream's own ffmpeg, which the app brings along
scripts/bundle                               # the app
```

[AGENTS.md](AGENTS.md) tells how the code fits together, and the rules it keeps.

## Built on

- [BloodTorrent](https://github.com/Illyism/bloodtorrent), the torrent engine, by Ilias Ism. MIT license. Until [a change for faster skipping](https://github.com/Illyism/bloodtorrent/pull/1) and one for televisions are in it, Bloodstream uses [a copy that has both](https://github.com/erik-kroon/bloodtorrent/tree/cast-launch).
- [Blood](https://github.com/anomalyco/blood) and its packages: `ui` for the window, and `image` for the posters and the icon. MIT license.
- [mackit](https://github.com/erik-kroon/mackit), for talking to macOS. MIT license.
- [FFmpeg](https://ffmpeg.org) 9.1, for films on a television and for DTS and Dolby TrueHD, built from its source with only what Bloodstream uses. LGPL 2.1 or later: [licenses/FFmpeg.txt](licenses/FFmpeg.txt) says how it was built, and where its source is.
- The add-ons above, which are services of their own, with their own terms.

Bloodstream is not made by, or connected with, Stremio, OpenSubtitles or any film studio.

## License

[MIT](LICENSE). That is for Bloodstream itself, not for the films, or for what the add-ons say. The licenses of what it is built on are in [licenses](licenses), and in the app.
