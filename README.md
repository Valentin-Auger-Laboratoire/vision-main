# Vision Main — hand-controlled 3D workshop

**▶ [Try the app online](https://valentin-auger-laboratoire.github.io/portfolio/demos/vision-main/)** · **📘 [User guide (PDF)](docs/guide-utilisation.pdf)** — runs in the browser, nothing is uploaded

![3D workshop: imported STL parts and shapes displayed as holograms](images/apercu.jpg)

## 📘 User guide
Everything is explained step by step in the **[user guide (PDF, 10 pages, in French)](docs/guide-utilisation.pdf)**, written for someone discovering the app or coming back to it: opening the app and allowing the camera, changing page with the two-hands menu, every workshop gesture, importing and exporting a part, sign language, face, headset mode, common problems and their fixes, running it on your own computer, how the code is built, running the tests and publishing a new version.

<a href="docs/guide-utilisation.pdf"><img src="docs/apercu-guide.png" alt="First page of the user guide" width="260"></a>

## The idea
Handle 3D parts with your hands, no mouse, like real objects, **in front of your computer's webcam** (it films the user). An optional phone-headset mode splits the screen in two.

## 3D workshop
- **Import any part**: STL (binary or text) or OBJ, for example a Fusion 360 or SolidWorks export (drop the file on the image, or use the "Import" button). CAD parts exported "Z up" are set upright; their original dimensions are shown.
- **Spawn shapes**: cube, sphere, cylinder, cone, torus, pyramid (by pinching on the button column drawn in the image, usable in the headset).
- **Grab** a part with a thumb + index pinch: it follows the hand in 3D, **moves closer or further** with it (depth follows the apparent size of the hand) and **turns like the hand** (3D palm orientation).
- **Release while turning**: the part keeps spinning on itself, then slows down.
- **Both hands** on the same part: spread them to enlarge it, bring them together to shrink it, turn them to rotate it.
- **Delete**: release it over the bin.
- **Solid** or **hologram** rendering, continuous spin, **scene export to STL** (in mm) to take it back into CAD.
- Also works with the mouse or a finger: drag = move, right click = turn, wheel = size.

## Changing page with a gesture
**Only one page acts at a time**: in sign language, gestures do not move parts, and in the workshop no letter is read. To change page, keep **both hands open for 1 s**: the page menu appears in the image and you pinch the page you want (no letter of the alphabet uses two hands, so no accidental change).
- **Sign language**: the **LSF or ASL** alphabet is read letter by letter (24 letters; J and Z require a movement), for someone who cannot speak: the webcam reads their signs, a letter held for 0.9 s is added to the message, which can be read aloud. You can record your own examples.
- **Face**: 478-point mesh and the **expression** of the filmed face (happy, surprised, sad, annoyed, neutral), inferred from the model's 52 expression coefficients, with calibration of the resting face: the webcam films the user's face. This is expression recognition, **not identification**, and an expression is not an emotion.

## Headset mode (option)
Split screen, **stereo view** (adjustable eye separation), rear camera, landscape full screen, and the **phone's gyroscope**: parts stay in place when you turn your head. Works on all three pages.

## Hand-written code (`demo/`)
| File | Contents |
|---|---|
| `m3d.js` | vectors, quaternions, matrices, perspective, ray from a pixel, ray / box and ray / triangle intersections |
| `formes.js` | STL / OBJ reading, normals, recentring, basic shapes, STL writing |
| `rendu.js` | WebGL engine: camera background, lighting, hologram style, depth, stereo view |
| `gestes.js` | pinch with hysteresis, open hand, fist, 3D palm frame, held gesture (two-hands menu) |
| `atelier.js` | aim, grab, move, rotate, throw, two hands, bin |
| `signes.js`, `modesignes.js` | sign alphabet (hand frame, 22 features, models from a synthetic hand, personal examples) |
| `humeur.js`, `modevisage.js` | facial expression from the model's coefficients |
| `app.js` | pages, front / rear camera, headset mode, gyroscope, import / export |

Hand and face detection come from **MediaPipe Tasks Vision** (Google, Apache 2.0), shipped in `demo/lib` with its models (see `demo/lib/NOTICE.txt`).

## Tests
```bash
node demo/tests/test.js
```
2,891 checks: shapes (exact volume of each closed shape, outward normals, STL written then read back identically, text STL, OBJ, rejected files), 3D maths (quaternions, matrices, projection ↔ ray), gestures (pinch, open hand, fist, two-open-hands menu, hand orientation recovered to 10⁻⁶ rad), workshop (the part follows the hand on screen, depth halves when the hand looks twice as big, rotation transfer, throw then stop, two hands, bin, buttons), signs and expressions.

Also checked in Chromium with a simulated camera: STL part imported and handled, hands detected on a video, headset mode, letter V read, smile read as "happy". Gestures in front of a real camera and the headset with a real phone remain to be tried.

Run locally: `python -m http.server` in `demo`, then open `http://localhost:8000` (the camera needs a served page, not a file opened directly; on a phone, HTTPS is required: use the online version).

## First prototype (Python, March 2026)
`app.py` (hand tracking and a QUIT button pressed with a finger) and `construction_gestes.py` (cubes placed by pinching) are the first experiments, with OpenCV and MediaPipe 0.10.21 (`pip install -r requirements.txt`, Python 3.9 to 3.12).
