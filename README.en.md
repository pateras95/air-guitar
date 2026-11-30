[Ελληνικά](README.md) · **English**

# Air Strings (air-guitar)

Stretch threads of light between your fingers in mid-air and play them like guitar strings. A webcam tracks your hands in real time (MediaPipe Hand Landmarker), while the threads, sparks, sound and video recording are all produced in the browser. As the strings pile up, the space in front of you becomes an instrument.

![Demo](docs/en/demo.gif)

*The GIFs and images on this page are simulations of the interaction, not real recordings.*

## What you can do

- **Draw strings in mid-air** with a pinch and move them wherever you like, even with two hands.
- **Play guitar** using the open strings E A D G B E (or other scales and instruments).
- **Put effects on a single string**: tremolo, vibrato, echo, loop.
- **Record it all** as an MP4 video with picture and sound.

No installation or build step: it is a single file, `index.html`.

## How it works

### 1. Pinch and pull: a new string
![Creating a string](docs/en/1-draw.svg)

Pinch your **thumb and index finger** tightly together and hold still for about 0.2 s. That is where the string is anchored. Keep pinching and move your hand away to stretch it. When you release, it is pinned in space. A fast-moving hand or a closed fist will not create a string. The note depends on the string's length and is shown below the string.

### 2. Quick swipe: pluck
![Plucking a string](docs/en/2-pluck.svg)

Swipe any finger quickly across a string. It vibrates, sends sparks along its length and plays its note. The volume follows the speed of your finger.

### 3. Changing the note and moving a string
![Changing the note](docs/en/3-retune.svg)

Pinch near the **end** of an existing string and pull. The note changes live (you hear a small tick at every change), and when you release the string locks to its new note.

**With two hands:** grab one end with one hand and the other end with the other hand. As you move your hands, the string moves, rotates and stretches or relaxes (so its note changes too). Release both hands to pin it in its new position.

![Moving a string with two hands](docs/en/two-hands.gif)

### 4. Guitar scale
![Guitar scale](docs/en/5-guitar-scale.svg)

The default scale is the **open strings of a guitar** (E2 A2 D3 G3 B3 E4). The longer the string, the deeper the note. Press `S` or `1`–`7` to change scale: guitar, major pentatonic, minor pentatonic, Hijaz (Middle Eastern), Dorian, whole tone and chromatic. In the non-guitar scales the notes are spread over 3 octaves.

### 5. Instruments
Press `I` to change the sound: **Guitar** (default, with a natural body resonance), **Harp**, **Bouzouki** (double course), **Pad** (synth) and **Bells** (FM).

### 6. Effects on a single string
![Effects](docs/en/4-effects.svg)

The **top row** of the screen holds four effects. Pinch one, **drag it onto a string** (the string lights up) and release. Only that string gets the effect, and its name appears below the note.

![Effects in action](docs/en/effects.gif)

| Effect | What it does |
|---|---|
| TREMOLO | The volume of the note pulses quickly |
| VIBRATO | The pitch of the note wobbles slightly |
| ECHO | The note repeats and fades out, and the string visually "re-plucks" |
| LOOP | The string replays itself every 1.2 s, in sync with the other looping strings |

**Removing an effect:** below the note of every string there is a tag for each of its effects, e.g. `ECHO ×`. Pinch the tag and **pull it away from the string** (more than 70 px). When you release, the effect is removed. If you release it close to the string, it stays. Alternatively, dragging the same effect onto the same string again also removes it.

### 7. Recording and exporting video
![Recording](docs/en/6-record.svg)

Press the **● REC** button at the top right, or the `R` key, to start recording. It captures what you see (the camera in natural colors plus the light threads) together with the **sound** the instrument makes, including effects and loops. If you have turned the microphone on (`M`), it is recorded too. The button shows the elapsed time. Press it again (or `R`) to stop, and the video **downloads automatically** as `air-strings-<date>.mp4`.

- **Format:** MP4 with H.264 video (30 fps) and Opus audio. Video and audio get their timestamps from the same clock so they stay in sync.
- **Compatibility:** the file plays in Chrome, Firefox, VLC and most modern players. Chrome cannot encode AAC. If you upload to a platform that requires AAC (e.g. Instagram), convert only the audio without re-encoding the video: `ffmpeg -i in.mp4 -c:v copy -c:a aac out.mp4`.
- **Size:** the video has the same size as your browser window, so make the window as large as you want before you start.
- **Memory:** the video is assembled in memory, so for very long recordings (many minutes) split them into shorter takes.
- In browsers without WebCodecs (e.g. Firefox), recording automatically falls back to MediaRecorder, producing `.webm` or `.mp4` depending on support. Audio sync may differ there.
- **Video brightness:** `V` cycles through 60%, 85%, 35% and hidden. What you see is what gets recorded.

### 8. Sound reactivity
The loudness of the sound you produce (and of the microphone, if you turn it on with `M`) makes the threads thicker and brighter and adds a pulse of light to the background. A loud beat on the microphone shakes a random string.

## How to run it

**Requirements**
- A webcam connected to your computer.
- A modern browser. **Chrome or Edge** is recommended, since MP4 recording uses WebCodecs.
- An internet connection. MediaPipe, the model and the `mp4-muxer` library are loaded from CDNs.
- The camera only works in the browser from `localhost` or `https`. If you open the file directly by double-clicking it (`file://`), it will not work.

**Steps**

```bash
git clone https://github.com/pateras95/air-guitar.git
cd air-guitar
python3 -m http.server 8000
```

Open <http://localhost:8000>, press the **Έναρξη** (Start) button and allow camera access.

> The on-screen text of the app itself (intro screen, controls panel, messages) is currently in Greek. The key bindings and gestures are the same as described here.

Instead of Python you can use any static server, e.g. `npx serve`, Apache or nginx.

**Tips for good tracking**
- Put light in front of you, not behind you.
- Keep your hands inside the frame, roughly 40–80 cm from the camera. Near the edges of the frame the camera easily loses your hand, which is why the effects sit at the top center and not at the side.
- If a high refresh-rate display lowers the FPS, try a smaller window.
- The controls panel at the top left shows what each gesture does. Press `H` to hide it.

## Controls

| Key / gesture | What it does |
|---|---|
| Pinch (thumb + index) | New string, or grab the end of an existing string |
| Pinch both ends with two hands | Move the whole string |
| Quick finger swipe | Pluck a string |
| Pinch an effect and drag it onto a string | Add or remove an effect (TREMOLO, VIBRATO, ECHO, LOOP) |
| Pinch an effect tag and pull it away | Remove that effect from the string |
| `S` | Next scale |
| `1`–`7` | Pick a scale (1 = guitar) |
| `I` | Next instrument (Guitar, Harp, Bouzouki, Pad, Bells) |
| `R` | Record video + audio (start/stop, downloads automatically) |
| `M` | Microphone on/off (the threads react to outside sound) |
| `K` | Hand skeleton on/off |
| `V` | Video brightness: 60% → 85% → 35% → hidden |
| `H` | Show or hide the controls panel |
| `C` | Clear all strings |

## Settings

Everything lives in `index.html`:

| What | Where |
|---|---|
| Pinch sensitivity | `pd < 0.17` (smaller = tighter), hold time `200` ms, hand speed `H * 0.6`, and a not-a-fist check (`open`) |
| Pluck sensitivity | `speed < H * 0.9` (larger = needs a faster swipe) |
| Grab distance for a string end | `bd = 75` in `startString` |
| Effect chip position and grab radius | `chipPos` and `< 62` in `startString` |
| Distance to remove an effect | `> 70` in `dropChip` |
| Guitar sound | `ksVoice(freq, 2.2, 0.9972, 1, 0.18)`: duration, damping, softness and pick position |
| LOOP tempo | `now / 1200` (ms) in the loop section of the frame function |
| Maximum number of strings | `MAX_PINNED` |
| Recording quality | `bitrate` in `vcfg` and `acfg` inside `startMp4` |

## How it is built

- [MediaPipe Tasks Vision](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker): tracks 2 hands, 21 landmarks each.
- Canvas 2D with additive blending for the light and glow.
- Web Audio API: Karplus-Strong plucked strings, FM bells and a synth pad, with effects (tremolo, vibrato, echo) and an analyser for the sound reactivity.
- WebCodecs (`VideoEncoder`, `AudioEncoder`) and [`mp4-muxer`](https://github.com/Vanilagy/mp4-muxer) for MP4 recording, with an AudioWorklet that taps the audio so it stays in sync with the picture.

## Troubleshooting

- **An "error" on start:** make sure you are running from `localhost` and that you allowed camera access.
- **The model does not load:** an internet connection is needed for the CDNs.
- **Strings get created while I play:** lower `0.17` or raise `200` ms in the pinch check.
- **I can't grab an effect:** raise your hand to the top-center area and increase `< 62` in `startString`.
- **No sound:** browsers only start audio after a click, so press the **Έναρξη** (Start) button.
- **Recording says "Πάτα πρώτα Έναρξη" ("Press Start first"):** recording needs active audio, so start the app before pressing REC.
- **The MP4 does not play in some player:** the audio is Opus. See the "Recording" section for converting to AAC.
