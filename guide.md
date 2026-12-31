---
title: Purr Music guide
permalink: /guide/
---

# Guide

For the iPhone and iPad app.

## What you need

- A [Music Assistant](https://www.music-assistant.io/) server, version 2.10 or later
- A user name and password for that server
- An iPhone or iPad with iOS or iPadOS 26.1 or later

## Sign in

1. Open Purr and allow it to use your local network. That’s how it finds your server.
2. Tap your server under **Found on your network**, or type its address, such as `http://192.168.1.5:8095`.
3. Enter your user name and password, then tap **Connect**.

Type `http://` if your server doesn’t use HTTPS. Without it, Purr assumes `https://`.

## Choose where music plays

Tap the speaker button at the top right to open **Output**.

- **Tap a name** to switch to that speaker, or to **This device** to listen on your iPhone or iPad.
- **Tap the two arrows** to move the music to that speaker.
- **Tick the circles** to play in several rooms together. Each room has its own volume.

Purr doesn’t switch speakers by itself while you’re using it. To choose which one it starts with, go to Settings › Player & speakers › Player on launch.

## Find something to play

- **Home** shows what you played recently and suggestions from your server. Choose the rows and their order in Settings › Home & library › Home screen.
- **Library** holds your artists, albums, tracks, playlists, podcasts, audiobooks, radio and genres.
- **Search** looks in your library. To look in every source connected to your server, change **Library** to **All sources** in the search field.
- Touch and hold almost anything to see more actions, such as adding it to a playlist.

## Now Playing and the queue

Tap the small player at the bottom to open Now Playing. **Queue** and **Lyrics** are at the bottom of the screen.

- Swipe a track right to play it next, or left to add it to the end of the queue. You can change both in Settings › Gestures.
- **∞** keeps music playing when the queue runs out.
- **The two arrows** turn crossfade on or off.
- **The moon** sets a sleep timer.

## Jukebox

Jukebox fills the screen with your covers, so you can flip through artists, albums or the queue. Open it with the cover button at the top of Now Playing, or tap the cover itself. You can turn it off in Settings › Jukebox.

## Podcasts and audiobooks

Purr remembers where you stopped. To see unfinished ones on Home, turn on Continue listening in Settings › Home & library › Home screen. In Now Playing you can change the speed and jump between chapters. Choose how far the skip buttons jump in Settings › Player & speakers.

## Apple Watch

Sign in on your iPhone first, then open Purr on the watch. It signs in by itself. If it doesn’t, go to Settings › Account on the iPhone and tap **Sync session to watch**.

## CarPlay

In the car, Purr always plays from your iPhone. The speaker you had chosen at home is left alone.

## Siri and Shortcuts

Try “Play music on Purr”, “Pause Purr”, “What’s playing on Purr” or “Move the music to Kitchen on Purr”.

In the Shortcuts app you can build a scene, for example a good-night one:

1. **Set Speaker Volume**: Bedroom to 15
2. **Play Item on Speaker**: an audiobook on Bedroom
3. **Set Sleep Timer**: Bedroom, at the end of the chapter

Stopping at the end of a chapter needs Music Assistant 2.11 or later.

## Away from home

Purr can use a second address when the first one doesn’t answer.

1. Set up a way to reach your server from outside, such as a VPN or your own web address with HTTPS.
2. In Purr, go to Settings › Account › Connection and tap **Add secondary address**.

Purr checks that both addresses reach the same server before it saves the second one. It tries your home address first each time it connects.

Something not working? See [Questions and answers](faq.md).
