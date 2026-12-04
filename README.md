[README.md](https://github.com/user-attachments/files/35894745/README.md)
# Lightning-Filter
cool lightning Filter, 100% vibecoded
# ⚡ Storm Cam

A live lightning-storm filter for your camera, built as one HTML file with no build step and no dependencies.

Storm Cam darkens your camera feed and grades it like a storm. It draws branching lightning bolts and lights up your scene with each flash, with rain falling over the top. Thunder is synthesized live: the farther away the storm is set, the longer you wait after the flash and the deeper the rumble.

## Features

- **Live camera filter** that works with the front or back camera, or with a video or photo you load instead
- **Procedural lightning** with branching, glowing bolts that flicker with realistic restrikes
- **Directional flash lighting**: the scene lights up brightest on the side the bolt hits
- **Synthesized thunder**: close storms give a sharp crack and a rumble, far ones a long low roll, timed to the storm's distance
- **Rain**: animated streaks that follow the wind setting, plus a rain soundtrack
- **Aimed strikes**: tap or click anywhere on the picture to strike there
- **Recording**: save a video with the thunder and rain audio, or a PNG photo
- **Presets**: Drizzle, Thunderstorm, Heat lightning, Apocalypse
- Settings are remembered between visits

## How to use

1. Open `index.html` in Chrome, Edge, Firefox or Safari.
2. Press **Start camera** and allow camera access.
3. Open **Settings** to tune the storm.

| Control | What it does |
|---|---|
| ⚡ Strike / Space bar | Fire a bolt at a random spot |
| Tap / click the picture | Fire a bolt at that spot |
| Record | Start or stop a video recording with sound |
| Photo | Save the current frame as a PNG |
| Flip camera | Switch between front and back cameras |

## Settings

| Group | Settings |
|---|---|
| Lightning | Strikes per minute, cloud flashes per minute, flash brightness, bolt thickness, branching, jaggedness, flicker/restrikes, bolt colour |
| Thunder | Thunder strength, storm distance (sets the thunder delay and how sharp it sounds) |
| Atmosphere | Storm darkness, desaturation, rain amount, rain sound, wind |
| Options | Automatic strikes on or off, mirror image |

## Running on a phone

Browsers only allow camera access on secure pages. Opening the file straight from a computer works in most desktop browsers. On a phone, the page has to be served over `https://`, for example with GitHub Pages (**Settings → Pages → Deploy from branch → `main` / root**). It will then be live at `https://<your-username>.github.io/storm-cam/`.

## How it works

- `getUserMedia` provides the camera feed, which is drawn onto a `<canvas>` every frame.
- Canvas blend modes (`saturation`, `multiply`, `screen`, `overlay`) handle the storm grade and the flash lighting.
- Bolts are made with recursive midpoint displacement. Each bolt is rendered once to an offscreen canvas with glow passes, then faded in and out.
- Thunder and rain are generated with the Web Audio API from filtered brown and white noise, so there are no sound files.
- `MediaRecorder` records the canvas stream together with the Web Audio output.
