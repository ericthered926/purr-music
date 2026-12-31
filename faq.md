---
title: Purr Music questions and answers
permalink: /faq/
---

# Questions and answers

## About Purr

### Does Purr come with music?

No. Purr plays the music on your own Music Assistant server, and from any services you’ve connected to it.

### Do I need Music Assistant?

Yes. Purr does nothing without a server. Music Assistant is free, and its website explains [how to install it](https://www.music-assistant.io/installation/).

### Is Purr made by the Music Assistant team?

No. Purr is an independent app made by one person. Please send problems with Purr to me, not to them.

### Which devices does it run on?

iPhone, iPad, Mac, Apple TV, Apple Watch, Android phones and tablets, Wear OS watches and Linux. The [list](index.md#where-it-runs) has the versions you need. Purr is still being tested, so not every version is available to download yet.

### Does it work with my speakers or my streaming service?

If it works in Music Assistant, you can use it from Purr. Music Assistant lists the [speakers](https://www.music-assistant.io/player-support/) and [music services](https://www.music-assistant.io/music-providers/) it supports.

### Can I use it away from home?

Yes. The guide shows [how to set it up with Tailscale](guide.md#away-from-home), or with your own web address.

### Can I download music to listen offline?

No. Purr needs to reach your server to play.

### What does Purr know about me?

Purr has no ads, analytics or tracking, and there’s no Purr account. Your sign-in goes only to the server you choose. The [privacy policy](privacy.md) has the details.

## When something goes wrong

### Purr can’t find or reach my server

1. Check that your device is on the same network as the server.
2. Check that Purr may use the local network:
   - **iPhone and iPad:** Settings › Privacy & Security › Local Network
   - **Mac:** System Settings › Privacy & Security › Local Network
   - **Android 17 or later:** Settings › Apps › Purr › Permissions › Nearby devices
3. Type the full address, with `http://` or `https://` and the port, such as `http://192.168.1.5:8095`.
4. Open the same address in a web browser. If it doesn’t load there either, the problem is the server or the network.

### My watch doesn’t sign in

Open Purr on your phone, check that you’re signed in there, and keep the watch nearby.

- **Apple Watch:** on the iPhone, go to Settings › Account and tap **Sync session to watch**.
- **Wear OS:** on the watch, choose **Enter server manually** if it still waits for the phone.

### Purr says my server is too old

Update Music Assistant to version 2.10 or later.

### Purr says my server’s identity changed

This happens when Music Assistant is reset or reinstalled. Purr stops sending your sign-in until you agree. If you did reset it, log out and sign in again. If you didn’t, check that the address is right first.

### Why does it say “Connecting” when I come back to it?

After about a minute in the background with nothing playing, Purr disconnects to save battery. It connects again when you open it.

### One speaker in a group is ahead of the others

Go to Settings › Player & speakers › Speaker sync. Add delay to the speaker that’s early until they sound together. The list shows only speakers with a delay setting in Music Assistant.

### A cover or a list is out of date

Go to Settings › Storage. **Clear image cache** fixes old covers. **Rebuild library cache** downloads your library lists again; you stay signed in.

### “More like this” or smart playlists are missing

Both depend on your server. “More like this” needs a server that can compare how songs sound, and smart playlists need the smart playlists plugin in Music Assistant.

### How do I report a problem?

Email [contact@no-time.us](mailto:contact@no-time.us) with what you did, what happened, your device and your Music Assistant version. The debug log helps too: Settings › About › Debug log. Read it before you send it, and remove anything you’d rather keep private.
