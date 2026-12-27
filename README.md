# Karaoke

Sing any song on your stream. Search for a track, turn the original vocals down, and let the lyrics light up word by word in OBS.

**[Download the latest Karaoke.exe](https://karaoke.kucingbebal.id)**

![Karaoke lyrics on a stream](images/overlay.png)

## What it does

**Find a song and sing**
- Type a title or paste a YouTube link, then click the song. No ads in between.
- Turn the original singer down, or all the way off, while the song plays. No waiting.
- Raise or lower the key until it fits your voice.

**Lyrics made for singing along**
- Words light up in time with the music when word-by-word timing is available.
- Japanese, Korean, and other songs show romanized lyrics when they can be found, so you can sing without reading the script.
- Three dots count you in after an intro or a long break.

**Looks right on your stream**
- The lyrics have a transparent background, so they sit on top of your camera, game, or artwork.
- Turn on a background box to keep the lyrics readable over a busy scene. Long lines wrap to stay inside it.
- Choose from eight karaoke-friendly fonts or any font on your PC.
- Change the size, colors, outline, position, and number of lines. Your stream updates as you go.

**Clean sound**
- Every song plays at a similar loudness, so you don't have to adjust the volume between songs.
- Loud songs are kept from crackling, even after you change the key.
- Vocals are removed on your own PC. Your songs aren't uploaded anywhere for that.

| Sound | Lyrics |
| --- | --- |
| ![Audio controls](images/audio.png) | ![Lyrics style controls](images/lyrics.png) |

## What you need

- Windows 10 or 11
- An internet connection
- An access code. Karaoke is shared with a small group for now, and each person gets their own code. Ask the person who told you about Karaoke.
- OBS Studio, if you want to stream

## Getting started

1. [Download `Karaoke.exe`](https://karaoke.kucingbebal.id) and double-click it. There is nothing to install.
2. The first time, wait a moment while Karaoke sets itself up. It downloads about 70 MB, only once.
3. Paste your access code and click **Unlock**. Karaoke remembers it on this PC.
4. Search for a song and click it.
5. Set **Vocals** to 10–20% for the most natural sound, and adjust **Key** to suit your voice.

Need a reminder later? Click **How to use** in the bottom-left corner of Karaoke.

Windows may show a SmartScreen warning the first time because the app isn't code-signed. Click **More info**, then **Run anyway**.

## Add it to OBS

1. Open Karaoke first, then OBS.
2. In Karaoke, click **Copy OBS URL**.
3. In OBS, click **+**, pick **Browser**, paste the link, and set the size to 1920 × 1080. Move it to the top of your sources.
4. For the music, click **+**, pick **Application Audio Capture**, and choose the Karaoke window.
5. If you also use **Desktop Audio**, mute it so the music doesn't play twice.

Wear headphones while you sing, and make a short test recording before you go live.

## If something isn't right

- **YouTube limits searches or playback:** turn off your VPN or try another network, such as a phone hotspot, then try again. For searches, you can also click **Open YouTube Music**, copy a song link, and paste it into Karaoke.
- **A long block of code appears when you search:** YouTube is limiting searches. Update to Karaoke 1.4.1 or newer for a clearer message, and follow the steps above.
- **Lyrics are hard to read on your scene:** open the **Lyrics** tab and turn on **Background box**. If the box gets too tall, make the font smaller or the box wider.
- **Your code is active on another PC:** each code works on one PC at a time. Click **Unlock** to move it back to this one. A code can move twice in 30 days.
- **Karaoke can't check your code:** check your internet connection, and make sure your PC's date and time are right.
- **No lyrics in OBS:** click the Browser source, then **Refresh**.
- **No music in OBS:** update to Karaoke 1.1.1 or newer. Earlier versions could be silent in **Application Audio Capture**.
- **Lyrics are early or late:** type the number of seconds in **Lyric timing**. For example, −0.5 shows them half a second earlier and +0.5 half a second later.
- **Setup doesn't finish:** check your internet connection, then open Karaoke again. If your antivirus blocks it, allow Karaoke and try once more.
- **A song won't load:** try it again, or pick another version of the same song. Karaoke updates its song loader on its own.
- **Karaoke doesn't open on Windows 10:** install [Microsoft Edge WebView2](https://developer.microsoft.com/microsoft-edge/webview2/), then try again.
- **No lyrics for a song:** some songs don't have timed lyrics yet. Try another version of the same song.

## Good to know

- Karaoke is free for personal, non-commercial use. The vocal remover it includes is licensed for non-commercial use only.
- To check your access, Karaoke sends your code and an anonymous ID for your PC. It doesn't send your name, your songs, or anything you sing.
- Songs belong to their owners. Streaming or uploading them can lead to muted videos or copyright claims, even with the vocals turned down.
- Vocal removal isn't perfect. You may still hear a little of the original singer.
- Karaoke is not affiliated with or endorsed by YouTube or OBS.

Copyright (c) 2026 kucingbebal. Karaoke includes open-source work by others, listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
