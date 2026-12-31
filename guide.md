---
title: Purr Music guide
permalink: /guide/
---

# Guide

Most of this works the same everywhere. What’s special about a device is under its own heading: [iPhone and iPad](#iphone-and-ipad), [Mac](#mac), [Apple TV](#apple-tv), [Apple Watch](#apple-watch), [Android](#android), [Wear OS](#wear-os), [Linux](#linux) and [the car](#in-the-car).

## What you need

- A [Music Assistant](https://www.music-assistant.io/) server, version 2.10 or later
- A user name and password for that server
- A device that [Purr runs on](index.md#where-it-runs)

## Sign in

1. Open Purr. If it asks to use your local network (Android calls this **Nearby devices**), allow it. That’s how it finds your server.
2. Choose your server under **Found on your network**, or type its address, such as `http://192.168.1.5:8095`.
3. Enter your user name and password, then choose **Connect**.

Type `http://` if your server doesn’t use HTTPS. Without it, Purr assumes `https://`.

Watches sign in from your phone: see [Apple Watch](#apple-watch) and [Wear OS](#wear-os).

## Choose where music plays

Tap the speaker button at the top right to open **Output**.

- **Tap a name** to switch to that speaker, or to **This device** to listen on the device in front of you.
- **Tap the two arrows** to move the music to that speaker.
- **Tick the circles** to play in several rooms together. Each room has its own volume.

<div class="shots">
<img class="phone" src="{{ '/images/android-speakers.webp' | relative_url }}" alt="The Output sheet on an Android phone, with Kitchen and Living Room playing together" width="540" height="1200">
<img class="phone" src="{{ '/images/iphone-speakers.webp' | relative_url }}" alt="The Output sheet on an iPhone" width="540" height="1174">
</div>

Purr doesn’t switch speakers by itself while you’re using it. To choose which one it starts with, go to Settings › Player & speakers › Player on launch.

## Find something to play

- **Home** shows what you played recently and suggestions from your server. Choose the rows and their order in Settings › Home & library › Home screen.
- **Library** holds your artists, albums, tracks, playlists, podcasts, audiobooks, radio and genres.
- **Search** looks in your library. To look in every source connected to your server, change **Library** to **All sources** in the search field.
- Touch and hold almost anything to see more actions, such as adding it to a playlist. On a computer, right-click.

## Now Playing and the queue

Tap the small player at the bottom to open Now Playing, then switch between **Queue** and **Lyrics**.

<div class="shots">
<img class="phone" src="{{ '/images/iphone-now-playing.webp' | relative_url }}" alt="Now Playing on an iPhone" width="540" height="1174">
<img class="phone" src="{{ '/images/iphone-lyrics.webp' | relative_url }}" alt="Lyrics on an iPhone" width="540" height="1174">
<img class="phone" src="{{ '/images/android-now-playing.webp' | relative_url }}" alt="Now Playing on an Android phone" width="540" height="1200">
</div>

- On a phone or tablet, swipe a track right to play it next, or left to add it to the end of the queue. You can change both in Settings › Gestures.
- **∞** keeps music playing when the queue runs out.
- **The two arrows** turn crossfade on or off.
- **The moon** sets a sleep timer.

## Jukebox

Jukebox fills the screen with your covers, so you can flip through artists, albums or the queue. Open it with the cover button at the top of Now Playing, or tap the cover itself. You can turn it off in Settings › Jukebox.

<div class="shots">
<img class="phone" src="{{ '/images/android-jukebox.webp' | relative_url }}" alt="Jukebox on an Android phone" width="540" height="1200">
</div>

## Podcasts and audiobooks

Purr remembers where you stopped. To see unfinished ones on Home, turn on Continue listening in Settings › Home & library › Home screen. In Now Playing you can change the speed and jump between chapters. Choose how far the skip buttons jump in Settings › Player & speakers.

## Make it yours

Most of this is in Settings on phones, tablets and computers. The Apple TV and the watches have a shorter list.

### Themes and looks

<div class="shots">
<img class="phone" src="{{ '/images/theme-nord.webp' | relative_url }}" alt="Home in the Nord theme" width="540" height="1174">
<img class="phone" src="{{ '/images/theme-synthwave.webp' | relative_url }}" alt="Home in the Synthwave ’84 theme" width="540" height="1174">
<img class="phone" src="{{ '/images/theme-gruvbox-light.webp' | relative_url }}" alt="Home in the Gruvbox Light theme" width="540" height="1174">
</div>

In Settings › Appearance:

- **Theme:** follow your device’s light or dark setting, or pick one of about 50 themes, such as Nord, Dracula, Catppuccin, Gruvbox or Solarized. You can also import a VS Code color theme and change its colors.
- **Album-art theming** tints Now Playing with the colors of the cover.
- **Tile size** makes covers bigger or smaller. In a grid you can also pinch.
- **Show provider icons** marks each cover with the service it comes from.

Jukebox has its own page, where you choose its background and whether the covers have a reflection.

### Gestures

<div class="shots">
<img class="phone" src="{{ '/images/iphone-gestures.webp' | relative_url }}" alt="The Gestures settings on an iPhone" width="540" height="1174">
</div>

In Settings › Gestures:

- **Swipe right** and **Swipe left on tracks** can each play next, add to the queue, play now, like, dislike, add to a playlist, go to the artist or album, show credits or start a radio. Or turn them off.
- **Swipe to change track** lets you swipe the small player or the cover sideways for the next or previous track.
- **Tap cover** and **Double-tap cover** choose what the cover in Now Playing opens: Jukebox, the album or the artist.
- **Swipe between library tabs** moves between Artists, Albums and the rest. It’s only on phones and tablets.

### Home, library and playback

- **Home & library:** which tab Purr opens to, which rows Home shows and in what order, and which tabs the library has. You can also hide everything that isn’t in your library.
- **Player & speakers:** which speaker Purr starts with, how far the skip buttons jump, and whether other apps can play on this device.
- **Streaming:** the sound quality Music Assistant sends to this device.

## Away from home

Your server is usually reachable only at home. To use Purr elsewhere, give it a second address, which it uses when the first one doesn’t answer.

### The easy way: Tailscale

[Tailscale](https://tailscale.com/) connects your devices privately, so you don’t open your server to the internet.

1. [Install Tailscale](https://tailscale.com/download) on the computer that runs Music Assistant and on your phone, tablet or laptop. Sign in to the same account on both.
2. In Tailscale, find that computer’s address. It starts with `100.`
3. In Purr, while connected at home, go to Settings › Account and choose **Add secondary address**. On an iPhone, iPad or Mac it’s under **Connection**.
4. Enter the Tailscale address with `http://` and the port, such as `http://100.101.102.103:8095`.

Use the number, not the name ending in `.ts.net`: that name needs HTTPS. An Apple Watch can’t reach a Tailscale address by itself.

On an iPhone, iPad, Mac or Apple TV, cover art may be missing while you’re connected through a Tailscale address. Playing music still works.

### Your own web address

If your server already has a web address with HTTPS, add that as the secondary address instead.

Either way, Purr checks that both addresses reach the same server before it saves the second one. It tries your home address first each time it connects.

## iPhone and iPad

Lock-screen controls and widgets show what’s playing, and Siri and the Shortcuts app can control it.

### Siri and Shortcuts

Try “Play music on Purr”, “Pause Purr”, “What’s playing on Purr” or “Move the music to Kitchen on Purr”.

In the Shortcuts app you can build a scene, for example a good-night one:

1. **Set Speaker Volume**: Bedroom to 15
2. **Play Item on Speaker**: an audiobook on Bedroom
3. **Set Sleep Timer**: Bedroom, at the end of the chapter

Stopping at the end of a chapter needs Music Assistant 2.11 or later.

## Mac

<div class="shots">
<img class="wide" src="{{ '/images/mac-home.webp' | relative_url }}" alt="Home on a Mac" width="1240" height="800">
<img class="wide" src="{{ '/images/mac-now-playing.webp' | relative_url }}" alt="Now Playing on a Mac, with the queue beside it" width="1240" height="800">
</div>

Purr for Mac is a Mac app of its own, not the iPad one. It has the same library, speakers, Jukebox and lyrics.

- Add a Purr widget to the desktop or Notification Center.
- Build scenes in the Shortcuts app, as on the iPhone.
- Press ⌘→ or ⌘← for the next or previous track, ⌘↑ or ⌘↓ for the volume, and ⌘R to reload the page you’re on.

## Apple TV

<div class="shots">
<img class="wide" src="{{ '/images/apple-tv-home.webp' | relative_url }}" alt="Home on an Apple TV" width="1280" height="720">
<img class="wide" src="{{ '/images/apple-tv-now-playing.webp' | relative_url }}" alt="Now Playing on an Apple TV" width="1280" height="720">
</div>

The Apple TV is a speaker itself: open Purr, pick something, and it plays through your TV or receiver. You can choose another speaker instead.

- Starting something opens Now Playing on the full screen.
- Play/Pause on the Siri Remote works anywhere in Purr.
- Jukebox has its own place in the sidebar.

## Apple Watch

<div class="shots">
<img class="watch" src="{{ '/images/apple-watch.webp' | relative_url }}" alt="Now Playing on an Apple Watch" width="416" height="496">
</div>

Sign in on your iPhone first, then open Purr on the watch. It signs in by itself. If it doesn’t, go to Settings › Account on the iPhone and tap **Sync session to watch**.

Choose a speaker, change the queue, read lyrics or set a sleep timer from your wrist. Turn the Digital Crown to change the volume. A complication on the watch face shows what’s playing.

## Android

<div class="shots">
<img class="phone" src="{{ '/images/android-home.webp' | relative_url }}" alt="Home on an Android phone" width="540" height="1200">
<img class="phone" src="{{ '/images/android-now-playing.webp' | relative_url }}" alt="Now Playing on an Android phone" width="540" height="1200">
</div>

- Control the music from the notification and the lock screen.
- Add the Purr widget to your home screen to see and control what’s playing.
- The phone’s volume buttons change the volume of the speaker you’ve chosen. If it’s in a group, they change the whole group.
- Your password manager can fill in your sign-in.

## Wear OS

<div class="shots">
<img class="watch round" src="{{ '/images/wear-os.webp' | relative_url }}" alt="Now Playing on a Wear OS watch" width="454" height="454">
</div>

Sign in on your Android phone first, then open Purr on both. The watch signs in by itself. If your phone isn’t nearby, wait a few seconds and choose **Enter server manually**.

Search, browse your library, choose a speaker, change the queue, read lyrics or set a sleep timer. Turn the crown or bezel to change the volume. A complication on the watch face shows what’s playing.

## Linux

<div class="shots">
<img class="wide" src="{{ '/images/linux-now-playing.webp' | relative_url }}" alt="Now Playing on a Linux computer, with the queue beside it" width="1180" height="760">
</div>

Purr works with your desktop’s media controls and media keys, and adds a tray icon where the desktop supports one.

| Keys | What they do |
| --- | --- |
| Ctrl + → or ← | Next or previous track |
| Ctrl + Shift + ↑ or ↓ | Volume |
| Ctrl + plus or minus | Bigger or smaller covers |
| Ctrl + 0 | Covers back to normal size |
| Esc | Back |

## In the car

With CarPlay or Android Auto, Purr always plays from your phone. The speaker you had chosen at home is left alone.

Something not working? See [Questions and answers](faq.md).
