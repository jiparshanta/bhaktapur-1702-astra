# Codex CLI Prompt Pack — Bhaktapur 1702: Night of Nyatapola

**Contest:** Y Combinator + OpenAI "12 Days of Astra" (Deadline: EOD Jan 5, 2027)
**Model Used:** `gpt-6-luna` via OpenAI Codex CLI (`codex-cli 0.180.0`, `--effort high`)
*(Note: `gpt-6.3-astra` returned `The 'gpt-6.3-astra' model is not supported when using Codex with a ChatGPT account`, so the build used the flagship GPT-6 model available on the ChatGPT student Codex credits — explicitly eligible per `astra-games.ycombinator.com/llms.txt` which accepts entries "made with Astra, Codex or ChatGPT".)*
**Output:** Single-file interactive 3D browser world (`index.html`, ~53 KB, zero external textures/models/audio)

---

## Stage 1 — Master Architecture & World Build
```text
Create /workspace/astra-contest/bhaktapur-1702/index.html directly on disk.

Build a breathtaking, historically grounded, interactive 3D browser world in a SINGLE self-contained HTML file (index.html) using Three.js (r170 via ESM importmap from https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.js and https://cdn.jsdelivr.net/npm/three@0.170.0/examples/jsm/) with ZERO external textures, ZERO external 3D models, and ZERO external audio files. Everything must be 100% procedurally generated in code.

SUBJECT: "Bhaktapur 1702: Night of Nyatapola" — Taumadhi Square in Bhaktapur, Nepal, in 1702 CE, the year King Bhupatindra Malla completed the five-tiered Nyatapola Temple. Set during a warm dusk-to-night Tihar (Deepawali) festival of clay oil lamps (diyo) and floating sky lanterns, with the snow-capped Himalayas glowing in alpenglow on the northern horizon.

ARCHITECTURAL ACCURACY & SCALE (1 unit = 1 meter, Y-up):
1. NYATAPOLA TEMPLE (Hero Landmark, centered at x=0, z=-18):
   - 5-tiered stepped brick-and-stone pyramidal plinth (total plinth height ~9m, base ~20m x 20m tapering to ~11m x 11m at the top, each tier 1.8m high with stone coping ledges).
   - Grand central stone staircase ascending the south face (+Z) of the plinth, with low stepped brick balustrades.
   - Five iconic pairs of guardian sculptures flanking the staircase on the 5 plinth tiers (bottom to top, each pair historically 10x stronger than the last): (1) Jaya & Pata wrestlers, (2) elephants with trunks & tusks, (3) lions with manes, (4) griffins/sharduls with wings, (5) goddesses Baghini & Singhini. Sculpt them cleanly with layered procedural primitives and carved stone material sitting flush on stone pedestals so their silhouettes read unmistakably.
   - 5-story square Newa pagoda rising ~21m above the plinth (total temple height ~30m):
     - Deep red kiln-fired dachi-appa brick sanctum walls with dark carved sal-wood cornices, doorframes, and warm glowing latticed windows.
     - 5 diminishing tiered roofs with curved cantilevered eaves (slight upward flare at corners), procedural jhingati terracotta tile ridges, and corner upturned finials.
     - Instanced angled carved wooden tundal roof struts supporting every eave overhang on all 4 sides of all 5 tiers.
     - Gilded brass/gold gajur (bell-shaped finial spire) with ceremonial golden parasol crowning the top roof.
2. BHAIRAVNATH TEMPLE (East side of Taumadhi Square, x=24, z=2, facing west):
   - Monumental 3-tiered rectangular Newa pagoda with broad hipped terracotta roofs, gilded triple-gajur crest along the ridge, carved wooden torana (tympanum) over the main shrine entrance, and red-and-gold ceremonial banners.
3. TIL MADHAV NARAYAN SHRINE (Southwest corner of the plaza, x=-16, z=14):
   - Smaller 2-tiered Newa brick-and-timber shrine with a Garuda stone pillar in front, adding authentic Taumadhi Square silhouette balance.
4. NEWA COURTYARD HOUSES & SQUARE PERIMETER (West and South sides, x=-24 and z=24, plus flanking buildings):
   - 2- and 3-story traditional Malla-era brick-and-timber townhouses forming an intimate medieval plaza.
   - Ground-floor open timber colonnades (phalcha / rest pavilions) with carved pillars.
   - Upper-floor carved ankhi-jhyal (peacock/lattice wooden windows) glowing softly from warm interior oil lamps.
   - Hanging marigold garlands (orange/gold procedural catenary strands) draped across eaves and doorways.
5. SUNKEN STONE HITI (Water Spout) & COURTYARD DETAILS (West-center of plaza, x=-10, z=4):
   - Recessed stepped stone basin with a carved makara (mythical crocodile) stone water spout pouring an animated arc of water into a shimmering reflective pool.
   - Flagstone/brick-paved square with subtle surface variation, stone temple bell stand (ghanta), and low stone offering platforms.
6. HIMALAYAN HORIZON (North, z=-160 to -240):
   - Procedural multi-ridge mountain silhouette (Langtang / Ganesh Himal profile) with snow-capped peaks and terraced Kathmandu Valley foothills wrapping the perimeter so the world never looks like a floating slab.

PROCEDURAL PBR MATERIALS (HTML5 Canvas-generated diffuse, roughness, and bump textures):
- Hand-laid Newa red terracotta brick with mortar joints and subtle weathering.
- Dark carved aged sal wood with grain and recessed panel depth.
- Overlapping jhingati clay roof tiles.
- Worn Himalayan flagstone paving with subtle dampness variation.
- Hammered gilded brass for the gajur spires and temple bells.

CAMERA & MOVEMENT (Stage 1 baseline):
- Start on a dramatic hero establishing camera angle at (0, 6.5, 22) looking toward Nyatapola Temple (0, 12, -18) so the entire 5-tiered pagoda, plinth, Bhairavnath on the right, and Himalayan peaks behind are framed immediately.
- Smooth first-person / free-explore controller: WASD / Arrow keys to walk, mouse drag or PointerLock to look, Shift to move faster, Space to jump/ascend, with smooth ground-height collision so the user can actually climb the Nyatapola staircase to the top plinth and look out over the entire square.
- Clean, minimal dark-translucent HUD in the bottom-left showing controls and current elevation.
- Target 60fps: use InstancedMesh for roof struts, oil lamps, and repeating accents; enable PCFSoftShadowMap cleanly; cap devicePixelRatio at 2.

Write the complete, runnable single-file /workspace/astra-contest/bhaktapur-1702/index.html now with zero placeholders or TODOs. After writing, verify the file exists and has no syntax errors in its JavaScript.
```

---

## Stage 2 — Custom GLSL Shaders, Lighting & Atmospheric Upgrade
```text
Upgrade /workspace/astra-contest/bhaktapur-1702/index.html in place with showcase-grade real-time graphics, custom GLSL shaders, and post-processing while preserving all Stage 1 architecture (Nyatapola 5-tier temple + 5 guardian pairs, Bhairavnath Temple, Til Madhav Narayan shrine, Newa townhouses, sunken hiti, Himalayan horizon) in a single self-contained HTML file at 60fps:

1. CUSTOM GLSL ATMOSPHERIC SKY DOME + TIME-OF-DAY SYSTEM:
   - Replace any flat sky with a custom ShaderMaterial sky dome featuring Rayleigh + Mie twilight scattering, a glowing sun/moon disc, procedural twinkling starfield that fades in after dusk, warm horizon glow, and soft drifting high-altitude Himalayan clouds.
   - Add a sleek Time-of-Day slider in the HUD (0.0 = Himalayan Alpenglow Dusk [default 0.28], 0.5 = Deep Festival Midnight, 0.85 = Golden Dawn, 1.0 = Crisp Morning).
   - Dynamically couple directional sun/moon light color, shadow angle, hemisphere ambient light, exponential fog color, mountain alpenglow tint, and interior window/lamp emission intensity to the Time-of-Day value so the scene is rich, atmospheric, and warm (never pitch black, never washed out).

2. CUSTOM GLSL FLICKERING DIYO (OIL LAMP) FLAMES & VOLUMETRIC HALOS:
   - Place 320+ instanced clay diyo oil lamps lining the 5 tiers of the Nyatapola steps, temple plinths, Bhairavnath & Til Madhav Narayan ledges, hiti basin steps, and courtyard eaves.
   - Write a custom vertex+fragment GLSL shader for the flames: wind-swaying teardrop distortion, hot white-yellow core fading to deep saffron-orange tip, per-instance phase offset (using an instanced buffer attribute) so every lamp flickers organically.
   - Add additive soft volumetric glow sprites/halos around major lantern clusters and temple eaves, plus a carefully budgeted pool of warm flickering PointLights (6–8 key lights) casting warm orange bounce light onto the carved wood and brick.

3. CUSTOM GLSL HITI WATER & WET FLAGSTONE PUDDLES:
   - Upgrade the sunken stone hiti pool with a custom animated GLSL water shader: concentric ripples radiating from the pouring water arc, Fresnel sky/lantern reflections, and caustic shimmer on the basin floor.
   - Add subtle specular wet-stone puddles/sheen on the plaza flagstones near the hiti so lantern light reflects off the ground.

4. FLOATING SKY LANTERNS & INCENSE PARTICLES:
   - Add 75+ rising paper sky lanterns drifting gently upward and across the night sky with a custom warm subsurface-glow shader and sinusoidal wind drift (recycling seamlessly, visible immediately on load at varied heights from 4m to 55m above the square).
   - Add drifting incense smoke wisps rising from brass burners at the base of Nyatapola and Bhairavnath temples.

5. POST-PROCESSING PIPELINE:
   - Add Three.js EffectComposer + RenderPass + selective UnrealBloomPass (subtle, warm bloom threshold ~0.78, strength ~0.52, radius ~0.45 so oil lamps, sky lanterns, gilded gajur, and glowing lattice windows shine without washing out the brick textures) + OutputPass / ACESFilmicToneMapping.
   - Include a "Quality: High / Perf" toggle in the HUD (toggles bloom & shadow resolution) so it stays silky smooth on any laptop.

Edit /workspace/astra-contest/bhaktapur-1702/index.html directly, then verify the JavaScript module passes `node --check` and has no duplicate imports or syntax errors.
```

---

## Stage 3 — Living World, Interactive Festival Mechanics & Procedural WebAudio
```text
Upgrade /workspace/astra-contest/bhaktapur-1702/index.html in place to elevate it from a static scene into a living, interactive cultural experience with zero external assets (keep all Stage 1 architecture and Stage 2 custom GLSL shaders/bloom intact):

1. INTERACTIVE "LIGHT THE SQUARE" FESTIVAL MECHANIC:
   - Place 12 interactive unlit ceremonial brass/clay lantern shrines (diyo stands) across Taumadhi Square (including at each of the 5 Nyatapola plinth tiers, Bhairavnath entrance, Til Madhav Narayan, the stone hiti, and courtyard pavilions).
   - When the player walks within 5 meters (or clicks on a shrine via raycasting), show a clean HUD prompt: "[E] or Click — Light Ceremonial Diyo".
   - Pressing E or clicking ignites the shrine with a burst of warm golden ember particles, smoothly ramps up its local warm light & flame cluster, rings a synthesized bronze temple bell, and launches a new glowing sky lantern from that spot into the night sky!
   - Also allow clicking anywhere on the sky or pressing [L] to release a bonus wish sky lantern from the player's position.
   - Show a subtle counter in the HUD: "Shrines Lit: X / 12". When all 12 are lit, trigger a celebratory "Festival Peak" moment: a wave of 40 golden sky lanterns rises from behind Nyatapola and a full harmonic bell-and-flute motif plays.

2. GUIDED HISTORICAL TOUR (6 ARCHITECTURAL HOTSPOTS):
   - Add a collapsible "1702 Tour" panel (toggle with [T] or HUD button) with 6 clickable stops that smoothly glide the camera (and look-target) to each landmark and display a concise, historically accurate 2-sentence engineering/cultural note:
     1. Nyatapola Temple (1702 CE) — Built in 7 months by King Bhupatindra Malla without a single nail; interlocking timber joints helped it survive both the 1934 and 2015 earthquakes.
     2. The Five Guardian Pairs — Each ascending tier's statues (wrestlers, elephants, lions, griffins, goddesses) symbolize 10x the strength of the tier below, culminating in Siddhi Lakshmi.
     3. Tundal Struts & Jhingati Roofs — Deep cantilevered eaves protect mud-mortar brickwork from Himalayan monsoon rains while distributing seismic loads.
     4. Bhairavnath Temple — Dedicated to Bhairav, the fierce guardian of the square, whose gilded triple-gajur crest anchors the eastern plaza.
     5. Sunken Stone Hiti — Gravity-fed Malla-era hydraulic stone spouts channeled meltwater and aquifers into every neighborhood courtyard.
     6. Himalayan Alpenglow — From Bhaktapur's brick plazas, the northern horizon opens directly to the Langtang and Ganesh Himal ranges.
   - Also expose a clean global hook `window.__bhaktapur` (e.g. `goTourStop(index)`, `startCinematic()`, `setHudHidden(bool)`, `setTimeOfDay(val)`) so automated QA can inspect tour stops and camera angles deterministically.

3. LIVING SQUARE AMBIENCE:
   - Add 20 stylized, softly animated festival-goers (low-poly silhouettes in traditional Newa attire carrying glowing hand lanterns) strolling gently along defined plaza paths and pausing near the temples without clipping into buildings.

4. PROCEDURAL WEBAUDIO SOUNDSCAPE (100% Web Audio API, zero external files):
   - Toggleable with [M] or HUD audio button (starts cleanly on first user interaction to respect browser autoplay policies; muted cleanly until user interacts).
   - Synthesize:
     - Bronze Temple Bell (ghanta): additive inharmonic metallic partials (1.0, 2.0, 2.76, 4.07, 5.43) with long resonant decay.
     - Bansuri (bamboo flute): soft pentatonic (D-E-F#-A-B) breathy sine+triangle+filtered-noise notes triggered gently every few seconds and on shrine lighting.
     - Singing bowl / resonant harmonic drone + subtle distant warm festival madal pulse.
     - Ambient Himalayan night breeze + gentle hiti water trickle (bandpass-filtered pink noise).

Edit /workspace/astra-contest/bhaktapur-1702/index.html directly, then verify the JavaScript module passes `node --check`.
```

---

## Stage 4 — Cinematic Flythrough, Title Card & QA Polish
```text
Perform a final contest-grade polish pass on /workspace/astra-contest/bhaktapur-1702/index.html in place, specifically optimized for Y Combinator + OpenAI "12 Days of Astra" judges and X video sharing (preserve all Stage 1-3 architecture, shaders, interactive shrines, 6-stop tour, festival-goers, and WebAudio):

1. BUILT-IN 18-SECOND CINEMATIC X-DEMO FLYTHROUGH (Press [C], click "Cinematic Reel", or open with URL param `?cinematic=1`):
   - Create a director-grade Catmull-Rom spline camera path (18 seconds total, smooth ease-in-out) with a matching smooth look-target spline that:
     - Seconds 0–4: Opens high above the rooftops looking north at the snow-capped Himalayas in alpenglow, then tilts down to reveal the glowing 5-tier Nyatapola silhouette.
     - Seconds 4–9: Glides smoothly down through floating sky lanterns past the 5 guardian pairs on the candlelit staircase.
     - Seconds 9–14: Sweeps across Taumadhi Square past the shimmering stone hiti water reflection toward Bhairavnath Temple while time-of-day smoothly shifts from dusk (0.24) into rich lantern-lit midnight (0.48).
     - Seconds 14–18: Orbits gracefully upward for a hero wide shot of the entire illuminated square.
   - Automatically hides all HUD overlays during Cinematic Reel mode (with a tiny subtle "Press ESC or C to exit" hint that fades out after 1.5s; and if `?cinematic=1` is in the URL, auto-dismiss the title card and start cinematic mode immediately with zero HUD).
   - Also bind [H] key to toggle hiding/showing all HUD overlays cleanly for screenshots.

2. TITLE CARD & INSTANT FIRST-FRAME IMPACT:
   - On load (when `?cinematic=1` is NOT set), start immediately on a breathtaking live-rendered hero angle of Nyatapola at dusk with floating lanterns already moving (no blank black loading screen!).
   - Overlay a refined, minimal translucent title card ("BHAKTAPUR 1702 — Night of Nyatapola", 1-line subtitle: "Taumadhi Square, Nepal · Tihar Festival of Lights", and two clean buttons: "Explore Square" and "Watch 18s Flythrough"). Clicking either dismisses the card smoothly and unlocks WebAudio.
   - Also support `?notitle=1` URL param or `window.__bhaktapur.dismissTitle()` and `window.__bhaktapur.setCamera(px,py,pz,lx,ly,lz)` and `window.__bhaktapur.setCinematicProgress(t01)` so visual verification can inspect any moment cleanly.

3. PERFORMANCE & VISUAL QA AUDIT:
   - Cap devicePixelRatio at Math.min(window.devicePixelRatio, 2).
   - Ensure zero z-fighting on brick steps, roofs, and flagstones (small 0.01m offsets where needed).
   - Ensure zero floating geometry (all guardians, lanterns, pillars, and shrines sit flush on their plinths/ground).
   - Add an optional FPS + Draw Call debug readout toggled with [F] so judges can inspect technical efficiency.
   - Ensure zero console errors or unhandled rejections on load and during interactions.

Edit /workspace/astra-contest/bhaktapur-1702/index.html directly, then verify the JavaScript module passes `node --check` and print the final file size.
```

---

## Stage 5 — Visual QA Overhaul (After Headless Chrome Screenshot Inspection)
```text
Perform a high-impact visual quality overhaul on /workspace/astra-contest/bhaktapur-1702/index.html to fix specific architectural, terrain, lighting, and framing defects found during headless Chrome screenshot inspection (keep all existing interactive systems: 12 diyo shrines, 6-stop tour, festival-goers, WebAudio, 18s cinematic flythrough, HUD controls, and `window.__bhaktapur` API intact):

FIX THESE 7 SPECIFIC VISUAL ISSUES:

1. FIX PAGODA ARCHITECTURE (NO FLOATING TIERS, NO POINTY CONES, NO STRAY HORIZONTAL BARS):
   - Currently Nyatapola and Bhairavnath use sharp ConeGeometry roofs with gaps between stories, making upper stories look like floating boxes balanced on pyramid tips, and tundal struts stick out past the eaves.
   - Replace EVERY pagoda roof tier (Nyatapola's 5 tiers, Bhairavnath's 3 rectangular tiers, Til Madhav Narayan's 2 tiers) with a **truncated 4-sided hipped pagoda roof frustum** (`new THREE.CylinderGeometry(topRadius, bottomRadius, roofHeight, 4, 1)` rotated `Math.PI / 4` around Y, with a thin dark wooden eave fascia trim and slightly upturned corner eaves).
   - Stack each story's brick core **flush and overlapping** into the roof below it (zero air gap! Story N's wall base starts inside Story N-1's roof frustum, and Story 0's brick sanctum sits completely flush on the top surface of the 5th plinth tier at y=9.0m, narrower than the plinth top so there is a walkable stone veranda around the sanctum).
   - Fix all tundal roof struts so each strut starts cleanly on the brick wall below the eave and angles upward at ~42 degrees to meet the underside of the overhanging roof — NEVER protruding horizontally outside the roof!
   - Crown Nyatapola's 5th roof with a crisp, gleaming gilded brass **gajur** spire (tiered lotus base + bell dome + slender pinnacle + ceremonial golden umbrella) that is clearly visible in full.
   - Make Bhairavnath's 3 tiers rectangular (scaled along Z) with a broad hipped roof ridge and gilded triple-gajur crest, plus carved dark-wood colonnade & glowing red-gold shrine entrance.

2. FIX THE HIMALAYAN MOUNTAINS & VALLEY TERRAIN (NO CONES, NO SPHERE BLOBS, NO BEIGE SLAB):
   - Remove the pointy ConeGeometry mountains and sphere-blob foothills completely!
   - Build a continuous **procedural multi-ridge Himalayan mountain range** along the northern horizon (z = -150 to -260) using a displaced `PlaneGeometry` (e.g. 120x24 segments) sculpted with layered ridged FBM noise (sharp jagged alpine ridges like Langtang & Ganesh Himal) with vertex colors: deep atmospheric twilight indigo-slate at the lower slopes blending into crisp snow-white peaks tinted with warm rose-gold alpenglow.
   - Replace the blobby green spheres with a continuous low, dark dusk-tinted valley ridge ring far outside the town perimeter (radius > 55m, kept well below camera line of sight on the south side so NO hill ever blocks the camera!).
   - Make the entire Taumadhi Square ground a rich, dark weathered Himalayan slate-and-brick flagstone pavement (extending cleanly out to radius 55m, with subtle puddle sheen and warm lantern reflection — NO bright sandy beige void!).

3. ENCLOSE TAUMADHI SQUARE PROPERLY WITH NEWA COURTYARD ARCHITECTURE:
   - Arrange 2- and 3-story dark-brick-and-carved-timber Newa townhouses along the West (x ≈ -22), South (z ≈ 28, with an open camera sightline corridor), East-South, and North-West/North-East flanks so the square feels like an authentic, intimate medieval Bhaktapur brick plaza.
   - Give townhouse windows recessed carved wooden frames (`ankhi-jhyal`) with a warm amber interior glow (soft emissive, NOT blown-out blinding neon yellow squares).

4. FIX DEFAULT TWILIGHT LIGHTING, SKY DOME & BLOOM (RICH FESTIVAL DUSK, NOT WASHED-OUT BEIGE):
   - Set default Time-of-Day to a **rich, magical Himalayan twilight-dusk** (`tod = 0.34`):
     - Sky dome zenith: deep midnight indigo (`#090e24`), mid-sky: rich twilight violet-blue (`#1d1b3a`), northern/western horizon: warm sunset rose-amber alpenglow (`#a84b36`), with crisp subtle twinkling stars in the upper dome.
     - Remove or shrink the giant blinding white sun/moon glare disc in the sky shader so it's a tasteful, soft, small moon/horizon glow instead of washing out the right side of the frame!
     - Use dark twilight-indigo exponential fog (`#141528`, low density ~0.0055) so distant buildings and mountains have atmospheric depth without turning the scene muddy beige.
     - Tune `UnrealBloomPass` carefully (threshold ~0.82, strength ~0.48, radius ~0.4) and ACESFilmicToneMapping exposure ~1.05 so the brick textures, carved wood, and guardian statues stay crisp and rich while oil lamps and lanterns glow warmly.

5. UPGRADE SKY LANTERNS & DIYO OIL LAMPS:
   - Give the 80+ floating sky lanterns a **rich warm glowing paper-lantern look**: deeper saffron-orange at the top fading to bright golden-amber at the open bottom flame core, with a small glowing ember dot inside, so they look luminous and magical against the deep indigo twilight sky.
   - Keep the 5 plinth tiers lined with flickering warm golden-orange diyo oil lamps casting warm bounce light onto the red brick steps and the 5 guardian pairs.

6. FIX HERO CAMERA, TOUR STOPS & CINEMATIC FRAMING:
   - Hero establishing camera on load: position `(9, 5.2, 23)` looking at `(0, 14.5, -18)` with `fov: 52` so the **entire 5-tiered Nyatapola Temple from the bottom step to the golden gajur spire** sits majestically in frame with sky headroom, framed by Bhairavnath on the right, townhouses on the left, festival-goers and flagstones below, floating sky lanterns, and snow-capped Himalayan peaks behind!
   - Ensure the bottom-left HUD is sleek, compact, and translucent (don't let it cover too much of the viewport; keep it narrow ~230px wide).
   - Ensure Tour Stop 0 ("Nyatapola Temple") frames the full 5-tiered pagoda cleanly from the plaza, and all 6 tour stops have unobstructed sightlines.

7. FIX FAVICON 404 (ZERO CONSOLE ERRORS):
   - Add an inline SVG data-URI `<link rel="icon" ...>` in `<head>` so local HTTP serving produces 0 console errors.

Edit /workspace/astra-contest/bhaktapur-1702/index.html directly, then verify the JavaScript module passes `node --check`.
```

---

## Stage 6 — Final Surgical Visual Fixes (Plinth Lamp Alignment, Mountain Grounding, Cornice Beams & Hero Framing)
```text
Make 4 surgical, exact visual fixes to /workspace/astra-contest/bhaktapur-1702/index.html (keep everything else working with 0 console errors):

1. FIX FLOATING PLINTH DIYO LAMPS (COORDINATE OFFSET BUG):
   - In the loop that adds `lampPositions` for the 5 plinth tiers (`for(let tier=0;tier<5;tier++)`), the lamps were placed around `z = 0` instead of Nyatapola's center `z = -18`, causing floating rows of lamps in mid-air across the plaza!
   - Fix that loop so every tier's lamps sit flush on the actual Nyatapola plinth edges centered at `(0, tier*1.8 + 1.82, -18)` (on all 4 edges of each tier's top ledge, leaving a gap for the central south staircase `|x| < 2.4`).

2. FIX FLOATING HIMALAYAN MOUNTAIN RIBBON & GREEN HORIZON RING:
   - The northern Himalayan mountain mesh currently floats in mid-air with pink sky visible underneath its bottom edge!
   - Anchor the bottom edge of the mountain mesh solidly below ground (`y = -12`), make the mountain silhouette rise smoothly from `y = -12` at the base up to snow-capped peaks (`y = 32..68`) along `z = -165`, with deep twilight slate-indigo base colors (`#161b30`) transitioning to crisp alpenglow snow peaks (`#f2d8d0`).
   - Change the outer valley torus ring color from green to deep atmospheric twilight indigo-slate (`0x121626`) and scale it smoothly so there is zero harsh green band or gap between the plaza and the mountains.

3. REMOVE/FIX THE LONG HORIZONTAL RODS STICKING OUT OF PAGODA ROOF CORNERS:
   - On Nyatapola's 5 pagoda roofs, thin horizontal dark rods currently protrude ~2–3m straight out past the roof eaves.
   - Replace/shorten those corner beams so they stay tucked cleanly under/at the roof corners (no horizontal sticks poking out into empty air), and ensure the golden **gajur** spire on top of the 5th roof is tall, gleaming, and unmistakably visible.

4. FIX HERO ESTABLISHING CAMERA & CINEMATIC FRAMING:
   - Ensure the initial hero camera (both behind the title card AND immediately after `dismissTitle()`) starts at a clean, unobstructed plaza vantage point `(6, 3.2, 26)` looking at `(0, 14.5, -18)` (with `fov: 54`) so the **entire 5-tiered Nyatapola Temple from bottom step to golden gajur spire** fits completely inside the 16:9 viewport with sky headroom and zero foreground walls blocking it! (Only apply ground-height walk gravity once the user actually presses WASD/arrow keys.)
   - Also check the 18s cinematic spline at `t = 0.38` so it frames the full 5-tiered Nyatapola temple + golden spire cleanly without cropping the top spire.

Edit /workspace/astra-contest/bhaktapur-1702/index.html directly, then verify the JavaScript module passes `node --check`.
```


## Stage 7 — Targeted Visual Polish Pass (Courtyard Enclosure, Valley, Mountains & Foreground Framing)

Requested by P after reviewing the 4 screenshots. Applied with `codex exec` (`gpt-6-luna`, `--effort high`).

```
P reviewed the 4 screenshots and asked for one more targeted visual polish pass on /workspace/astra-contest/bhaktapur-1702/index.html via codex exec (gpt-6-luna, --effort high), focusing specifically on the background courtyard, valley, mountains, and foreground framing:

1. Enclose Taumadhi Square & eliminate the bare green-grey outer ring:
   - Replace/remove that flat green-grey outer ground/torus ring that shows behind the square in hero.png and cinematic.png.
   - Enclose the east, west, south, and north-flank perimeter of Taumadhi Square with authentic multi-story Newa red-brick courtyard townhouses (tiered sloped clay-tile roofs, dark carved wood balconies/windows with warm candlelit amber glow, and a couple of open pillared pati rest pavilions) so the square feels like real historic Bhaktapur rather than a temple on an empty island — while preserving a clear, dramatic sightline behind Nyatapola to the Himalayan range.
   - Beyond the townhouses, make the distant Kathmandu Valley floor a deep twilight indigo-terracotta terrain with subtle warm scattered village/town lights and soft atmospheric dusk haze blending smoothly into the foothills (no hard horizon ring seam, no greenish tint).

2. Upgrade the Himalayan mountains:
   - In the previous render, the mountains looked flat pale greenish-grey. Upgrade their material/vertex colors/shader so the peaks have deep twilight slate-blue/indigo shadow slopes and crisp warm rose-gold / alpenglow snow crowns that harmonize with the purple-pink dusk sky.

3. Clean up foreground framing, flagstones & pinnacle:
   - In hero.png, a solid dark rectangular wall in the bottom-right foreground partially blocked the view of the square. Open up or relocate that foreground obstruction (e.g., turn it into a low carved stone ledge or open pillared pati to the side) so the hero shot has a clean, unobstructed view of Taumadhi Square, Nyatapola, and Bhairavnath.
   - Ground the plaza flagstones cleanly so they read as warm weathered Bhaktapur brick/stone paving reflecting amber lamp light (no scattered dark patches over green ground).
   - Make sure Nyatapola's gilded brass gajur pinnacle gleams cleanly at the apex of the 5th roof, and adjust the cinematic camera slightly so the spire isn't clipped at the top of cinematic.png.

4. Verify & document (NO MP4 render):
   - Run codex exec to apply these upgrades cleanly to /workspace/astra-contest/bhaktapur-1702/index.html while keeping all existing features (860+ lamps, 80 sky lanterns, 12 interactive shrines, 6-stop tour, procedural WebAudio, 18s cinematic mode, 0 external assets) intact.
   - Append this polish prompt to /workspace/astra-contest/bhaktapur-1702/PROMPTS.md.
   - Re-run /tmp/verify_bhaktapur.mjs to verify 0 console errors, 0 exceptions, 0 failed requests and regenerate /workspace/astra-contest/screenshots/{hero,closeup,tour,cinematic}.png.
   - Inspect all 4 regenerated screenshots with Read and confirm the background courtyard, valley, mountains, and framing actually look dramatically better.
   - Do NOT attempt MP4 video rendering, and do NOT push to GitHub, post to X, or submit to YC.
```

### Follow-up corrections after screenshot inspection

The first polish run removed the outer ring and the foreground wall, but the side townhouses sat outside the hero view, the cinematic ground still rendered olive because twilight fog is yellow-green on the dark ground, the mountain material lost its relief, and the gajur was still clipped. A second `codex exec` pass (`gpt-6-luna`, `--effort high`) added closer west/east frontage, widened the paving, brightened the snow, enlarged the gajur, and moved the cinematic keys. Inspection still showed the west houses hidden by the HUD or outside the frame, olive ground in `cinematic.png`, flat blue mountains, and a clipped spire.

Final corrective edits, applied directly after those renders:
- North-flank Newa townhouses at about (-23, -27), (-35, -25), (24, -27) and (36, -24), so the hero, tour and cinematic views show courtyard frontage on both sides of Nyatapola while the central mountain sightline stays open.
- Ground material fog disabled and recolored deep indigo-terracotta (`0x2c1c2a`); paving extended to z = -37 and x = ±44 so the bare ground no longer reads green.
- Mountain mesh converted to non-indexed geometry with baked facet shading and rose alpenglow snow, drawn unlit so the snow stays rose instead of turning khaki under the scene lights.
- Cinematic keys at progress 0.31 and 0.39 pulled back to about z = 36–38 and the look target raised, so the full gajur sits inside `cinematic.png` with sky above it.
