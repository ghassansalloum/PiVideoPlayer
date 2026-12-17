This is a project where I am creating a video player for a random video file.

It should work on a Raspberry Pi with an LCD HAT installed.

# Current system description
My current attempt is to make it work on a system with the following specs:
- Raspberry Pi Zero 2 W
- Waveshare LCD 1.3" HAT
- OS Relase: Bookworm (ONLY **32-bit** is SUPPORTED by the fbcb DRIVER)
- Video player: VLC for the picture (video only), mpv for the audio (see [Why two players?](#why-two-players))
- Audio server: pipewire (+ pipewire-pulse)
- Speaker: SONOS speaker capable of Airplay

# Older release
The Old-README-2020.md file includes the explorations I did in the first iteration of the projet. 

It ran on RPi Buster, with a Waveshare 1.3" LCD HAT, using omxplayer to play the videos, and using fbcp to copy the HDMI framebuffer to the small screen, with the audio going to a Bluetooth speaker. 

It ran for a few years, with some known issues documented in [the old README](Old-README-2020.md) file

# Major components:
- Bookworm (32-bit, because 64-bit is not supported by the fbcb driver I'm using)
- VLC for video, drawn straight to the framebuffer of the LCD HAT (I tried mplayer, it didn't work)
- mpv for the audio, played to the Airplay speaker through pipewire-pulse
- The fbcp driver to drive the LCD HAT display. See [Instructions for the LCD HAT](LCD%20%HAT%20%config.md)
- pipewire + pipewire-pulse (they both installed flawlessly on Bookworm, unlike Bullseye). The current version of pipewire finally works with Airplay.
- A script to set the desired default speaker on the system. See [default speaker.md](default%20%speaker.md) for details.
- Set up the video player using [Video Player - Howto](Video%20%Player%20%-%20%Howto.md)
- A node-red flow that handles the hardware buttons and constitutes the bulk of the user control experience. The current export is in [noderedflows_2025](noderedflows_2025).
- A set of video files from your favorite TV shows.

# How it works (Node-RED flow)
The flow lives in [noderedflows_2025](noderedflows_2025) (import it into Node-RED). It is organised in groups:
- **Init / Pick random episode**: lists the video folder (it is rescanned on every play, so new files are picked up without a restart) and picks a random episode, or a specific one by episode code (edit the `WANT` constant in the "Pick specific" function).
- **Play the chosen video**: builds the player command(s) for the current mode (below).
- **Stop video / Pause**: stop kills both players; pause pauses VLC (through its `rc` socket) and mpv (through its IPC socket) together.
- **Select an Airplay speaker / Restore speaker choice**: the dashboard lets you pick the Airplay sink and volume. The choice is saved to `/home/pi/frasier-audio.json` (writes are debounced to spare the SD card) and restored when Node-RED starts.
- **Emit name of chosen episode**: looks the episode up on TMDB (API key stored as a Node-RED credential, never in the flow) and shows it on the dashboard.

## Two playback modes
A dashboard switch ("Stream mode", also settable over MQTT) chooses the mode. It takes effect when the next episode starts.
- **Screen mode (switch off)**: VLC draws the video on the LCD HAT (`--no-audio`), and mpv plays the audio to the selected Airplay speaker. Both start together; they line up to roughly a second.
- **Stream mode (switch on)**: nothing plays locally. VLC serves the episode, audio and video, as MPEG-TS over HTTP at `http://<pi-ip>:8080/frasier`, which any player (or a Home Assistant WebRTC/camera card) can open while an episode is playing.

## MQTT topics
| Topic | Payload | Effect |
|---|---|---|
| `frasier` | `play` / `stop` | start a random episode / stop playback |
| `frasier/stream` | `on` / `off` | switch to stream mode / screen mode |
| `frasier/stream/state` | `on` / `off` (retained) | current mode, published by the flow |
| `LastFrasierEpisode` | episode name | published when an episode starts |

Note: `mqtt.publish` from Home Assistant is admin-only in recent versions, so for dashboards used by non-admin users, create MQTT `button` entities (command topic `frasier`, payload `play` / `stop`) instead of calling the action from a script.

# Why two players?
VLC's own audio output stutters on this setup. Against pipewire's Airplay (RAOP) sink, VLC keeps flushing and restarting its audio ("playback way too late ... flushing buffers" in `cvlc -vv`), which sounds like a stutter for the whole playback. It does that with the Pulse and ALSA outputs, with any cache size or buffer setting, and with or without video. mpv, ffplay and plain `paplay` play to the same sink without any problem. So VLC only draws the picture and mpv plays the sound. A consequence of the split is that, in screen mode, audio and video sync is only accurate to about a second (VLC's first frame appears 1-3 seconds after it starts).

# Things I tried that did not help
For the next person fighting an Airplay start-of-stream stutter with VLC: turning Wi-Fi power save off (still worth doing), keeping the sink awake, larger VLC caches, `PULSE_LATENCY_MSEC`, a pipewire per-stream latency rule, disabling VLC time-stretching, `pipewire-alsa` with `--aout=alsa`, and updating pipewire from 1.2.4 to 1.2.7.

# Security note
The Node-RED editor in this setup has no login and the HTTP stream is unauthenticated, so only run it on a network you trust (or add `adminAuth` to Node-RED's `settings.js`).
