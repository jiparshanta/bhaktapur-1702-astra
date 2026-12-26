# Bhaktapur 1702: Night of Nyatapola

> **An interactive 3D historical reconstruction of Taumadhi Square, Bhaktapur, Nepal in 1702 CE — built in a single self-contained HTML file with zero external assets.**

**Play it live:** [https://jiparshanta.github.io/bhaktapur-1702-astra/](https://jiparshanta.github.io/bhaktapur-1702-astra/)

Built for the **Y Combinator + OpenAI "12 Days of Astra"** contest using **OpenAI Codex CLI (`codex-cli 0.180.0`, model `gpt-6-luna`)**.

![Bhaktapur 1702 Hero](screenshots/hero.png)

---

## Why This Exists

In **1702 CE**, King Bhupatindra Malla commissioned the five-tiered **Nyatapola Temple** in Bhaktapur, Nepal — Nepal's tallest pagoda, engineered with interlocking timber joints and brick-and-mud masonry that withstood both the 1934 and 2015 earthquakes.

**Bhaktapur 1702** lets anyone step directly into Taumadhi Square on a Tihar (Deepawali) festival evening: climb the five-tier guardian staircase, light ceremonial clay *diyo* oil lamps, release glowing sky lanterns into the Himalayan twilight, and explore six architectural and historical hotspots.

---

## Technical Highlights (Zero External Assets)

Everything lives inside a single **56.7 KB** `index.html` file using Three.js (`r170` via jsDelivr ESM importmap) with **0 external textures, 0 external 3D models, and 0 external audio files**:

- **Procedural Newa Architecture:** 5-tiered Nyatapola Temple on its 5-stage stepped plinth with all five guardian pairs (wrestlers, elephants, lions, griffins/sharduls, and goddesses Baghini & Singhini), angled *tundal* roof struts, gilded *gajur* spire, 3-tiered rectangular Bhairavnath Temple, Til Madhav Narayan shrine, traditional brick-and-timber courtyard townhouses, sunken stone *hiti* water spout, and a procedural Himalayan mountain ridge.
- **Custom GLSL Shaders & Selective Bloom:** Atmospheric twilight sky dome with twinkling stars and Time-of-Day coupling, 800+ instanced flickering *diyo* oil-lamp flames, animated *hiti* water ripples, 80+ rising glowing sky lanterns, incense smoke wisps, and `UnrealBloomPass` with a `High / Perf` quality toggle.
- **Interactive Festival & 6-Stop Historical Tour:** Light 12 ceremonial brass/clay shrines across the square (unlocking a 40-lantern Festival Peak celebration), release wish lanterns into the sky, stroll among 20 lantern-bearing festival-goers, or take the 6-stop guided **1702 Tour**.
- **100% Procedural WebAudio Soundscape:** Synthesized bronze temple bell (*ghanta*), pentatonic *bansuri* bamboo flute, singing bowl / *madal* pulse, and Himalayan night breeze + *hiti* water trickle (muted cleanly until first user interaction).
- **Built-In 18s Cinematic Flythrough:** Catmull-Rom spline camera reel (`C` key, button, or `?cinematic=1`) with automatic HUD hiding (`H` key to toggle HUD manually, `F` for FPS/draw-call stats).

---

## Controls

| Key / Control | Action |
|---|---|
| `W A S D` / Arrow Keys | Walk & climb the Nyatapola staircase |
| Mouse / Click to Look | Look around (`Shift` to move faster, `Space` to jump) |
| `E` or Click Shrine | Light nearby ceremonial *diyo* & launch a sky lantern |
| `L` or Click Sky | Release a wish sky lantern |
| `T` | Toggle the 6-stop **1702 Historical Tour** |
| `C` or `?cinematic=1` | Play the 18-second HUD-free **Cinematic Reel** |
| `M` | Toggle procedural WebAudio soundscape |
| `H` | Hide / show HUD for clean screenshots |
| `F` | Toggle FPS & WebGL draw-call readout |
| Time-of-Day Slider | Scrub smoothly from Alpenglow Dusk → Midnight → Dawn → Morning |

---

## Verified Screenshots

- **Hero View:** [`screenshots/hero.png`](screenshots/hero.png)
- **Close-Up (Pagoda Roofs, Guardians & Diyo Lamps):** [`screenshots/closeup.png`](screenshots/closeup.png)
- **1702 Guided Heritage Tour:** [`screenshots/tour.png`](screenshots/tour.png)
- **Cinematic Flythrough (HUD Hidden):** [`screenshots/cinematic.png`](screenshots/cinematic.png)

Verified in headless Google Chrome (WebGL2/SwiftShader) at `1280×720` with **0 console errors, 0 JS exceptions, 0 warnings, and 0 failed requests**.

---

## Built With Codex CLI

All staged prompts used to generate and visually refine this world are published verbatim in [`PROMPTS.md`](./PROMPTS.md).

---

## Run Locally

No build step or `npm install` required:

```bash
python3 -m http.server 8000
# Open http://localhost:8000
# Or http://localhost:8000/?cinematic=1 for instant HUD-free flythrough
```

---

## License

MIT License — built by [Prashant Shrestha (@jiparshanta)](https://x.com/jiparshanta).
