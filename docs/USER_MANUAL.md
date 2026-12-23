<div align="center">

<img src="../assets/banner.svg" alt="Astral Dust" width="100%"/>

# Astral Dust user manual

Set up your camera, learn the gestures, and make the dust do what you want.

[Open Astral Dust](https://astral-dust.onrender.com) · [Back to the README](../README.md) · [Privacy](PRIVACY_POLICY.md) · [Terms](TERMS_AND_CONDITIONS.md)

</div>

## Contents

1. [What you need](#1-what-you-need)
2. [Start](#2-start)
3. [Set up your space](#3-set-up-your-space)
4. [A two-minute lesson](#4-a-two-minute-lesson)
5. [Every gesture](#5-every-gesture)
6. [What the screen tells you](#6-what-the-screen-tells-you)
7. [Colour](#7-colour)
8. [Tricks worth learning](#8-tricks-worth-learning)
9. [Recording and performing](#9-recording-and-performing)
10. [Desktop builds](#10-desktop-builds)
11. [Running from source](#11-running-from-source)
12. [Changing how it feels](#12-changing-how-it-feels)
13. [How it works](#13-how-it-works)
14. [Hosting your own copy](#14-hosting-your-own-copy)
15. [Safety and comfort](#15-safety-and-comfort)
16. [Troubleshooting](#16-troubleshooting)
17. [Questions and answers](#17-questions-and-answers)

---

## 1. What you need

| | Works best | Will do |
|---|---|---|
| Browser | Chrome or Edge, up to date | Firefox or Safari, up to date |
| Computer | A laptop from the last five years | Anything with WebGL 2 |
| Camera | Built-in or USB webcam, 720p | Any webcam |
| Internet | Needed to load | The desktop builds need it too |

You don't need an account, a headset or a controller.

Internet is needed because the hand-tracking model, Three.js and the fonts are downloaded when the page
opens. Your video is never uploaded.

## 2. Start

1. Open [astral-dust.onrender.com](https://astral-dust.onrender.com), or the
   [GitHub Pages copy](https://priyanshusharan-cmd.github.io/astral-dust/) if the first one is still waking up.
2. Choose **Allow** when the browser asks for your camera.
3. Wait for the glowing orb to disappear. The hand-tracking model is loading.
4. Raise one open palm. The sphere comes to you.

**Clicked Block by accident?** Click the camera or lock icon next to the address, allow the camera and reload.

## 3. Set up your space

Hand tracking is only as good as what the camera sees.

| Do | Because |
|---|---|
| Put light in front of you, not behind | A bright window behind you turns your hand into a silhouette |
| Keep your hand 40 to 80 cm away | Closer and fingers leave the picture, further and they get too small |
| Keep the whole hand in view | Tracking uses 21 points, from wrist to fingertips |
| Face your palm to the camera | Side-on hands hide fingers |
| Use a plain background if you can | Other hands or faces nearby can confuse it |
| Roll up long sleeves | The wrist is one of the points |

## 4. A two-minute lesson

1. **Follow.** One open palm. Move slowly in a circle. The sphere glides after you with a little delay.
2. **Pinch.** Touch thumb and index finger. The sphere shrinks to a dense ball.
3. **Scatter.** Open them. The dust bursts out and bounces off the edges.
4. **Gather.** Show your palm again. The dust drifts back as a loose cloud.
5. **Close.** Make a fist. The cloud snaps into a perfect sphere.
6. **Stretch.** Show both palms and move them apart and together. The sphere grows and shrinks.
7. **Split.** Pinch and release, then show both palms. There is one cloud per hand.
8. **Merge.** Bring your palms together. The halves become one.

Hold each pose for half a second. Smoothing removes jitter, so very quick gestures can be missed.

## 5. Every gesture

| Gesture | State | What happens | Common mistake |
|---|---|---|---|
| One open palm | `FOLLOW` | The sphere follows your palm | Fingers curled, so it reads as a fist |
| Thumb and index touch | `PINCH` | The sphere collapses into a bright ball | Fingertips close but not touching |
| Release the pinch | `SCATTER` | A burst that lasts a little over two seconds | Dropping your hand out of view at the same moment |
| Palm after a scatter | `GATHER` | The dust becomes a swirling cloud | Showing your hand too late |
| Fist | `FOLLOW` | The cloud becomes a sphere | A half-closed hand |
| Two palms | `TWO_HAND` | The distance between your hands sets the size | Hands overlapping |
| Two palms after a scatter | `SPLIT` | Two clouds, one per hand | One hand out of the picture |
| Pinch with one hand while split | `SPLIT` | Only that cloud shrinks | |
| Palms together | | The halves merge into one ball | Palms edge-on to the camera |
| No hands | `IDLE` | The sphere turns slowly by itself | |

The path between states:

```text
IDLE ── one palm ──▶ FOLLOW ── pinch ──▶ PINCH ── release ──▶ SCATTER
  │                     ▲                                       │    │
  └─ two palms ─▶ TWO_HAND ◀─ clap, then spread ─ SPLIT ◀─ two palms │
                        ▲                                             │
                        └──────────── fist ───────── GATHER ◀── one palm
```

## 6. What the screen tells you

| Panel | Shows |
|---|---|
| Top left | The name |
| Bottom left, **HANDS** | How many hands are seen: 0, 1 or 2 |
| **FINGERS** | How many fingers are raised |
| **STATE** | The gesture Astral Dust thinks you are making |
| **CAMERA** | A switch for the camera picture |
| Bottom right | A reminder of the main gestures |

When something doesn't respond, look at **HANDS** and **STATE** first. If HANDS is 0, fix your light or
distance. If STATE is wrong, exaggerate the pose.

**The camera switch** hides the *picture* behind the dust, so you get stars on black. Press `C` or click
it. The camera itself stays on, because the gestures need it. To turn the camera off, close the tab.

## 7. Colour

Four times a second, Astral Dust checks how bright and warm the room is.

| Room | Dust |
|---|---|
| Bright | Cyan |
| Indoor light | Magenta |
| Dark | Gold |

Cover the lens for a second, or turn off a lamp, and watch the colour drift.

## 8. Tricks worth learning

- **The slingshot.** Pinch, move your hand quickly to one side, and release.
- **Breathing.** Two palms, slowly in and out, in time with your breath.
- **The juggle.** Split the dust, then pinch left and right in turn.
- **The slow bloom.** Scatter, wait two seconds, then raise an open palm from below.
- **The snap.** Gather a loose cloud, hold still, then close your fist.
- **Stars on black.** Press `C`, dim the lights, and use a small lamp aimed at your hand.

## 9. Recording and performing

Astral Dust doesn't record. Use your computer's screen recorder:

| System | Shortcut |
|---|---|
| macOS | `Cmd` + `Shift` + `5` |
| Windows | `Win` + `Alt` + `R` in a browser window, or the Snipping Tool |
| Linux | Your desktop's recorder, or OBS |

- Go full screen: `F11`, or `Ctrl` + `Cmd` + `F` on a Mac.
- Press `C` if you don't want to appear in the video.
- For a stage, mirror your screen and stand with the light in front of you. Practise at the real distance first.
- Bloom hides fine detail in compressed video. Record at the highest quality you can.

## 10. Desktop builds

Get them from [Releases](https://github.com/priyanshusharan-cmd/astral-dust/releases/latest).

| System | File |
|---|---|
| macOS, Apple silicon | `astral-dust-macos-arm64` |
| macOS, Intel | `astral-dust-macos-x64` |
| Windows | `astral-dust-win-x64.exe` |
| Linux | `astral-dust-linux-x64` |

A small server starts and your browser opens at `http://localhost:3000`. The files aren't signed, so your
system may warn you. On a Mac:

```bash
chmod +x astral-dust-macos-arm64
xattr -d com.apple.quarantine astral-dust-macos-arm64
./astral-dust-macos-arm64
```

Only do this with files from the releases page. On Windows, choose **More info → Run anyway**. Close the
terminal window to stop.

## 11. Running from source

You need Node.js 18 or newer.

```bash
git clone https://github.com/priyanshusharan-cmd/astral-dust.git
cd astral-dust
npm install
npm start
```

| Setting | Does |
|---|---|
| `PORT=4000 npm start` | Uses another port |
| `NODE_ENV=production npm start` | Doesn't open a browser |

`npm run build` writes desktop builds for all systems to `dist/`.

## 12. Changing how it feels

The interesting numbers sit at the top of each file in [`public/js/`](../public/js). Edit, save, reload.

| Constant | File | Now | Higher means |
|---|---|---|---|
| `PARTICLE_COUNT` | `particles.js` | 3200 | More dust, slower on old computers |
| `SPHERE_RADIUS` | `particles.js` | 5.5 | A bigger sphere |
| `SPRING_K` | `physics.js` | 0.045 | Snappier following |
| `DAMPING` | `physics.js` | 0.91 | Floatier, with more overshoot |
| `SCATTER_FORCE` | `physics.js` | 1.7 | A bigger burst |
| `SCATTER_DAMPING` | `physics.js` | 0.995 | Dust flies further |
| `CLOUD_NOISE` | `physics.js` | 0.010 | A more restless cloud |
| `SCATTER_DURATION` | `gestures.js` | 140 frames | A longer burst |
| `CENTER_LERP` | `gestures.js` | 0.12 | Follows your hand more tightly |
| `SMOOTHING_FACTOR` | `handTracking.js` | 0.5 | How tracking is smoothed. Try small steps. |

Change one at a time. Keep both damping values below 1, or the dust never settles.

## 13. How it works

1. The browser gives the page your camera picture.
2. MediaPipe finds 21 points on each hand, on your graphics card.
3. The points are smoothed and mapped into the 3D scene.
4. A small state machine decides which gesture they make.
5. Each particle is pulled toward its place by a damped spring.
6. Three.js draws the dust with additive light and bloom over your video.

The sphere is even because the particles follow the golden angle, like seeds in a sunflower.

## 14. Hosting your own copy

Everything is in `public/`, so any static host works.

- **GitHub Pages.** In a fork, open **Settings → Pages**, choose **GitHub Actions**, and run the *Deploy* workflow.
- **Render.** Create a **Web Service**. Build with `npm install`, start with `npm start`, and set
  `NODE_ENV=production`.

Browsers only allow the camera on `https://` addresses and on `localhost`.

## 15. Safety and comfort

- **Flashing light.** Bursts and bloom make bright, fast flashes. If you are sensitive to flashing light, don't use it.
- **Tired arms.** Take a break every few minutes. Rest your elbows on the table.
- **Space.** Check what is around you before big gestures.
- **Other people.** The camera sees them too. The video stays on your device, but ask before you record.

## 16. Troubleshooting

| You see | Do this |
|---|---|
| "Requesting camera access…" and nothing else | Allow the camera in the browser **and** in your system's privacy settings, then reload |
| Camera is busy | Close video calls and other tabs that use it |
| Loading never finishes | Check your connection. Some networks block `cdn.jsdelivr.net` or `storage.googleapis.com`. |
| HANDS stays at 0 | More light from the front, whole hand in view, 40 to 80 cm away |
| STATE flickers | Slow down, hold each pose, remove other hands from view |
| Pinch doesn't register | Touch the fingertips and turn your hand slightly so both are visible |
| It splits when you didn't want it to | A second hand came into view during the burst |
| Slow or stuttering | Close other tabs, plug in your laptop, turn on hardware acceleration, or lower `PARTICLE_COUNT` |
| Washed-out dust | Press `C`, or dim the room |
| Wrong camera | Pick another in the browser's site settings |
| `EADDRINUSE` | Port 3000 is taken. `PORT=4000 npm start` |

## 17. Questions and answers

**Is my video recorded or sent?** No. It is processed in your browser and thrown away frame by frame. See the
[privacy policy](PRIVACY_POLICY.md).

**Does it work on a phone?** It may, but it was made for laptops, and phones get warm.

**Can several people play?** It follows two hands. They can belong to two people.

**Does it work offline?** Not at first start. The tracking model and libraries come from the internet.

**Can I use it at an event or in a video?** Yes. It's MIT licensed. A mention is welcome.

**Can I control something else with it?** `gestures.js` gives you the current state and hand position. Start there.
