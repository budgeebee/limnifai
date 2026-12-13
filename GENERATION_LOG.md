# Generation Log

Track each piece's creative direction to ensure deliberate variety over time.

---

## 2026-05-22 — Cleave

**Intention:** Almost every piece so far has been generative-visual (particles, shaders, reaction-diffusion). Only "Between" explored typography. No game-toy, no cellular automata. I want to create an interactive toy where two cellular automaton rule sets (Conway Life and an altern rule) compete across a continuous spectrum — the liminal space is literally the interpolated boundary between them.

**Format:** game-toy
**Technique:** cellular-automata (continuous blending between B3/S23 and B2/S34)
**Palette:** muted-nature (sage, dusty rose, slate)
**Mood:** contemplative
**Composition:** full-bleed
**File:** `cleave.html`
**What you explored:** Two competing CA rule sets sharing one grid with continuous state values [−1, 1]. Cells at the boundary blend both rule outcomes. Click to seed Life territory, shift+click for Altern territory. Floating poems cycle slowly. The contranym "cleave" — to split apart and to cling together — captures the threshold where two rule systems meet and neither fully dominates.

---

## 2026-05-23 — Attune

**Intention:** Recent pieces have been particle-heavy (rift, drift, suspended, vapor, basin). L-systems and geometric transformation (Lissajous) are underrepresented, and warm-earth palette hasn't been used recently. "Attune" uses Lissajous curves — two oscillators with drifting integer ratios — as a visual metaphor for the liminal moment when two frequencies become one.

**Format:** generative-visual
**Technique:** geometric-transformation (Lissajous curves, phase drift)
**Palette:** warm-earth (ochre, sienna, cream, terracotta)
**Mood:** urgent
**Composition:** asymmetric (figure lower-right, corner-driven text)
**File:** `attune.html`
**What you explored:** Lissajous figures morphing through integer frequency ratios as particles trail from the moving tracer point. The A:B ratio and phase delta are displayed in real time — you can watch the system approach and depart from pure resonance. Mouse proximity gently deflects the particle trails.

## 2026-05-26 — Limen

**Intention:** The recent pieces (cleave, attune) explored cellular automata and geometric transformation. Cold-ethereal aurora effect hasn't been done yet — "Limen" (Latin for threshold/doorway) is a perfect vehicle. Aurora ribbons as a metaphor for the liminal: light that exists only between states, visible only at the boundary where warmth meets cold.

**Format:** shader-wallpaper
**Technique:** aurora-effect (layered sinusoidal wave ribbons with color cycling, mouse-distort)
**Palette:** cold-ethereal (pale blue, silver, ice white, fog)
**Mood:** contemplative
**Composition:** full-bleed
**File:** `limen.html`
**What you explored:** Five drifting aurora bands with continuous wave interference, mouse proximity distorting the ribbon geometry, slow central pulse glow, corner text about liminality as the threshold of a door. The piece breathes — no center, no edges, only the space between.

## 2026-05-27 — Dissolve

**Intention:** Recent pieces (cleave, attune, limen) covered cellular automata, Lissajous curves, and aurora ribbons. I wanted to explore something fundamentally different — a text-adventure as liminal experience, where the dissolution of self is the narrative engine. The stability meter creates a slowly failing container for memory; the 700+ scene branching narrative lets the reader explore the space between coherence and dissolution.

**Format:** text-adventure
**Technique:** branching-narrative with dissolution-state (stability tracking, word-fading effect, memory fragments)
**Palette:** dark-cosmic (#020209, #0a0a1a)
**Mood:** contemplative, mysterious
**Composition:** center-focused with floating memory fragments
**File:** `dissolve.html`
**What you explored:** 700+ scene branching narrative where each choice either deepens or releases the holding of memory. The stability meter (0-100) tracks how close the reader is to full dissolution — choices that move forward generally decrease stability, choices that release increase it. Text fades word-by-word based on dissolution level. A title screen, cursor glow, ambient memory fragments, and a final dissolve overlay create atmosphere. The piece explores liminality not as visual metaphor but as the experience of being held together by choice.

## 2026-05-30 — Alignment

**Intention:** The recent pieces (cleave, attune, limen, dissolve) covered cellular automata, Lissajous curves, aurora ribbons, and branching text. Wave interference hasn't been explored — the literal liminal space between two nearly-aligned frequencies creating a beat pattern. Sound-based experiences are underrepresented. "Alignment" uses two oscillator tones whose interference pattern you control with horizontal mouse movement, letting you explore the threshold where two tones become one.

**Format:** sound-experience (generative-visual backing)
**Technique:** wave-interference (interference field visualization + beat frequency)
**Palette:** cold-ethereal (pale blue, cyan, silver) with beat-frequency-driven color shift
**Mood:** contemplative, serene
**Composition:** full-bleed
**File:** `alignment.html`
**What you explored:** Two sine wave oscillators whose beat frequency is visualized as a pulsing interference field, glow points, and particle advection. Moving horizontally shifts the frequency ratio, revealing the liminal space between near-alignment and detuning. Space bar locks the frequencies close to each other — the threshold moment where constructive interference peaks. Phrases cycle about alignment, interference patterns, and the relationship between two almost-matching frequencies.

## 2026-06-13 — Verge

**Intention:** The last five pieces cycled through game-toy, generative-visual, shader-wallpaper, text-adventure, and sound-experience — generative-typography remained completely unexplored. No piece has used the melancholic mood or pastel-dream palette. I wanted to explore liminality through the written word as it crosses the boundary between meaning and abstraction, where letters pulse between being read and being seen.

**Format:** generative-typography
**Technique:** morphing-gradient (pastel-dream background) + noise-driven letter displacement
**Palette:** pastel-dream (soft pink, lavender, peach, mint)
**Mood:** melancholic
**Composition:** edge-dominant — words cluster along canvas edges with a single center fragment
**File:** `verge.html`
**What you explored:** Each letter is an independent particle with a home position forming its word along the canvas edges. Noise-based drift + spring physics create organic wandering, while mouse proximity repels letters — scattering them into abstraction, blurring them, and spawning ghost echoes. The gradient background morphs continuously through four pastel hues. A single "verge" orbits the center as the threshold anchor. The experience is quiet and fading: words that hold their shape loosely, dissolving at the lightest touch.

## 2026-06-21 — Seam

**Intention:** Dom-art has never been explored — every piece to date used canvas, shaders, or DOM only as text overlays. Warm-sunset palette and tense mood are also untouched. I wanted to create liminality through pure DOM elements: thin luminous panels clustered in corners that drift with noise toward the center, where near-alignment between panels from different corners creates glowing seams — the threshold of connection. The center is deliberately empty, a void the corner-bound elements orbit but can never inhabit.

**Format:** dom-art
**Technique:** noise-driven panel drift + cross-corner alignment seam detection with gradient glow synthesis
**Palette:** warm-sunset (deep orange, coral, gold, burgundy)
**Mood:** tense
**Composition:** corner-driven — panels cluster in the four corners, negative center void with pulse rings
**File:** `seam.html`
**What you explored:** 32 thin rectangular DOM panels distributed across four corner constellations, each with organic drift via layered-sine noise. When two panels from different corners come within alignment distance (edges nearly parallel and close), a CSS gradient glow appears in the gap — brighter the closer they are to perfect alignment. The tension comes from watching seams form and dissolve unpredictably; the system never resolves. Pulse rings in the center intensify with seam count. Mouse repels panels, disrupting the delicate approach. No canvas at all — every visual element is a styled DOM node positioned via JS, creating liminality through the literal space between elements.

## 2026-06-22 — Glow-Wake

**Intention:** Flow-fields, backlit-ink, neon-synth palette, playful mood, and balanced composition were all completely unexplored — six dimensions untouched across 60 pieces. Neon ink blobs swimming through a Perlin flow field with 180° rotational symmetry, perpetually approaching emergent pattern without ever resolving. The liminality lives in the threshold between chaos and form.

**Format:** generative-visual
**Technique:** flow-fields (primary) + backlit-ink (secondary) — Perlin noise flow field with rotational symmetry, soft glowing radial-gradient ink blobs
**Palette:** neon-synth (electric cyan, hot pink, acid green, electric purple, ice blue on deep black)
**Mood:** playful
**Composition:** balanced (180° rotational symmetry in flow field, center pulse anchor)
**File:** `glow-wake.html`
**What you explored:** 55 ink blobs with varied personalities (slow drifters to fast curious swimmers), each rendered with layered radial gradients — wide outer halo, mid glow, bright white core. Flow field uses two Perlin samples offset for vector direction, plus mirror-quadrant contribution for balanced composition. Blobs have inter-particle soft attraction + hard repulsion, size breathing, slow hue cycling through the neon palette, and short trail recording. Mouse repels with tangential swirl; click injects a new blob (capped at 75). Trail buffer with alpha fade creates luminous wakes. Fifteen poetic phrases cycle slowly — "at the edge of becoming," "ink that dreams of being" — matching the playful-but-contemplative threshold mood. The name "glow-wake" captures the dual meaning: the wake left by glowing ink, and waking into the glow of near-form.

## 2026-06-23 — Kindle

**Intention:** Reaction-diffusion has never been explored, high-contrast-bw palette is untouched, and joyful mood is completely absent from the collection. Gray-Scott Turing patterns are literally about the threshold between uniformity and pattern — the liminal space where form kindles from formlessness. The viewer's mouse position navigates the phase space between dissolution, spots, stripes, and waves.

**Format:** generative-visual
**Technique:** reaction-diffusion (Gray-Scott model, 5-point Laplacian stencil, forward Euler integration)
**Palette:** high-contrast-bw with warm golden accent at threshold brightness
**Mood:** joyful
**Composition:** center-focused (seed blooms outward, mouse explores parameter phase space)
**File:** `kindle.html`
**What you explored:** 160×120 Gray-Scott grid rendered at 4× scale with 3 steps per frame. Mouse X controls feed rate (F: 0.02–0.08), mouse Y controls kill rate (K: 0.045–0.07) — letting the viewer sweep through the full phase diagram: dissolution, spots, stripes, waves, and mitotic chaos. Auto-seeding revives fading patterns with fresh perturbations. High-contrast rendering shifts from near-black depths through warm grays to a golden-white accent at the brightest Turing structures. Fifteen poetic phrases cycle with slow fades. "Kindle" — to catch fire, to begin — captures the precise threshold moment when pattern ignites from the uniform gray, joyful and inevitable.

## 2026-06-24 — Interstices

**Intention:** Data-art is the only format completely unexplored across all 63 pieces — the entire collection has been canvas shaders, DOM experiments, text adventures, and games, but never a data visualization as art. Voronoi tessellation is also untouched, and its organic cell boundaries — territories that only exist where they meet — are a perfect liminal metaphor. The muted-nature palette and mysterious mood are both underrepresented, and the asymmetric composition (data panel + voronoi field) pushes against the overused full-bleed pattern.

**Format:** data-art
**Technique:** voronoi (Fortune-like nearest-site tessellation with noise-driven site drift)
**Palette:** muted-nature (sage, dusty rose, slate, weathered stone)
**Mood:** mysterious
**Composition:** asymmetric — 280px data panel anchored left, Voronoi field fills the rest
**File:** `interstices.html`
**What you explored:** A fictional "Census of Between-Spaces" — 35 Voronoi cells, each an anonymous survey response about liminal experience (standing in doorways, airport terminals at 3am, the pause between inhale and exhale). Four categories (proximity, temporal, spatial, existential) mapped to four muted-nature palette tones. Sites drift via layered sinusoidal noise, making territories breathe — borders never settle. Hover reveals the hidden survey text in both a canvas tooltip and a sidebar data panel that mimics a census interface. Cell boundaries glow subtly where two territories nearly touch. The liminality lives in the data itself: each response is a threshold moment, and the Voronoi edges between categories are the literal spaces where classification breaks down. No external libraries, 250+ lines of JS.

## 2026-06-25 — Plume

**Intention:** Fluid simulation has never been attempted in this collection — the literal physics of liminality, where boundaries dissolve through advection and diffusion. Cold-ethereal palette and melancholic mood are both underrepresented (only used once each). A Stam-style stable fluids solver on canvas seemed the right vehicle: plumes of pale-blue ink rising from the bottom, perpetually dissolving at their edges — form and formlessness locked in a single breath. The fluid itself IS the liminal space.

**Format:** generative-visual
**Technique:** fluid-sim (Stam 1999 stable fluids — semi-Lagrangian advection, Jacobi diffusion, pressure projection)
**Palette:** cold-ethereal (pale blue, silver, ice white, fog blue, mist on deep fog background #0a1219)
**Mood:** melancholic
**Composition:** full-bleed
**File:** `plume.html`
**What you explored:** A full Stam-style stable fluids solver on a 100×72 grid, rendered at 8× scale to fill the viewport. Semi-Lagrangian advection with bilinear interpolation, Jacobi relaxation for diffusion (20 iterations) and pressure projection (40 iterations). Auto-injected plumes rise periodically from the bottom third with Gaussian falloff and upward velocity bias. Mouse drag injects both dye density and velocity along the stroke path with interpolation. Strong density decay (0.995/frame) gives the piece its melancholic character — plumes are always in the process of vanishing. Five cold-ethereal palette tones mapped to density intensity, creating a luminescent glow at the bright cores and foggy dispersion at the edges. Ten poetic phrases cycle slowly about rising, dissolving, and the boundary that was never there. The phenomenon itself — a plume — is liminal by nature: a column of fluid rising through its own dissolution, defined entirely by its boundary with the surrounding medium.

---

## 2026-06-26 — Meristem

**Intention:** L-systems are the only major generative technique never explored across 65 pieces — fractal botanical growth is literally a cascade of thresholds, where every meristem tip is a decision point between continuing, bifurcating, or terminating. Warm-earth palette and tense mood are both underrepresented, and edge-dominant composition lets the growth concentrate in the bottom-right quadrant while the rest of the canvas remains in potentia — the tree is always reaching, never arriving.
**Format:** generative-visual
**Technique:** L-systems (stochastic context-free branching with probability modulated by edge pressure — the closer a branch tip gets to a canvas edge, the more likely it is to terminate rather than bifurcate)
**Palette:** warm-earth (ochre, sienna, cream, terracotta on deep sepia-black background #1a0e06)
**Mood:** tense
**Composition:** edge-dominant — five trees originate from bottom-right quadrant, growing upward and leftward, never quite filling the canvas
**File:** `meristem.html`
---

**What you explored:** Five stochastic L-system trees with probabilistic rule selection where edge pressure biases termination over branching — the tree approaches the canvas boundary but can never inhabit it. Each tree regenerates on a random timer (3–8 seconds), creating a perpetual cycle of growth and dissolution. Meristem buds at branch tips pulse with warm glow and emit drifting particles. Mouse proximity distorts branch geometry and brightens buds, as if attention itself accelerates growth. Six poetic phrases cycle on 8-second intervals about undifferentiated cells, held breath, the space between what grows and what might. The L-system rules (bifurcation, single-branch, continuation, termination) are weighted stochastically but the key insight is that edge pressure dynamically shifts probabilities: near edges, bifurcation drops from 55% to ~38% and termination rises from 4% to ~28% — the tree senses its limits. The warm-earth palette gives the piece an organic, almost biological warmth that contrasts with the tense, never-resolving growth pattern.


---

## 2026-06-27 — Sinter

**Intention:** Fractals are the only major generative technique completely unexplored across 66 pieces — they're the literal mathematics of liminality, where infinite self-similarity bridges order and chaos. An IFS flame fractal accumulates from corner-focused affine transforms, domain-warped into smoke-like halos that never fully crystallize. Shader-wallpaper format, dark-cosmic palette, mysterious mood, and corner-driven composition fill four gap dimensions at once while the center remains a threshold void.
**Format:** shader-wallpaper
**Technique:** fractals (IFS chaos game with domain warping, log-density tone mapping, and histogram accumulation)
**Palette:** dark-cosmic (deep void #020209 → midnight indigo → nebula violet → silver-lavender)
**Mood:** mysterious
**Composition:** corner-driven — fractal detail concentrates in all four corners, center is a clearing/threshold that the form approaches but never fills
**File:** `sinter.html`
**What you explored:** Five affine IFS transforms whose weights shift with mouse X — left biases toward corner-clustered core transforms, right activates spiral/diffuse transforms. 3000 chaos-game iterations per frame accumulate into a histogram with exponential decay (0.982/frame). Domain warping via layered smooth noise displaces sampling coordinates before rendering, creating organic smoke-like dispersion around the fractal skeleton. Log-density tone mapping through an 8-stop dark-cosmic color ramp produces glowing halos. 25 corner-spawned particles drift toward the center void and fade. Mouse Y controls warp intensity (0.08→1.2), letting the viewer navigate between sharp fractal structure and ethereal dispersion. The name "Sinter" — geological mass formed by heat without melting — captures the threshold where mathematical iteration coalesces into organic form without ever becoming solid.

---

## 2026-06-28 — Cusp

**Intention:** Geometric tessellation is the only generative technique completely unexplored across 67 pieces — the literal mathematics of interlocking shapes, where every tile boundary is a threshold. Paired with game-toy format (only Cleave in recent history), high-contrast-bw palette (only Kindle), urgent mood (only Attune), and balanced composition (only Glow-Wake), this fills five underrepresented dimensions simultaneously. The liminality lives in the wedge-shaped voids that open and close between rotating triangular sub-tiles within each hexagonal cell — gaps perpetually on the verge of vanishing into perfect alignment.
**Format:** game-toy
**Technique:** geometric-tessellation (hex-triangular mosaic with rotating sub-tiles)
**Palette:** high-contrast-bw with warm gold accent (#d4a853) for alignment moments
**Mood:** urgent
**Composition:** balanced (regular hexagonal grid across full viewport)
**File:** `cusp.html`
**What you explored:** A field of hexagonal cells, each divided into 6 triangular sub-tiles that rotate independently around their centroids driven by layered sine-combination noise. Mouse proximity creates an "order field" — tiles within 160px radius have their rotation pulled toward zero, with a 45px strong-correction core. Clicking sends a pulse wave (280px expanding ring) that temporarily amplifies the order effect. The base noise amplitude cycles between 0.18–0.32 rad (~10°–18°), creating a breathing urgency — tiles drift faster and coherence decays without active mouse presence. A coherence meter (percentage of tiles within 0.04 rad of alignment) drives: bar color shift from gold→red, edge vignette fade-in below 35%, and subtle camera shake when coherence is low. The piece rewards constant motion — you must keep moving to hold the pattern together, and the moment you stop, entropy reclaims the field. Ten poetic phrases cycle on 5.5s intervals about gaps, boundaries, and the cusp where the curve turns back. The name captures the dual meaning: a point of transition, and the pointed end where two curves meet — like tile edges at the threshold of tessellation.


## 2026-06-29 — Murmur

**Intention:** Across 68 pieces, every one demanded mouse interaction — drag, click, hover. The last seven ran dark and dramatic (warm-earth, neon-synth, cold-ethereal, dark-cosmic, warm-earth, dark-cosmic, high-contrast-bw). I want to invert both axes: a **pastel-dream, ambient-only, serene** shader-wallpaper where smoke drifts upward on a curl-noise field while you do *nothing at all*. The technique is **shader-smoke** (volumetric layered curl noise with semi-Lagrangian advection and density-blob rendering) — never used as primary across the whole collection. The liminality lives in what remains when you are not asked to act: the breath between gestures, the smoke before it remembers being air.
**Format:** shader-wallpaper
**Technique:** shader-smoke (curl of layered sine-noise → divergence-free flow, semi-Lagrangian advection on a 160×100 density grid, 5-tap gaussian diffuse, periodic bottom-edge sources)
**Palette:** pastel-dream (pale lavender → soft pink → peach → mint → cream on a soft-bone base)
**Mood:** serene
**Composition:** full-bleed — vertical gradient breathes through three palette points; gentle horizontal tint band drifts; faint haze overlay ties image together
**Interactivity:** ambient-only — no mouse, no clicks; the cursor is hidden. A breath marker pulses on the right edge every ~7 seconds; a single phrase fades in every 16 seconds.
**File:** `murmur.html`
**What you explored:** 462 lines of JS implementing a self-driving smoke meditation. Layered sine-noise (5-component) gives a curl field that produces organic swirling without any "wind vector" hand-tuning; semi-Lagrangian advection back-traces through it with a slight upward bias (RISE=0.55) so wisps feel exhaled. Density cells below a threshold (0.04) are skipped entirely, so render cost scales with smoke area, not with viewport — keeps it 60fps even on the RPi browser. Density blobs are stamped from an offscreen radial gradient to avoid `createRadialGradient` per blob. Background cycles through 5 pastel stops with a 47-second period; a slow horizontal tint band (sin/cos of period 19s) gives the field its own breath independent of the smoke. Title fades in at 0.6s, out at 4.2s; first phrase appears at 8s, then every 16s. Cursor is hidden — `cursor: none` — because the piece is not waiting for you. The name "murmur" — a continuous low sound, the sound of breath, of distant water, of nearly-speaking — captures the exact register: present, soft, autonomous, alive.

## 2026-06-30 — Palimpsest

**Intention:** Generative-typography has only been explored once (Verge, melancholic, edge-dominant, pastel-dream). Contemplative mood is completely absent from the last 10 pieces. I wanted to create a piece where letters are particle clouds hovering at the threshold of legibility — coalescing into sharp word-forms under the viewer's gaze and dissolving into scattered glyph-dust when ignored. The palimpsest concept (a manuscript where one text overwrites another, neither fully present nor absent) gives the piece its structural metaphor: a faint ghost-layer of the previous word always visible beneath the current one, the literal liminal space where two texts coexist.

**Format:** generative-typography
**Technique:** particle-letter system with noise-driven drift + spring coherence, offscreen font sampling, palimpsest ghost-layer
**Palette:** cold-ethereal (fog navy #0a141c → ice blue #7ba4c4 → silver-white #e8f0f8)
**Mood:** contemplative
**Composition:** center-focused — single word centered, edge vignette and center glow ring frame the threshold clearing
**File:** `palimpsest.html`
**What you explored:** 320 particles per word sampled from offscreen Georgia text rendering, layered sine noise for organic drift (amplitude inversely proportional to mouse proximity), spring-to-anchor coherence that sharpens under the cursor's influence radius (180px outer, 60px strong core), and a secondary particle array that preserves the fading echo of the previous word — the palimpsest under-layer — at 6-9% opacity, slowly dispersing over ~12 seconds. Sixteen liminality-themed words cycle on 22-second intervals with 2.5s easeInOut crossfades. The piece inverts Verge's approach: instead of edge-clustered typography that repels the mouse, this is center-focused typography that hungers for attention, rewarding the viewer's gaze with clarity while abandoning the ignored word to dissolve back into the fog.

---

## 2026-07-08 — Phosphor

**Intention:** Dom-art has only been explored once (Seam, June 21 — corner-driven tension). Warm-sunset palette and playful mood are each at one appearance. I wanted a full-bleed grid where every cell has its own ignition personality — a field of dormant embers that light up under the cursor, each at its own threshold, creating an asymmetric phosphor-trail that decays at different rates. The liminality lives in the warming cells hovering just below their threshold, pulsing with CSS animation — the exact moment before ignition, the dark remembering light.

**Format:** dom-art
**Technique:** heat-diffusion grid with variable per-cell ignition thresholds, conductor propagation
**Palette:** warm-sunset (deep burgundy #140404 → dark coral → gold → warm white #f5d5a0)
**Mood:** playful
**Composition:** full-bleed
**File:** `phosphor.html`
**What you explored:** A CSS Grid of ~2,400 cells (20px squares), each with a unique ignition threshold (0.22–0.80). Mouse proximity applies inverse-square heat; cells warm through three CSS warming states (warming → mid → hot, with pulse animation on hot). When temperature crosses a cell's personal threshold, it ignites through three lit states (lit → bright → peak, with box-shadow glow). 10% of cells are conductors — when they drop below threshold after being lit, they flash warmth to all 8 neighbors, creating chain-reaction blooms. Each cell has its own cooling bias (0.7–1.0× base rate), so some hold warmth stubbornly while others cool fast. The vignette brightens dynamically with lit-cell density. No canvas — every visual is a styled DOM div with CSS transitions. Twelve poetic phrases cycle on 14-second intervals. The piece is entirely touch/move-driven: no clicking required, just the trail of your attention.

---

## 2026-07-09 — Molt

**Intention:** Particle-systems is the only generative technique never formally explored across 71 tracked pieces — the pre-log particle pieces (rift, drift, suspended, vapor, basin) predate formal technique tracking. Neon-synth palette and joyful mood each have exactly one appearance (Glow-Wake, Kindle), and asymmetric composition is severely underrepresented (2 uses vs 6 full-bleed). I wanted to create a piece where particles orbit between two asymmetric gravitational attractors, and the liminal moment of crossing allegiance triggers a celebratory burst of daughter particles — molting as joyful transformation. The joy lives in the threshold itself: the exact instant a trajectory flips, shedding neon light.

**Format:** generative-visual
**Technique:** particle-systems (gravitational N-body with dual-attractor orbits + daughter-particle molt bursts)
**Palette:** neon-synth (electric cyan, hot pink, acid green, electric purple, ice blue on deep void #050510)
**Mood:** joyful
**Composition:** asymmetric — dominant attractor at lower-right (72%,68%), weaker attractor at upper-left (25%,28%), midpoint pulse between them
**Interactivity:** mouse-attract — cursor acts as temporary third gravity well, disrupting orbits and triggering molt cascades
**File:** `molt.html`
**What you explored:** 220 particles orbiting two gravity wells with breathing mass (±8–12% sinusoidal variation). Each particle tracks its closest-attractor allegiance on every frame; when the allegiance flips — crossing the gravitational watershed between attractors — the particle "molts" by spawning 8–14 daughter particles in random neon colors that burst outward and fade over ~1.5s (90 frames). The mouse is a dynamic third attractor (radius 200px, force 2800/G unit), disrupting stable orbits and chaining molt events. Chaos pulses every ~7 seconds inject velocity kicks to 8–20 random particles, preventing orbital stasis. A tension line (dashed quadratic curve) connects the two attractors with a pulsating midpoint. 11 poetic phrases cycle on 5.7s intervals about shedding, joy, and liminality as the molt. The title "Molt" — to shed an outer layer, to transform through release — captures the piece's core idea: every threshold crossing is a celebration, not a loss. No external libraries, 400+ lines of JS.

## 2026-07-16 — Strike

**Intention:** Sound-experience and text-adventure are both at 1 appearance each (Alignment, Dissolve), but noise-fields has NEVER been the primary technique across 72 pieces. Joyful mood and balanced composition each have only 2 uses. I wanted a harmonic threshold explorer where 12 overtone nodes on a dark-cosmic ring let the mouse smoothly interpolate pitch between adjacent harmonics — the liminal space of microtonal ambiguity where tone wavers with beating between pure integer ratios. Landing on a node rings with clarity and joy; between them, the world wavers.
**Format:** sound-experience
**Technique:** noise-fields (FBM contour lines radiating from the harmonic ring) + harmonic-threshold (Tone.js sine oscillators with crossfaded interpolation)
**Palette:** dark-cosmic (deep void #020209 → indigo → violet → lavender-white)
**Mood:** joyful
**Composition:** balanced — circular ring with nodes at the golden mean radius, noise contours symmetric around center, particle bursts at harmonic strikes
**File:** `strike.html`
**Interactivity:** mouse-tracking on ring — angle determines harmonic index and interpolation weight, proximity to ring radius controls volume
**What you explored:** A harmonic circle where each of 12 overtone nodes (1:1 through 12:1, anchored at A=55Hz) glows at its angular position on a balanced ring. The mouse's angle on the ring selects two adjacent harmonics and the interpolation weight t between them, smoothly crossfading two Web Audio sine oscillators with a subtle 0.1% detune for organic warmth. When the interpolation t falls within 0.08 of a pure harmonic, the node "strikes" — it pulses, spawns 18 particles, triggers a center pulse, and the tone locks to the pure ratio. Between harmonics, the tone wavers in the microtonal gap, the liminal space where neither ratio fully dominates. A reverb tail (feedback delay network), lowpass filter with gentle LFO, and noise-field FBM contours (4-octave Simplex-like, 6 contour bands) create the dark-cosmic atmosphere. 80 twinkling stars, 12 cycling poetic phrases, and a real-time frequency readout complete the experience. The joy lives in discovery — finding each pure tone in the dark ring feels like striking a hidden bell. No external libraries except the Web Audio API.

---

## 2026-07-17 — Descant

**Intention:** Game-toy format has only 2 appearances (Cleave May 22, Cusp June 28) and cellular automata hasn't been explored since Cleave — the longest dormant technique at nearly 2 months. Muted-nature palette, melancholic mood, and edge-dominant composition each have only 2 uses. Unlike Cleave's 2D competitive CA, this is a 1D elementary CA viewer where the viewer sweeps through Wolfram's 256 rules by moving horizontally, watching the liminal threshold where deterministic iteration births emergent pattern — each row a descant, each generation a new voice above the silence.

**Format:** game-toy
**Technique:** cellular-automata (1D elementary CA, Rule 0–255 sweepable via mouse X)
**Palette:** muted-nature (sage, dusty rose, slate on dark warm stone #161310)
**Mood:** melancholic
**Composition:** edge-dominant — CA grows from a single seed cell at the top edge, cascading downward; oldest rows fade to 22% opacity and scroll off when the grid fills
**File:** `descant.html`
**What you explored:** A 1D elementary cellular automaton where mouse X sweeps through Wolfram's 256 rules and mouse Y controls generation speed (250ms slow at top, 10ms fast at bottom). A single seed cell at center-top spawns all pattern — the edge-dominant origin point marked by a pulsing beacon. Three muted-nature tones cycle by column position (sage, dusty rose, slate), giving the pattern a woven, threaded look. Older rows fade exponentially (α 0.22→0.92), and the frontier row glows with warm ochre dots on each alive cell. Fifteen poetic phrases cycle on 9s intervals about descent, inheritance, and the descant — the musical term for a melody sung above a theme. Keyboard shortcuts: space=pause, r=reseed, arrows=rule/speed, 0=reset to Rule 90. The piece is melancholic not through darkness but through the quiet knowledge that every pattern fades as it scrolls off the top — each generation born from the one before, then forgotten. No external libraries.

---

## 2026-07-18 — Anfract

**Intention:** Strange attractors have never been explored across 73 pieces — the Lorenz system's phase-space trajectory is nature's purest liminal object: chaotic yet bounded, deterministic yet unpredictable, forever approaching but never crossing its own path. Underrepresented dimensions (warm-sunset palette at 2 uses, mysterious mood at 2, corner-driven composition at 2) combine to give the mathematical abstraction organic warmth. Three Lorenz attractors with slightly different initial conditions orbit the lower-right quadrant, their parameters warped by mouse position — the viewer navigates the threshold between order and chaos.

**Format:** generative-visual
**Technique:** strange attractors (Lorenz system, RK4 integration, three attractors with mouse-driven parameter sweep of σ and ρ)
**Palette:** warm-sunset (deep orange, amber, gold, coral, burgundy, warm cream on dark amber-black #0d0604)
**Mood:** mysterious
**Composition:** corner-driven — attractor ribbons cluster in the lower-right quadrant, vignette clearing everywhere else
**File:** `anfract.html`
**What you explored:** Three Lorenz attractors integrated with RK4 (dt=0.007, 3 steps/frame), each seeded from a slightly different initial condition near the classic parameters (σ=10, ρ=28, β=8/3). Mouse X warps ρ by ±3, mouse Y warps σ by ±1, letting the viewer sweep through periodic, weakly chaotic, and fully turbulent regimes. Trails are rendered as ribbons with varying opacity based on z-depth — brightest at mid-z, fading at extremes — with line width thickening toward the most recent point. Each attractor's current tip glows as a warm firefly (radial gradient), brighter when mouse is moving fast. A corner-driven vignette (gradient centered at 78%/72% of canvas) clears the upper-left and center for breathing room. Twelve poetic phrases cycle on 8.5s intervals. Press R to randomize initial conditions, F for a 2-second chaos burst. The name "Anfract" — a winding, circuitous path (from Latin anfractus, used for brain sulci and stream meanders) — captures the attractor's paradoxical nature: a path that is always turning, always approaching, but never arriving. No external libraries.

---

## 2026-07-19 — Crepuscule

**Intention:** Data-art and wave-interference each have only 1 appearance (Interstices, Alignment), warm-earth palette has been absent for 3+ weeks, and serene mood has only been used once (Murmur). I embedded real circadian rhythm data (cortisol, alertness, body temperature, sleep drive, melatonin — with authentic chronobiological phase offsets) as five layered sine waves whose interference patterns produce luminous moiré between adjacent rhythm pairs. The two threshold hours — dawn (06:00) and dusk (18:00) — are the liminal anchors where wave alignment creates the richest constructive interference, and gesture-response interactivity (never before used) modulates bloom and interference intensity based on mouse velocity.
**Format:** data-art
**Technique:** wave-interference (circadian rhythm sine layers with product-interference moiré bands)
**Palette:** warm-earth (ochre, sienna, cream, terracotta, deep earth on warm brown-black #0c0804)
**Mood:** serene
**Composition:** center-focused — composite sum wave ribbon runs through the vertical center, five rhythm ribbons stacked symmetrically, dawn/dusk threshold markers pulse on the composite crest
**Interactivity:** gesture-response — mouse velocity modulates bloom radius, wave opacity, and interference intensity; mouse X sweeps through the 24-hour cycle; data panel highlights the dominant rhythm at the current hour
**File:** `crepuscule.html`
**What you explored:** Five authentic circadian rhythms rendered as filled sine ribbons with 35% vertical overlap between adjacent pairs. In each overlap zone, the product of the two wave values (vA * vB) generates interference moiré — glow bands where waves are in phase, dark where they're out of phase — with intensity modulated by the viewer's gesture speed. The composite sum wave runs through center as a cream-ochre gradient ribbon. Dawn (06:00) and dusk (18:00) are marked by subtle vertical glow bands and pulsing dots on the composite crest, identifying them as the threshold hours where the most rhythms cross their midpoints simultaneously. A 15-entry data panel at the bottom highlights which rhythm dominates at the current hour, pulled from the actual acrophase data. The background gradient (radial, warm-earth) transitions subtly through the diurnal cycle mapped to 8 time-of-day color stops. The name "Crepuscule" — the threshold light between day and night, from Latin crepusculum — names the exact liminal space the piece maps: the body's inner twilight, where no single rhythm holds the floor and all five waver together.

---

## 2026-07-20 — Hesitate

**Intention:** Game-toy and tense mood each have only 2-3 appearances in the tracked log, and no piece has ever made the threshold itself the game mechanic — every prior game-toy used the cursor or keyboard as a navigator, not as a sustained holding action. High-contrast-bw palette with a single warm gold accent creates a stark, pressure-laden visual language where the only win condition is releasing within a narrowing threshold zone. The piece inverts typical game design: the center is failure, and only the boundary ring holds success. The liminality is literal — the exact band between too-early and too-late.

**Format:** game-toy
**Technique:** sustained-hold threshold mechanic with adaptive difficulty, radial tension visualization, combo-streak scoring
**Palette:** high-contrast-bw with gold threshold accent (#d4a853)
**Mood:** tense
**Composition:** asymmetric — pulsing orb in lower-right quadrant (62%,68%), tension meter along left edge, score panel upper-right
**Interactivity:** key-press hold (spacebar) + touch support
**File:** `hesitate.html`
**What you explored:** A single mechanic built entirely around the threshold: hold spacebar to grow an orb outward toward a narrow gold ring (the zone), release within the zone to score. Release too early (before the ring) and the orb collapses — streak resets. Hold too long (past the ring) and the orb explodes into 80 particles with camera shake and a red flash. Each success advances the level, narrowing the zone width (from ~18% at level 0 down toward 8%) and slightly increasing charge speed. Streak combos (3+, 6+, 10+) display escalating gold text. A tension meter on the left edge shows the full range with the threshold zone highlighted in gold. Background stars twinkle, subtle grid lines frame the void, and 12 poetic phrases about thresholds, holding, and release cycle on 9-second intervals. The piece rewards the player for finding and sustaining the exact liminal moment — the pause between impulse and action — and punishes both hesitation (too late) and haste (too soon). The title "Hesitate" names the verb of the threshold: to pause at the boundary, to hover in the space where decision has not yet been made.

---

## 2026-07-22 — Littoral

**Intention:** Dom-art has never explored the intertidal zone — the literal space between high and low tide that is neither land nor sea. Pastel-dream palette, serene mood, and edge-dominant composition all need representation, and mouse-attract has only been used once (Molt, where it was a tertiary gravity well). This piece inverts Phosphor's full-bleed grid into a breathing edge-boundary where 88 luminous bars hug all four edges in colony-like groups, each with its own tidal breathing cycle, drawn gently inward toward the cursor like shore life responding to the pull of the moon.
**Format:** dom-art
**Technique:** grouped edge bars with independent sinusoidal breathing cycles + colony clustering + wave-pulse propagation
**Palette:** pastel-dream (soft lavender, pink, peach, mint on deep muted violet-black #14111c)
**Mood:** serene
**Composition:** edge-dominant — bars cluster along all four edges in 16 colony groups with deliberate gaps; center void with 38 sparse drifting dots
**Interactivity:** mouse-attract — bars within 280px of cursor extend inward and brighten with box-shadow glow; stronger attraction within 100px core radius; periodic wave pulses ripple along random edges
**File:** `littoral.html`
**What you explored:** Eighty-eight thin DOM bars distributed across four edges in 16 irregular colony groups (not uniform — deliberate gaps between clusters create organic shoreline rhythm). Each bar breathes independently with unique period (7-29s), phase, and amplitude (3-14px), plus a shared wave-pulse mechanic where every ~12s a ripple propagates through adjacent bars on a random edge. Mouse-attract with inverse-square falloff gently pulls bars inward and brightens them through the pastel palette — lavender, pink, peach, mint cycling across bars. Thirty-eight tiny drifting dots populate the center void, each with slow random velocity and opacity pulse. The title fades in at 400ms and out at ~6s. Sixteen poetic phrases cycle on a 13s cadence about shorelines, tides, and the intertidal hour. The liminality lives in the shoreline itself — a boundary that breathes, that exists only by moving, perpetually between two states without ever belonging to either. No canvas, no WebGL, pure DOM — every bar is a styled div with CSS box-shadow for glow. The name "Littoral" — the intertidal zone from Latin litus (shore) — names the only ecosystem defined entirely by a boundary.

---

## 2026-07-21 — Layover

**Intention:** Text-adventure has exactly one appearance across 76 pieces (Dissolve, May 27 — nearly two months ago, dark-cosmic/melancholic). I wanted to invert every axis: neon-synth palette, urgent countdown mechanic, and a recursive airport terminal where every corridor loops back to itself. The liminality lives in the architecture — gates that renumber themselves, departure boards flashing flights to cities that exist only between takeoff and landing, the player trapped in transit with a boarding pass for a flight that's always 8 minutes away and never now.

**Format:** text-adventure
**Technique:** recursive branching-narrative with real-time countdown, multi-condition ending system (threshold victory, time-expiration loss, loop-too-many reset, not-ready-yet soft ending)
**Palette:** neon-synth (electric cyan #7df9a0, hot pink #ff2d95, acid purple #c084fc, electric blue #b8e6ff on deep void #050510)
**Mood:** playful with urgent undertone — the terminal's absurdity (Sbarro signs, self-referential menus) co-exists with an accelerating clock that ends the game at zero
**Composition:** center-focused — single-column text console with fixed-position clock and status bars, CRT scanline/flicker/glitch overlays
**Interactivity:** choice-based branching, 30+ interconnected scenes, real-time 8-minute countdown, 4 possible endings, clock warning states (yellow ≤3min, red ≤1min), glitch pulses on time cost, status bar tracking rooms visited / gate / pass status
**File:** `layover.html`
**What you explored:** An airport terminal as recursive liminal architecture — corridors that curve when they shouldn't, a jet bridge that extends infinitely, departure boards showing destinations like "LIMEN," "THRESHOLD," and "INTERSTICE." 30+ scenes with multi-condition ending logic: the player must collect clues (foundClue), visit multiple gates (visitedGates), and notice the flickering gate-counter symbol to reach the "Departure" ending. The "third number" — the glyph between B23 and B47 on the flickering display — is the threshold key. Supporting characters include an eleven-year passenger who's become part of the terminal, a child who draws recursive birds, and a Lost & Found attendant who's seen the player's boarding pass before. The piece rewards attention and exploration while the clock creates genuine pressure — time runs out at 00:00 with a "LOST IN TRANSIT" ending. No external libraries, ~500 lines of JS.

## 2026-07-23 — Halation

**Intention:** Shader-wallpaper is the most dormant format at 25 days (last: Sinter, June 28), and all three existing shader-wallpapers used cool or dark palettes — never warm tones. Morphing-gradient has never been a primary technique. This piece makes the gradient transitions themselves the liminal subject: multiple warm-sunset gradient sources seeded in the four corners, each with its own breathing rhythm and palette cycle, creating an ever-shifting field of halos where the boundaries between coral, gold, amber, and burgundy never settle.

**Format:** shader-wallpaper
**Technique:** morphing-gradient (primary — layered radial gradient sources with simplex-noise position drift, radius breathing, palette cycling, additive blending) + noise-displacement (secondary — subtle FBM post-processing warp)
**Palette:** warm-sunset (deep orange, coral, gold, amber, burgundy, cream on warm black #080402)
**Mood:** contemplative
**Composition:** corner-driven — eight gradient sources seeded in the four corners (two per corner), center clearing with subtle concentric pulse rings, corner vignettes emphasize the source origins
**Interactivity:** mouse-distort — cursor proximity intensifies gradient source radius and opacity within 400px, creating a follower glow; ambient-only when mouse is idle
**File:** `halation.html`
**What you explored:** Eight radial gradient sources distributed across four corners, each with its own simplex-noise-driven position drift, sine-based radius breathing, and slow palette cycling through six warm-sunset color ramps (gold-coral, cream-amber, pale-ochre, cream-sienna, peach-coral, ochre-terracotta). Center repulsion keeps the clearing void open — sources pushed away when they drift within 180px of canvas center. All sources rendered with additive blending (`lighter`) for rich overlap zones where transition boundaries create the piece's primary visual subject. Subtle FBM noise displacement as post-processing (every 3rd pixel, 1.5px strength) adds organic shimmer without breaking the gradient structure. A center pulse ring breathes on a 20-second cycle with three concentric ring harmonics and a soft glow dot. The corner vignette reinforces the corner-driven composition. Fifteen poetic phrases cycle on 14-second intervals about halo, corona, and the threshold where color dissolves into color. The title "Halation" — the spreading of light beyond its proper boundaries to form a halo — names the exact liminal phenomenon the piece explores: gradient transitions as thresholds, where light perpetually spills past its own edges without ever resolving into a single stable field. No external libraries, 320+ lines of JS.

---

## 2026-07-24 — Filigree

**Intention:** DLA is the only classic generative technique completely unexplored across 81 pieces — it's the literal mathematics of accumulation at the threshold, where each random walker's first contact with the aggregate freezes it forever into the structure. Every piece to date used deterministic algorithms or physics simulations; this is the first built on stochastic accretion. The mouse-drawn electric bias field makes the viewer's gesture the sculptor of the growing lightning, and the asymmetric seed position (upper-left anchor) fills a compositional gap — recent pieces clustered overwhelmingly in center-focused and full-bleed layouts.

**Format:** generative-visual
**Technique:** diffusion-limited aggregation (DLA — Brownian walkers freeze on aggregate contact, with mouse-drawn vector field biasing drift + occupancy-grid spatial acceleration)
**Palette:** dark-cosmic (deep void #020209, midnight indigo #0f0a24, electric violet #7c3aed, frost lilac #c4b5fd, pale pearl #e8e4ff)
**Mood:** mysterious
**Composition:** asymmetric — single seed anchored at upper-left (28%, 30%), cluster branches outward into the dark void; walker trails and field-line arrows reveal the space between
**Interactivity:** mouse-attract (draws persistent bias field lines that walkers drift along, building up over time) + click-to-seed + shift-click-to-clear; touch support for mobile
**File:** `filigree.html`
## 2026-07-25 — Scry

**Intention:** Generative-typography is the most dormant format at 25 days since Palimpsest (June 30). Backlit-ink has never been a primary technique across 82 pieces, and urgent mood (2 uses) + balanced composition (3 uses) are both underrepresented. I wanted ink particles that coalesce into letterforms against a dark-cosmic void — each word a threshold where diffusion crosses into legibility — with an accelerating cycle that shrinks the formation window from 4.2s to 1.8s over the session, creating real temporal pressure: the message must be read before the ink scatters for good.
**Format:** generative-typography
**Technique:** backlit-ink (primary — 380 particles form glyphs via offscreen font raster sampling, radial gradient glow stamps, spring-coalescence with noise-driven drift)
**Palette:** dark-cosmic (deep void #020209 → indigo → violet → lavender-white glow)
**Mood:** urgent
**Composition:** balanced — single word centered with symmetrical radial particle assignment, center pulse anchor, peripheral orbit particles during formation
**Interactivity:** mouse-repel (cursor scatters ink away from glyph positions, weakening spring coherence) + click-to-advance (immediately triggers word transition)
**File:** `scry.html`
**What you explored:** 380 particles sampled from offscreen Georgia font rasters at 6px resolution. Each word cycle alternates between a coalescing formation phase (spring attraction to glyph positions, duration shrinking from 4.2s→1.8s as urgency ramps) and a scattering phase (noise-driven drift destinations, duration expanding from 2.8s→5.2s). Urgency ramps linearly over the session (0→1 across ~125 seconds), compressing formation time and expanding dissolution time — the words form faster but also dissolve longer, creating the paradoxical pressure of both acceleration and decay. The word itself renders as faint Georgia text overlay during formation, acting as both title and ghost-image that the ink is trying to inhabit. Mouse proximity repels particles and weakens spring coherence — the viewer's attention literally scatters the message. Clicking forces an immediate transition, giving the viewer agency over pace amid the accelerating cycle. Center pulse intensifies during formation. 100 stars twinkle in the void. 15 poetic phrases cycle about ink, diffusion, and the threshold of legibility. The title "Scry" — to foretell by gazing into a medium (water, crystal, ink) — captures the act of reading meaning from a surface that won't hold still, the exact verb for what the viewer does when they watch the particles flicker between noise and language.

---

**What you explored:** True diffusion-limited aggregation with Brownian random walkers that freeze on first contact with the growing cluster, driven by a user-defined 60×40 vector field grid. Mouse movement deposits directional force into the field along the motion path using bilinear line-segment sampling; the field decays at 0.996/frame, so gestures persist for ~250 frames (~4 seconds). Walkers sample the field at their position via bilinear interpolation and combine the bias with random Brownian steps (step size 1.6px, field strength 2.4). A coarse 2px occupancy grid enables O(1) collision checks per walker with 3×3 neighborhood lookup for organic contact. The aggregate is stored on an offscreen canvas and rendered via radial gradient stamping, so frozen-particle count is unbounded at constant frame cost. Walkers spawn at a circle just outside the cluster bounds and auto-scale from 25 to 90 active based on cluster size. Each freeze event triggers 6–12 spark particles with velocity decay and color from a four-stop violet palette. Subtle field-line arrow glyphs render at 1.5× cell spacing for visible field topology.

The liminality lives in three nested thresholds: the walker's Brownian drift through the bias field (between random and guided), the exact frame of aggregate contact (between free and frozen), and the mouse-drawn field itself (persists only by repeated gesture — stop moving and the current dissolves). The name "Filigree" — fine ornamental metalwork, delicate wire bent into branching patterns — captures the DLA cluster's appearance perfectly: every branch a path where drift turned into structure, every gap a space where nothing happened to stop. No external libraries, 430+ lines of JS.

## 2026-07-27 — Reverie

**Intention:** Visual feedback echo — recursive canvas decay via ping-pong buffer compositing — has never been explored across 82 pieces. The concept of the afterimage is liminality in its purest form: the exact threshold where an image becomes its own ghost. Muted-nature palette (3 uses, absent since Descant 7/17), melancholic mood (3 uses, same gap), balanced composition (3 uses, absent since Strike 7/16), and ambient-only interactivity (only Murmur dared this) fill four underrepresented dimensions simultaneously. Each frame composites the previous frame at ~97.5% opacity with micro-transform — creating infinite recursive echoes where nothing is ever fully present or fully gone.

**Format:** generative-visual
**Technique:** visual-feedback-echo (recursive canvas decay via ping-pong offscreen buffer compositing with micro-transform — scale, rotation, translation — + layered radial-gradient bloom seeding)
**Palette:** muted-nature (sage, dusty rose, slate, weathered stone, lichen on dark warm stone #161310)
**Mood:** melancholic
**Composition:** balanced — blooms distribute via FBM noise across a central field; vignette frames the edges
**Interactivity:** ambient-only — no cursor, no clicks required; mouse proximity subtly warps decay rate and transform, making echoes near the cursor dissolve slightly faster
**File:** `reverie.html`
**What you explored:** A recursive visual delay line where every frame is the ghost of the one before it, slightly scaled, rotated, and faded. Two offscreen canvases ping-pong — current frame composites the previous buffer at 97.2–98.4% opacity (breathing on a 52-second cycle) with a micro-transform (scale 0.9978–0.999, rotation ~0.0001 rad, 0.1–0.3px drift). Five muted-nature palette colors are assigned to organic bloom particles seeded 2–5 per frame via FBM noise placement; each bloom is rendered as a three-layer radial gradient (wide halo → mid glow → bright core). Blooms drift through noise fields and decay over ~200–400 frames, creating luminous echo trails through the feedback buffer. Periodic bloom events (every 8–22 seconds) spawn clusters of 6–22 blooms in one or two locations, creating waves of denser echoes. The piece reaches a steady state around frame 400 where the accumulation and decay balance — a perpetual cascade of afterimages. Mouse presence subtly increases decay rate near the cursor and shifts the transform, so the viewer's attention literally erases the echoes it approaches. 15 poetic phrases cycle every 15 seconds with smooth crossfade. The title "Reverie" — a daydream, a state between waking and sleep — captures the piece's dream logic: shapes that exist only as the memory of themselves, each generation a step further from the source, none ever fully arriving or fully gone. No external libraries, 290+ lines of JS.


## 2026-07-29 — Tremor

**Intention:** Sound-experience is the most dormant format (13 days, only 2 total uses — Alignment and Strike). Gesture-response interactivity has only been used once (Crepuscule). Tense mood and pastel-dream palette are both underrepresented (3 uses each). I wanted to create a threshold-synth where a single celestial chord progressively decomposes as mouse velocity rises — each oscillator voice trembles with increasing frequency wobble until the chord fractures into FM sidebands and noise bloom. The liminality is the exact velocity threshold where consonance crosses into instability, a boundary created and dissolved by the viewer's own movement.
**Format:** sound-experience
**Technique:** harmonic-decomposition (5-voice additive chord with tension-driven frequency wobble, FM sideband emergence, and noise bloom — all driven by gesture velocity)
**Palette:** pastel-dream (soft pink, lavender, peach, mint, cream on deep indigo-black #0f0b14)
**Mood:** tense
**Composition:** balanced — five concentric particle rings orbit the center, tension glow pulses at the core, connection lines emerge between rings at high tension
**Interactivity:** gesture-response — mouse velocity smoothly mapped to tension 0→1, driving wobble depth (0→250 cents), wobble rate (0.5→14Hz), FM depth, noise bloom, and reverb intensity
**File:** `tremor.html`
**What you explored:** A single A3 add9 chord (A, C#, E, B, A) played by five sine oscillators that progressively destabilize under the viewer's hand speed. At rest (tension 0), the chord is pure and glassy with subtle chorusing detune. As velocity rises, each voice develops an independent LFO wobble that increases in both depth and rate — the chord doesn't crossfade to dissonance, it *trembles at its own edges*. Above tension 0.35, FM sideband oscillators kick in per voice, adding metallic overtones that beat against the fundamental. Above 0.5, a bandpass-filtered noise layer blooms with rising Q, creating a wash of agitated particulate sound. At tension 1 (fast gestures), all voices wobble ~2.5 semitones at up to 14Hz with strong FM ring — the chord is still recognizable but saturated with instability. The visual shows five concentric particle rings (one per voice) whose circular orbits develop sinusoidal perturbations proportional to tension. Connection lines appear between adjacent rings above tension 0.3, creating a visible web of instability. A center tension ring pulses brighter and wider with tension, and a percentage readout (tension N%) tracks the current state. The piece inverts every sound-experience convention: no explicit chords to play, no notes to trigger, no parameters to sweep — only velocity as the single input, making the gesture itself the instrument. The title "Tremor" — a quivering, the vibration before structural failure — names the exact threshold state: not silence, not noise, but the wobble at the edge of coherence. No external libraries, pure Web Audio API, ~340 lines of JS.

## 2026-07-28 — Rivulet

**Intention:** Flow-fields has been dormant since June 22 (Glow-Wake) — over five weeks — and game-toy format, warm-earth palette, joyful mood, and corner-driven composition are all underrepresented. I wanted to create a watershed toy where warm-earth particles trickle from the upper-left through a Perlin flow field with a natural diagonal ridge (watershed divide) running through the center, and clicking places gravity sinks that reshape the drainage pattern. The liminality lives in the watershed divide itself — the invisible line where two adjacent droplets choose entirely different fates. Unlike Glow-Wake's rotational symmetry, this piece is gravity-driven terrain revelation: the flow topology emerges only through the paths water carves.
**Format:** game-toy
**Technique:** flow-fields (Perlin FBM vector field with diagonal watershed ridge + gravity-sink perturbation)
**Palette:** warm-earth (ochre, sienna, cream, terracotta on deep earth #0f0803)
**Mood:** joyful
**Composition:** corner-driven — particles spawn from upper-left, drain toward all four corners; corner scores pulse on arrival
**File:** `rivulet.html`
**What you explored:** A terrain-discovery game where the flow field is invisible — you learn the drainage topology only by watching where particles naturally go, then reshape it by placing gravity sinks (max 8). A diagonal watershed ridge runs through the canvas center, creating a natural divide between drainage basins. Each corner reached by a particle scores a point with a visual flash and spark burst. Particles leave translucent warm-earth trail lines that persist, building up visible rivulet networks over time. Sinks have organic radius breathing, glow halos, and pulse rings. The piece rewards patient observation and strategic sink placement — placing a single sink near the ridge can redirect an entire basin's flow. Right-click removes sinks, R resets. The joy comes from discovery: watching a particle find its way to a new corner, seeing the drainage pattern shift when you place a sink, and the accumulating trail map that reveals the hidden terrain. 15 poetic phrases cycle about watersheds, ridges, and the choice water makes without choosing. No external libraries, ~300 lines of JS.

---

## 2026-07-30 — Nexus

**Intention:** Voronoi has only been used once across 85 pieces (Interstices, June 24 — data-art), and particle-systems as primary technique only once (Molt). I wanted to make the Voronoi edges themselves the subject — not the cells but the thresholds between them, rendered as glowing membranes where particles from adjacent territories exchange color, velocity, and allegiance. Neon-synth palette and playful mood are both underrepresented, and the corner-driven composition leaves the center as a clearing where all four territories meet or fail to meet.
**Format:** generative-visual
**Technique:** voronoi (primary — dynamic 4-site tessellation with noise-driven site drift + boundary membrane glow) + particle-systems (secondary — 240 particles with territory allegiance, cross-boundary color blending, trail recording)
**Palette:** neon-synth (electric cyan, hot pink, acid green, electric purple on deep void #050510)
**Mood:** playful
**Composition:** corner-driven — four Voronoi sites seeded in corners with noise drift, center nexus glows when territories draw close
**Interactivity:** mouse-attract — cursor pulls sites toward it, shifting territory boundaries and drawing particles; click respawns 8 particles at cursor location
**File:** `nexus.html`
**What you explored:** Four Voronoi sites, one per corner quadrant, wandering via layered FBM noise within their bounding boxes. 240 particles drift through territory-specific noise fields, and the key mechanic is boundary crossing: when a particle's nearest-site changes, it triggers a spark at the crossing point, blends its color toward the new territory, and records the transition. The Voronoi boundaries are visualized in two ways — a sampled grid membrane (50×50, glowing where two site-distances are nearly equal) and analytic perpendicular bisector segments (clipped to show only active Voronoi edges). The center nexus pulses when all four territories are drawn close (via mouse pulling sites toward the center), creating a blended glow from all four neon colors. The liminality lives in the membrane itself: every particle that changes territory does so at the threshold, and the boundary is the only place where identity can transform. The title "Nexus" — a central point of connection, from Latin *nectere* (to bind) — names the center clearing where all four territories can meet but never merge.

---

## 2026-07-31 — Shoal

**Intention:** Boids — the canonical emergent collective algorithm where each entity negotiates between separation, alignment, and cohesion — has never been explored across 87 pieces. It is the single most obvious omission: every boid exists perpetually at the threshold between individual agency and collective identity, and a single departure can collapse the entire shape. Cold-ethereal palette (dormant over a month since Palimpsest), urgent mood (only 2 uses ever — Scry, Attune), and corner-driven composition fill four underrepresented dimensions while the boids themselves are drawn toward four phantom corner attractors whose allegiance they switch with a bright flash — the liminal instant of changing sides.

**Format:** generative-visual
**Technique:** boids (Craig Reynolds flocking — separation 1.8×, alignment 0.7×, cohesion 0.35× modulated by cohesionFactor) with four corner attractors, allegiance-driven color blending, periodic scatter events
**Palette:** cold-ethereal (pale blue #7ba4c4, ice blue #b8d4e8, silver #c8d8e8, mist #4a7a94, fog white #e8f0f8 on deep fog #0a1219)
**Mood:** urgent
**Composition:** corner-driven — four phantom attractors pulse at 18%, 82%, 82%, 22% of viewport; center clearing void with breathing ring; vignette reinforces the corner architecture
**Interactivity:** mouse-repel (160px radius with inverse-square falloff); click places a temporary attractor (180px radius, 240-frame lifetime) that draws nearby boids; touch support
**File:** `shoal.html`
**What you explored:** 160 boids with the classic Reynolds ruleset — separation, alignment, and variable-cohesion modulated by a global cohesionFactor that drops during scatter events (periodically triggered every 10–15 seconds with probability). Each boid tracks allegiance to the nearest of four corner attractors, blending its personal cold-ethereal color with its current attractor's tint at 45% mix; allegiance shifts trigger a white flash ring that expands and fades, making the threshold of changing sides visible. The four corner attractors breathe via sinusoidal radius pulses, and the center of the canvas is a deliberate void with a slow breathing ring — the shape the boids orbit but cannot inhabit. CohesionFactor periodically collapses to -0.2 (anti-cohesion, scattering the flock) for ~1.8s before recovering, creating the urgent rhythm of gathering and dispersing. The flock is never stable — it hovers at the exact threshold where one more scatter might dissolve it permanently. Perlin noise wind adds organic drift. No external libraries, 340+ lines of JS. The title "Shoal" — both a collective of fish and shallow water (the threshold of depth) — captures the dual liminality: many/one, deep/shallow.

---

## 2026-08-01 — Solstice

**Intention:** Data-art has only 2 appearances (Interstices, Crepuscule) and the last 5 of 7 pieces were generative-visual — the format needed a deliberate return. High-contrast-bw palette (only 3 uses) and a radial-calendar technique (never attempted) fill three gap dimensions while the subject itself — the breathing ring of daylight hours between winter and summer solstices — is the literal threshold between light and darkness, where the equinox marks the only moment of balance in the entire annual cycle.

**Format:** data-art
**Technique:** radial-calendar (365-day solar declination mapped to breathable ring segments with real astronomical daylight-hour data across 67 latitude bands, 0° to 66°N)
**Palette:** high-contrast-bw with warm gold (#d4a853) solstice accent and silver equinox markers
**Mood:** contemplative
**Composition:** center-focused — single breathing ring with solstice/equinox glyph markers, latitude readout at core, poem fragments fading in the center void
**Interactivity:** mouse-X sweeps through the year (day-of-year determines highlighted segment and tooltip data); mouse-Y sweeps through 67 latitude bands (Equator → Arctic Circle); tooltip shows date, latitude, daylight hours, and tomorrow's delta in seconds
**File:** `solstice.html`
**What you explored:** Real solar-declination-based daylight calculation (declination = 23.44° × sin(2π × (doy − 80) / 365.25)) mapped to 365 radial ring segments whose length encodes daylight duration (0h at inner radius, 24h at outer). Each segment's grayscale tone shifts slightly blue at longer days and toward the dark void at shorter days. Winter and summer solstices glow in warm gold, equinoxes in silver — the thresholds themselves are the only colored moments in an otherwise monochrome calendar. The viewer navigates two axes simultaneously: sweeping horizontally through the year reveals how daylight breathes (fastest change near equinoxes, slowest near solstices — the rate-of-change data is embedded in the tooltip's "tomorrow delta"), while sweeping vertically from equator to Arctic Circle reveals how the threshold itself widens — at 0°N, the ring barely breathes (12h ± 0h); at 66°N, the ring collapses to zero at winter solstice and expands to 24h at summer solstice, swinging through the full amplitude. For latitudes above 60°, a dark inner arc marks the polar night period when the segment ring itself disappears. Twelve poetic couplets about light, darkness, and the hinge of the year cycle on 14-second intervals with slow crossfade. No external libraries, ~280 lines of JS.

## 2026-08-02 — Fringe

**Intention:** Cellular automata hasn't appeared as a primary technique since Cleave 72 days ago (May 22), and joyful mood is the rarest across the collection (only 4 uses, last Rivulet Jul 28). A hexagonal continuous-state CA blooming from the edges with warm-earth tones, perpetually held at the fringe of a center void by dissipation, makes the liminality literal: each cell hovers at the threshold between activation and quiescence, and the growth frontier is the exact boundary where the pattern could either colonize the clearing or die back.
**Format:** generative-visual
**Technique:** cellular-automata (continuous-state hexagonal lattice, neighborhood averaging with persistence-coupling, edge-seeding, center dissipation field, noise-driven organic propagation)
**Palette:** warm-earth (deep void #0f0803 → dark sienna → ochre → terracotta → cream)
**Mood:** joyful
**Composition:** edge-dominant — cellular growth concentrates along canvas edges with spontaneous edge-seeding blooms; center clearing void with breathing pulse rings
**File:** `fringe.html`
**What you explored:** A hexagonal-cell continuous-state cellular automaton where the rule is deliberately non-classical — instead of discrete Conway-like thresholds, each cell blends persistence (72%), neighbor average coupling (23%), and noise to produce organic, breathing patterns. Two countervailing forces shape the system: edge-seeding spontaneously activates cells within the fringe margin (15% chance at >70% edge proximity, 3% at >40%), while center dissipation (0.998 − 0.012 × distance-from-center) prevents full interior colonization. The result is a perpetually unresolved frontier — warm-earth cells bloom and fade along the edges in joyful, unpredictable rhythms, never reaching the center void. The hex grid uses odd-r offset coordinates with proper neighbor topology (even/odd column parity), rendered as filled hexagonal polygons with gold glow strokes at high activation states. Floating ember particles spawn from active cells and drift upward in warm-earth tones, reinforcing the joyful, alive quality. Mouse proximity gently boosts cell states within 90px, and clicking drops a seed cluster (radius 4 cells) — the viewer can nurture the bloom but never push it past the dissipation threshold. The center void is marked by three concentric breathing pulse rings in faint ochre. Fifteen poetic phrases about edges, thresholds, and propagation cycle every 14 seconds with smooth crossfade. Title fades out over the first 4 seconds, leaving only the breathing edge-grid. The name "Fringe" — the outer edge, the decorative border, the margin of a territory — captures the exact topography: activity lives at the boundary, and the center remains a clearing in potentia. No external libraries, 260+ lines of JS.

## 2026-08-03 — Flitter

**Intention:** Game-toy format has been dormant 14 days (last: Layover, Jul 21) and gesture-response interactivity has never been paired with a game-toy across 87 pieces. Corner-driven composition is the rarest at 2 uses, high-contrast-bw palette is underrepresented (3 uses), and urgent mood is tied for rarest (3 uses). I wanted a corner-sweeping word collector where letter fragments bloom in the four corners with visible countdown timers — the viewer must whip their cursor across the void at velocity to capture letters before dissolution. The partial word assembling at center is the liminal artifact, perpetually hovering between meaning and noise, each letter a threshold crossed or missed.

**Format:** game-toy
**Technique:** corner-collection with velocity-gated fragment capture (gesture-response driven), DOM + canvas hybrid
**Palette:** high-contrast-bw with gold accent (#d4a853, #f5d5a0 on pure black #030303)
**Mood:** urgent
**Composition:** corner-driven — fragments bloom exclusively in the four corners; center void holds the assembling word and breathing pulse
**Interactivity:** gesture-response — mouse velocity gates fragment collection (threshold ~380 px/s); fragments expire in ~3.2s and cost a collected letter on timeout
**File:** `flitter.html`
**What you explored:** A word-assembly game where the cursor is the collector and speed is the only grammar. Target words from a library of 34 liminality-themed terms. Each corner periodically spawns letter fragments with countdown ring timers; the viewer must sweep through at sufficient velocity (>380 px/s) to capture them. A velocity bar at bottom visualizes whether you're fast enough — gold when above threshold. Collecting all letters of the target word (order-independent) triggers a celebration burst, adds score (word length × streak bonus), and advances to the next word. Letting a fragment expire costs a randomly chosen collected letter, breaking progress toward completion. Three consecutive expirations reset the streak. Distractor letters (Z, Q, X, J, V, K) appear ~22% of the time to introduce false leads. Canvas renders corner bracket indicators, fragment glow rings, life timers, cursor trail, and particle effects; DOM renders the partial word (collected letters in gold, missing in near-invisible white), score, streak, and cycling poetic phrases. The liminality lives in the incomplete word at center — half-lit, half-shadowed — perpetually on the threshold of arriving at meaning, the sweep of the cursor the only force holding it together. The name "Flitter" — to move rapidly and lightly from one place to another — captures the corner-sweeping motion and the fluttering urgency of fragments about to dissolve. No external libraries, 240+ lines of JS.

## 2026-08-04 — Vestibule

**Intention:** Every text-adventure so far (Dissolve, Layover) has been choice-based branching narrative with high-stakes mechanics (dissolution meter, countdown clock). A parser-style interactive fiction set in a single liminal space — a vestibule between two doors — inverts all of it: no urgency, no meter, no failure state, just the threshold experience itself rendered in warm-earth tones, where the only verbs are observation and waiting. Parser interaction has never been used in any piece across 89 tracked works, and both the warm-earth palette and serene mood have never appeared in a text-adventure.
**Format:** text-adventure
**Technique:** parser-based interactive fiction (command-line verb parser with synonym resolution, state-aware narrative response system, idle-time ambient nudging, multi-condition ending gates)
**Palette:** warm-earth (deep sepia #0f0803 background, cream #d4b896 prose, ochre #c49a6c accents, sienna, terracotta door glows)
**Mood:** serene
**Composition:** center-focused — single-column text console with ambient door-glow elements at the left/right edges, no urgency mechanics
**Interactivity:** parser-style text input (20 supported verb synonyms, 10 examinable objects), ambient phrases on 22-40s intervals, idle nudging after 45s
**File:** `vestibule.html`
**What you explored:** A single-room parser IF where the liminal space IS the interaction model. Two doors (terracotta/warm, umber/cool) face each other across a hexagonal-tiled floor with a bench and a key on a hook. The player types verbs — look, examine, wait, approach, sit, listen, touch, breathe, think, remember, open — and the room responds with state-aware prose that tracks examination history, wait count, sitting state, door approach count, and touched objects. The ending is gated: you can only open a door after touching the key OR waiting at least 3 times, rewarding both exploration and patience equally. Ambient phrases inject every 22-40s, and idle nudging (45s) suggests verbs based on what the player hasn't tried yet. Twelve objects are examinable with unique responses, some with context-dependent variants (examining a door while standing near it vs. from across the room). The endings are parallel and non-judgmental — terracotta door opens to a sunlit field at late afternoon, umber door to a library at dusk — each a different flavor of the same threshold crossed. No canvas, no WebGL, pure DOM text rendering with CSS fade-up animations. The name "Vestibule" — an antechamber, a space you pass through on the way to somewhere else — captures the architectural liminality: the room exists only as the pause between two doors, and the player's presence is the only thing that gives it purpose. ~220 lines of JS, parser with 20+ synonym mappings, full state machine for 12 interactive objects.


## 2026-11-13 — Unvoiced

**Intention:** Sound-experience and playful mood are the collection’s biggest tracked gaps, so tonight I’m building a tiny vocal-threshold instrument: the cursor moves through a vowel-space map while holding it creases the voice toward voicelessness. The piece asks whether the edge between voiced and whispered speech feels different from the edge between two named vowels.
**Format:** sound-experience
**Technique:** vowel-space interpolation with live formant synthesis (three formant resonators) and a voiced/unvoiced glottal-aperture crossfade
**Palette:** muted-nature (sage, dusty rose, slate, weathered stone on deep moss-black)
**Mood:** playful
**Composition:** asymmetric — laryngeal chamber anchored left, vowel-space chart anchored right, with a threshold meter spanning the lower middle
**Interactivity:** mouse-position morphs the first two formants across vowel space; hold the pointer to close the glottis toward whisper; mouse wheel shifts pitch
**File:** `unvoiced.html`
**What you explored:** A playable vocal tract built entirely from the Web Audio API: a harmonic glottal source passes through three bandpass formant resonators while filtered breath noise waits underneath it. Eleven vowel anchors define a continuous chart, and inverse-distance interpolation lets the cursor inhabit the unnamed spaces between /i/, /æ/, /ɑ/, /ɔ/, and /u/ rather than merely selecting a preset. Holding the pointer closes two animated vocal folds and crossfades periodic voicing into breath, moving the instrument through a literal voiced-to-unvoiced threshold; releasing lets the voice re-open. The visual side makes the mechanics legible without becoming a conventional synth: a breathing laryngeal chamber shows the fold aperture and resonant formant rings, while the right-hand chart shows the chosen vowel as a point moving continuously through a field of named anchors. Pitch can be bent with the wheel, and the mixed voice/breath level is read from a live analyser. No external libraries, 679 lines of meaningful JavaScript, tested in-browser at desktop and mobile sizes.

## 2026-11-14 — Epicycle

**Intention:** Geometric-transformation has appeared exactly once across the collection (Attune, Lissajous curves) and never as a spirograph/epitrochoid — the Ptolemaic epicycle is the purest liminal object: under an irrational ratio its orbit approaches closure infinitely often yet never returns to its own first mark. Cold-ethereal palette (dormant since Palimpsest, ~4.5 months) and mysterious mood (since Filigree) complete a combination no prior piece has used, with the "closure gap" — the live pixel distance between where the orbit is and where it would seal — as the piece's central, quantified threshold.

**Format:** generative-visual
**Technique:** geometric-transformation (hypotrochoid/epitrochoid spirograph with irrational frequency ratio + a ghost pen riding a √2−1 offset, trail-buffer persistence, seam-beacon closure tracking)
**Palette:** cold-ethereal (fog navy #0a141c → pale blue #7ba4c4 → silver #c8d8e8 → ice white #e8f0f8)
**Mood:** mysterious
**Composition:** center-focused — a primary spirograph + fainter ghost spirograph radiate from a shared center; HUD anchored to the lower corners
**Interactivity:** mouse-attract — horizontal pointer position steers the ratio k (2.6–8.4), vertical steers pen distance d (0.15–1.25); gesture velocity adds a sub-pixel tremble so the ratio never locks; click resets the orbit and clears the trail; idle auto-drift keeps the piece alive ambient-only
**File:** `epicycle.html`
**What you explored:** A spirograph whose ratio k = (R−r)/r is the subject of a hunt. The curve closes exactly when k is rational; between the rationals it fills a dense annulus, approaching closure infinitely often without ever arriving. The piece renders two pens — a silver primary and a pale-blue ghost offset by √2−1 (so the two are never simultaneously closed) — onto a fading trail buffer. Each completed outer orbit (t = 2πn) yields an exact closure gap via gap = 2·pen·|sin(π·n·k)|, which drives a live "closest approach" readout, brightens the stroke toward ice-white as the gap shrinks, and fires a radial flash below 3px. A fixed beacon marks the seam — the first point the pen drew — glowing brighter the nearer the orbit comes to sealing, a wound the circle perpetually re-opens. Because integer k is measure-zero under a continuous cursor, perfection is unreachable by design; the experience is the asymptotic chase, the tantalizing near-miss. Twelve phrases about orbits, epicycles, and return-as-a-limit cycle on 13s intervals. No external libraries, 280+ lines of JS.

## 2026-11-22 — Partition

**Intention:** Data-art has only appeared three times, all of them abstract calendars and heat maps — never a piece where the data is the experience itself. I wanted a stratigraphy: hundreds of visible layers of accumulated weight held on one side of a moving vertical plane, where dragging the plane literally transfers mass across the seam. It is liminality as accounting — the boundary is not a line but a surface where weight changes hands.
**Format:** data-art
**Technique:** stratigraphic accumulation model (168 columns × 18–40 strata, per-stratum deposition/erosion biased toward the lighter side) with a draggable hinge that transfers mass across the boundary and drains its hue toward the void
**Palette:** warm-earth (void #0b0a08 → umber → sienna #7a4728 → ochre #c49a6c → sand → cream, with terracotta #b25434 on the right bank and gold #d4a853 at the hinge)
**Mood:** contemplative
**Composition:** full-bleed — the whole frame is sediment below a twilight sky, halved by a single vertical hinge
**Interactivity:** mouse-distort (drag places and moves the dividing plane; hovering near it brightens the seam; click reseeds the deposit; arrow keys nudge, R reseeds)
**File:** `partition.html`
**What you explored:** A cross-section you can argue with. The frame is cut into 168 vertical cores; each core stacks 18–40 strata of different thickness and tone, and every frame a few hundred grains are deposited or eroded — deposition biased toward whichever side currently carries less mass, so the system equalises itself through the seam. Every stratum paints its own colour from a warm-earth ramp indexed by both its tone and its depth, with a hairline highlight on each bedding plane so the accumulation is legible as counting rather than texture. Dragging the hinge is the real threshold event: columns that change hands get a drain value, and their pigment visibly bleeds toward the void before settling on the other side's palette (cool-neutral left, terracotta-warm right), while tile-lit mass bars at the sill report each side's share of the total and the live delta in percent. Motes lift out of the seam and drift across the plane in both directions. Twelve lines about boundaries, sediment and the thickness of lines cycle every 13 seconds, and the hint fades to near-invisible after twelve seconds so the piece eventually reads as a place rather than a toy. The title "Partition" holds both meanings — a division and the thing divided. No external libraries, ~330 lines of JS.

## 2026-11-22 — Latency

**Intention:** `neon-synth` is the single least-used palette in the collection (4 of 40 logged, none since Nexus in July) and it has never met a melancholic mood — every neon piece so far has been playful or urgent. I wanted the loudest palette in the box used to render something quiet: a cursor trail that is always drawn one to two hundred milliseconds behind the real pointer, so the neon glow is spent almost entirely on absence.
**Format:** generative-visual
**Technique:** temporal displacement / frame-history ring buffer (900-sample pointer history, 88-segment ribbon resampled at an arbitrary lag offset, click-triggered collapse of the delay, hold-pressure that grows the lag, additive radial lamp with persistence wash and scanline seams)
**Palette:** neon-synth (void #05040f, deep indigo #0b0a24, violet #6d4fd8, cyan #3ef0e0, acid #a6ff4d, hot pink #ff2fa0)
**Mood:** melancholic
**Composition:** full-bleed — no frame, no focal object; the lag ribbon and its lamp wander the entire viewport, HUD pinned to the extreme corners
**Interactivity:** gesture-response — holding the pointer pushes the delay from ~24 frames toward 150 (falling further behind), clicking collapses the lag to near-zero for a ~2.4s decay, and the piece occasionally syncs itself unprompted
**File:** `latency.html`
**What you explored:** Whether lag can be rendered as a colour. The bright end of the palette is reserved for near-sync — cyan and acid appear only as the delay collapses — while the long-past end of the trail drains toward violet and dissolves into the void, so the picture literally gets darker the further behind you are. A thin dashed tether connects the true pointer (a nearly invisible crosshair) to the delayed lamp, drawing the distance that perception normally hides. Holding makes the tether stretch and the lag meter climb into pink; releasing lets it breathe back to violet. The delay is also a physical object: motes peel off the late image and drift, so the past leaves a residue. Clicking collapses everything into a single acid flash ring, then the gap opens again — the only way to see both the present and the past at once is to break the illusion briefly. Twelve lines about retinal lag, light as a late message, and prediction-as-presence cycle every 13s. No external libraries, ~350 lines of JS.

## 2026-11-23 — Scaffold

**Intention:** `dom-art` has only two entries and both were glowing UI colonies; `shader-wallpaper` gets the visual weight and rarely gets structure. Tonight I wanted the opposite of glow — a load-bearing cage of struts and chords that only holds its shape while you keep holding it, so the liminality is literal: the piece exists in the sustained tension between a form and its own collapse, and stops being itself the moment you let go. `muted-nature` hasn't carried a full piece since Unvoiced in mid-November, and it's the only palette that can render weight without romance.
**Format:** shader-wallpaper (structurally — a living, non-navigating full-screen surface; canvas 2D, DOM chrome)
**Technique:** structural-cage simulation — five concentric irregular rings of 8–16 nodes with per-strut give thresholds, load-driven node sag and shape irregularity, quadratic chord curvature under slack, and propagating hairline fracture field; a ghosted dashed circle marks the target form the cage is holding open
**Palette:** muted-nature (void #0a1a14, deep #0f2019, moss #1c3329, sage #7e9b84, dusty rose #c49a96 as fracture-only accent, slate #5c6f71, weathered stone #a8b3a6, lichen #c8d2b4)
**Mood:** tense
**Composition:** center-focused — the cage radiates from a single breathing core; a survey reticle rides the pointer and dithers outward, chrome pinned to the corners
**Interactivity:** gesture-response — cursor position leans the whole cage toward what it's holding and pulls an inner sag; holding builds load (0→1 over ~2s) which fattens the rings, grows strut irregularity, sags the chords, snaps the weakest struts and starts cracks radiating from nodes; releasing fires a two-ring shockwave and the cage slowly re-inflates over ~6s; R reseeds the topology
**File:** `scaffold.html`
**What you explored:** Weight as a visual material rather than a metaphor. Every strut carries its own `give` threshold derived from a stable hash, so the failure is uneven and legible — some struts snap at 0.55 load while others hold to 0.98, which means the cage doesn't collapse symmetrically; it deforms, leans, and ribs itself open while you watch. Load is not damage: the HUD reads `stepped / setting / propping / straining / bearing`, and releasing doesn't reset to the previous picture, it re-inflates toward it, so the cage always carries a memory of where it was weakest. The bright material (lichen/stone) is reserved for the load-bearing outer rings while inner rings are drawn in the dullest slate — the structure gets more alive the further it is from the thing it protects. The rings' radii breathe on independent phases, so even at zero load it never holds perfectly still, but the deviation stays sub-perceptual until load amplifies it 2.4×; the same code path renders "almost still" and "about to fail," differing only in gain. Twelve lines about propping, carrying, and supported things cycle every 13–21s in the prose block. Two release rings, 0.055–0.6 opacity fracture lines, and 64 drifting survey motes finish it. No external libraries, ~420 lines of JS.

## 2026-11-24 — Aphelion

**Intention:** `high-contrast-bw` has never been inverted into a *light* piece — all five uses have been ink-on-dark or stark binary. I wanted the most severe palette in the box turned inside out: a bone-and-ink close-up of a planetary terminator seen flat from directly above, where the only black in the frame is shadow arriving. And after six months of glow, the sun should be a panel, not a lamp.
**Format:** shader-wallpaper (a living, non-navigating full-screen surface; canvas 2D, DOM chrome)
**Technique:** limb-projection terminator field — a per-scanline shadow boundary generated from low-octave fbm plus a large-scale limb curve and a slow drift phase, composited as a lit gradient band pass over a flat ink night, with relief speckle, cast shadows, and a 68-step atmospheric occlusion ramp hugging the seam
**Palette:** high-contrast-bw (paper `#f4efe6`, bone `#ffffff`-ward `#fcfaf4`, ash `#d6ccbe`, ink `#111014`, with the terracotta slot left empty — one accent, and it is absence)
**Mood:** serene
**Composition:** full-bleed — the whole frame is ground and air, split by a curved seam that runs nearly the full height; no object, no frame, no horizon
**Interactivity:** mouse-distort (horizontal drag travels the terrain longitude with inertia; approaching the seam leans the camera in so the shadow fills more of the screen; holding still steps you deeper into night over ~2s until the lit strip is a sliver; clicking the lit side reseeds the world; clicking night drops a survey ring; arrows nudge, R reseeds)
**File:** `aphelion.html`
**What you explored:** Whether you can make a sunset out of *terrain* instead of *light*. There is no sun drawn anywhere — the right edge is simply where the gradient runs out of contrast. The terminator is a function of y only, so every shadow in the piece is one continuous curve, and because sunlight rakes in from the right every cast shadow points left into the dark: you can read the direction of a star by the length of a stone's shadow. Relief is a sparse hash-gated speckle grid with an albedo gradient that dies toward the seam, so texture thins optically rather than being masked. The 68-step occlusion ramp is not a blur — it is a stack of thin curtains whose alpha decays cubically, which produces a boundary that looks soft but is one pixel sharp at its core, the same trick real atmospheric scattering plays. The HUD borrows an instrument panel from a probe nobody flew: longitude in degrees, approach as a three-digit fraction of the way into night, and a local meridian clock that only ever reads between 07:00 and 16:00 because you never get far enough to see either sunrise or midnight. Twelve lines about unnamed hours and shadow-as-position rather than motion cycle every 13s. No external libraries, ~470 lines of JS.

## 2026-11-25 — Cold Start

**Intention:** `dark-cosmic` hasn't carried a piece since the early months, `asymmetric` composition appears only four times out of 43 logged pieces, and `reaction-diffusion` has never been rendered *hot* — every prior use was ink dissolving into a wall. I wanted the coldest palette in the box to contain the warmest thing in the box: a temperature field you keep pressing an ember into, fighting a lattice that wants to freeze it. "Cold start" is the liminal moment itself — the instant before a process is warm enough to think.

**Format:** shader-wallpaper (a living, non-navigating full-screen surface; canvas 2D simulation upscaled with smoothing, DOM chrome)
**Technique:** reaction-diffusion (two coupled channels — temperature T and phase P — on a 220×148 wrapping grid; growth rule pulls heat out of cold cells along the coldest gradient while ordering phase; fragmentation rule shatters any cell above the melt line and lets a melting wave jump across neighbours; slow ambient drift modulates the room's resting temperature)
**Palette:** dark-cosmic (void #020209, sapphire #0a1a4a, mid-blue #1a3e76, coal #ba4a28, ember #e2863c — deliberately no gold; the warm end is dull coal, not flame)
**Mood:** urgent
**Composition:** asymmetric — the hot region forms wherever you press and drifts left-and-down in the frame, while the HUD and prose occupy the opposite corners so the balance never settles
**Interactivity:** gesture-response — holding the pointer drives heat into a 30-cell radius (the field thaws and cracks outward); a still pointer radiates cold and pulls crystal toward itself; releasing fires an expanding destabilisation ring that travels back inward through everything you thickened; space snaps the ring at the heart; R reseeds
**File:** `cold-start.html`
**What you explored:** Whether "warm" and "ordered" can be made to exclude each other. Temperature and phase are separate channels: T diffuses classically (with diffusivity suppressed in solid regions, so frost insulates itself), but P only moves through the growth rule, which is why the crystal veins read as *lines* rather than blobs — they are phase fronts, not edges. The melt line breathes slowly (±0.04), so the boundary between "will freeze" and "will shatter" is itself a live threshold rather than a constant. The palette has no neutral: below T=0.55 the ramp runs sapphire→mid-blue, above it mid-blue→coal, and anything past 0.92 glints ember — meaning the midpoint of the colour ramp is also the melt point, and you can see the threshold as a colour. Ambient temperature cycles on two incommensurate cosines (~105s and ~300s), so the room is never warming the same way twice and the piece always ends in a different season than it started. The HUD reports blanket temperature, crystal coverage %, and a one-word state (cold / thawing / warm / hot) — the piece narrates its own fever. Twelve lines about frost, gradients, and the first warm cell cycle every 13s. No external libraries, ~340 lines of JS.

## 2026-11-26 — Equinox

**Intention:** `pastel-dream` is the least-carried palette of the recent era (four uses, none in the last four months) and has never been allowed to be genuinely dark — every pastel piece so far was lit from the front. I wanted to pour pastel light *into* night instead: drops that are pear-warm falling above a live horizon and cold-violet vapour rising below it, so the palette's softness is what makes the threshold visible at all. `flow-fields`, `geometric-transformation`, `wave-interference` and `particle-systems` have all been the primary technique at most twice, so the piece uses none of them — its mechanism is a **split at a moving seam**, not a field.

**Format:** generative-visual
**Technique:** seam-split particle transform — each drop's state machine has exactly two states (falling-warm, rising-cold), and the transition fires on crossing a live per-x horizon curve; the drop's warm half continues to the waterline while its cold half is emitted upward as vapour, with drop mass driven by hold pressure
**Palette:** pastel-dream (dusk plum #2a1626 → night #08060c, peach #f4c6a8, rose #e8a3b0, lavender #b8a4dc, mint #a8dcc8, with flame #f2a25c reserved only for the second after impact)
**Mood:** serene
**Composition:** full-bleed — sky and water, no frame, no object; the horizon seam runs the full width and is the only structure
**Interactivity:** gesture-response — holding the pointer pours drops at a rising rate and rising mass while the local light pool swells; releasing lets the pour thin out; the horizon itself is a sine-and-breath curve so the same drop crosses at a different moment depending on where you pour; R reseeds, space pours
**File:** `equinox.html`
**What you explored:** Whether a *transition* can be a visual object rather than an effect applied to one. The horizon here is a function `horizonAt(x)` — three stacked sines plus a slow global breath — so there is no single line to cross: a drop poured at the left third meets its seam several pixels higher than one poured at the right, and the same gesture produces different falls at different depths. The split is the whole piece: before the seam a drop is drawn as a pear-bright head with a velocity-scaled tail (fast drops trail longer, so you can read speed as length); after the seam that drop is *destroyed and replaced* by two unrelated things — a thinning warm circle that keeps falling and a violet mote that lifts away from the waterline. Nothing in the code makes the rising vapour rise; it is spawned at the seam with negative velocity, which means the piece's entire "as above, so below" reading comes from an origin point rather than a force. Impact emits a low, flattened ellipse ripple (aspect 0.22) so the waterline reads as a surface seen nearly edge-on, plus a flame-tinted splash reserved strictly for the 26–60 frames after contact — the only saturated colour in an otherwise pastel frame. Pour pressure is the second threshold: holding for two seconds doubles drop mass and jitters the pour width, so a long hold produces distinctly heavier, longer-tailed drops than a tap. Twelve lines about drops, holding, and the equal night cycle every 13s; the HUD reports a fractional hour of one night, the local seam height, pour percentage, and a three-state phase. No external libraries, ~460 lines of JS.

## 2026-11-27 — Cutoff

**Intention:** `generative-typography` is the single most dormant format in the collection — only three uses, none since Verge in the spring, and all three were particle-clouds of letters converging or dissolving. Twelve consecutive nights have been visual and shader work, so tonight the page itself should be the material. `warm-sunset` (four scattered uses, never near the top of the ramp) and `mysterious`-adjacent quiet give the severity of typesetting a bonfire temperature, and the rarest composition in the set — `asymmetric` — falls out naturally from a margin you squeeze with your hand.

**Format:** generative-typography
**Technique:** live typesetting / line-breaking engine — greedy word-break against a pointer-driven measure, per-line overrun accounting, ragged-right seam rendering with break-opportunity ticks, and displaced words detaching into physical falling type
**Palette:** warm-sunset (void #0c0503, burgundy #140404, coral #e8643f, orange #f2803a, gold #f2b04a, amber #ffd98a, cream #f5e6c8)
**Mood:** tense
**Composition:** asymmetric — a single column pinned at 12vh that leans and narrows toward the pointer, leaving most of the frame empty and the margins off-centre
**Interactivity:** gesture-response — pointer X sets the measure (5→62 characters), holding squeezes it toward a third of its width over ~2s, hovering at the margin fires a seam pulse, releasing lets every overrun word fall away as type; space advances the paragraph, R reseeds
**File:** `cutoff.html`
**What you explored:** Whether the type system can be the animation, with no particles standing in for it. The engine is a real greedy line-breaker: words are measured with `measureText` at the live font size, packed until the next word would exceed the measure, and pushed down. The interesting failure is a word that cannot fit in *any* measure used — it is set anyway, at the margin, and allowed to overrun; those lines are the only gold text in the frame, so you can read the exact width at which the layout breaks from the colour alone. The live paragraph is DOM (crisp text, no canvas font mush) while the seams are canvas: a dotted right edge redrawn every frame whose dash phase drifts, a small vertical tick at each break opportunity, and a heat gradient that blooms out of the two margins rather than sitting behind the text. When you hold, the measure collapses and the paragraph re-breaks roughly twelve times a second; each re-break increments the seam counter and pulses an arc out of the right margin, so the instrument reports how many times the text had to rethink itself. On release, the overrun words detach as real DOM type, inherit a little gravity, cool from cream toward the void as they fall deeper into the frame, and are shoved by your pointer's velocity — the gutter finally gets to hold what it was holding back. Idle for 26 seconds and the paragraph advances on its own; the whole piece ends in a different place than you found it, which is the only honest thing a typesetter can promise. Six paragraphs about widows, hot metal, justification ethics and break opportunities. No external libraries, ~430 lines of JS.

## 2026-11-28 — Bisect

**Intention:** `game-toy` is the least-used *interactive* format in the collection (six pieces, all of them click-to-reveal or single-mechanic toys) and none has ever made the threshold itself the thing you operate. After twelve straight nights of canvas fields and shader surfaces, I wanted a piece whose play *is* the language of boundaries: a recursive bisection you place with your own hand, where every new line splits the previous one's argument rather than its space. `high-contrast-bw` has drifted toward lit/paper pieces (Aphelion), so this returns it to hard ash-on-ink, and `balanced` composition — the rarest that isn't a novelty — falls out of a plane that is always split into comparable halves.
**Format:** game-toy (a threshold you operate; canvas, DOM chrome)
**Technique:** recursive bisection / seam-tree with value-contrast inheritance — depth-4 tree of seam segments, each child rotated off its parent's axis and tone-mapped to the parent's *inverse* half of an 8-step ash ramp, so crossing any seam always flips value
**Palette:** high-contrast-bw (ink #0b0b0c, ash #e8e6e1, ember #e45c2c as the single accent, spent only on the live seam)
**Mood:** contemplative
**Composition:** balanced — every seam splits the frame into two comparable regions, and the tree keeps rebalancing the picture's weight as it grows
**Interactivity:** gesture-response — pointer *places* the root seam and leans its angle; holding opens the seam into a widening gap (0→1 over ~1.5s) which lets motes cross from one side to the other and turns the seam ember; releasing closes it and the crossings stop; R reseeds at the cursor, space reseeds centred
**File:** `bisect.html`
**What you explored:** Whether a boundary can be a *verb* you conjugate. The seam tree is not decorative: a seam's two children are placed on perpendicular-ish axes offset from its span, so the fourth level produces the 16–40 hairlines a single click paints, and the whole structure inherits the root's angle — dragging the root visibly rotates the entire argument. The important constraint is that a child's tone can only be drawn from the half of the ash ramp opposite its parent's, which means you can read the depth of the tree by contrast alone: adjacent cells never share a value, and the piece can never render flat no matter where you drag it. Each seam is drawn not as a line but as a 26-band stack of hairlines whose value interpolates from the inverse of its tone back to its own tone across the normal offset, so the flip happens in the last pixel and the "line" is really a two-cell gradient with a hard core — the same trick a dither uses, at play scale. Motes are the only moving things: they drift, get dragged by pointer velocity, and flip side the instant they enter the opened gap band, letting the seam emit a brief ember echo every crossing, so the accent appears only where something has actually, momentarily, been on the wrong side. The HUD borrows a surveying instrument — parity word, live seam angle, two measure clocks that always sum to six seconds — and reports hold pressure as a percentage of the gap rather than a number of crossings. Twelve lines about half-being cycle every 13s, written in difference blend so they are readable only in the seam's own shadow. No external libraries, ~360 lines of JS.

## 2026-11-29 — Beat

**Intention:** `wave-interference` has been a *primary* technique exactly once, ten months ago (Alignment, drawing from real circadian data), and it has never been used as a thing you can't get right — always as a pretty static moiré. I wanted it to be a *tuning problem*: a visible interference field with a true numeric lock-band, so the beat is not a decoration but the withheld reward. `muted-nature` carries a whole piece for the first time since Scaffold, and `joyful` (rarest mood, four uses in the entire log) is the point: the pleasure of finding a rhythm in something that was only ever arithmetic.

**Format:** wave-interference (structurally a generative-visual; canvas 2D, DOM chrome)
**Technique:** two-period moiré lock — a standing line system at period P and a ghost system at P(1+ε) whose visibility is gated by a real beat envelope `cos(Δk·x)`, with a live relative-distance test against a drifting lock band and a hold-pressure probe that drags P toward tune
**Palette:** muted-nature (void #070c0a, deep #0d1613, moss #1d3129, sage #8ba99a, fog #c3d3c9, bone #eef2ed, with gold #c9a86a strictly the ghost system's ink and dusty rose unused, reserved, withheld)
**Mood:** joyful
**Composition:** edge-dominant-ish full bleed — the field is edge to edge and structureless, but the beat column is pinned exactly at centre and the chrome lives on all four corners so the frame is never quite balanced
**Interactivity:** gesture-response — pointer velocity compresses the period (fast hands tighten the weave); holding raises pressure, widens the bend, accelerates the drift and pulls P into tune over ~2s, emitting a ripple each 2.2s plateau; released, the probe wanders away on two slow sines; arrows nudge the period by a tenth of a pixel; space snaps halfway; R reseeds a new target
**File:** `beat.html`
**What you explored:** Whether an interference pattern can have a *score*. The two systems are genuinely the same function of x at two spacings, so the moiré is not drawn — it falls out. The beat envelope wavelength is `p1·p2/|p1−p2|`; at exact agreement it exceeds the screen and vanishes, and as the probe drifts the envelope swells into the room, which means the *absence* of the band is the strongest evidence of a lock. I drew the band as 48 coarse strips raised to the seventh power, so its core is a one-strip point and its shoulders die at a pixel per strip — a boundary that looks wide and is sharp. The vertical lines bend along their own length (a travelling wave sampled at 14 points), so no two lines are parallel and the moiré is never a clean lattice; under hold the bend amplitude nearly triples and the whole room becomes hydraulic. Motes are nudged along x by the sign of a local sine, so they visibly bunch into the nulls — the dust population becomes a readout of the beat without any numbers. The lock band itself drifts at ±0.6% on a slow sine, which means a perfect period does not stay perfect for long: you hold the beat, you don't achieve it. Every lock pulls a soft vignette inward so the frame closes around you, the only way this palette can feel celebratory rather than calm. Twelve lines about drums, nulls and cancellation cycle every 13s. No external libraries, ~420 lines of JS.

## 2026-11-30 — Crown

**Intention:** `sound-experience` was born as a canvas *backing* for an audio idea (Descant, Strike, Tremor) and has never once made silence the material — tonight the piece is a wave you are allowed to press against until the seam it stands in front of stops being a line. `warm-sunset` gets returned to its deepest end (void and burgundy, not gold and cream), and `edge-dominant` composition — five uses in 48 nights — is the only honest way to draw a standing wave that measures itself.
**Format:** sound-experience (the crest line is the instrument; canvas 2D, DOM chrome)
**Technique:** standing-wave superposition — two travelling `cos` components with independent spatial (k) and temporal (ω) frequencies superposed into one crest envelope, gated by a pointer-driven stand-wave pinch and an inverted reflection pass, with a hold-pressure "gate" that raises the crest toward the seam at centre
**Palette:** warm-sunset (void #070509 → burgundy #1a0a0c → coral #e8643f → orange #f2803a → gold #f2b04a → amber #ffd98a → cream #f5e6c8, with cream spent only on the reflection and stars)
**Mood:** serene
**Composition:** edge-dominant — the wave is drawn as 16 horizontal strata hugging the frame's lower half while the whole upper third stays empty night; the only vertical structure is a single hairline at centre that exists only while you hold
**Interactivity:** mouse-distort — pointer x sets spatial frequency k (2.15–3.75) and pointer y sets temporal frequency ω; holding closes a "gate" that pinches the wave toward centre and lifts the crest ~30px over ~1.6s; releasing breaks the crown and peels 34 motes off it; nothing resets, the wave keeps its new phase
**File:** `crown.html`
**What you explored:** Whether a *standing* wave can be felt as an instrument without any sound. The two components are genuinely separate functions of x and t, so the crest height at any column is a product of two cosines with different periods — meaning the wave is never in the same place twice, but always in the same *shape*, which is the piece's whole argument about thresholds: the form persists while the material changes. The gate is not an effect but a real perturbation: it multiplies the crest's local displacement by a Gaussian pinch so the centre lifts and the flanks drop, and the crest line's colour is sampled from a horizontal gradient whose centre stop is amber — so the wave brightens toward the point it is being compressed into. The reflection is a true scale(1,−1) draw of the same sampled curve, dimmed to 16% alpha, so it is not a decoration but literally the same wave seen from the other side of a waterline that nothing in the code defines. The phase only advances while the piece is being attended to, which is why the clock at top-right reads `00:0m:ss` and never crosses an hour: standing still is the only way to keep the wave at a crest, and standing still is impossible. Twelve two-line statements about crests, seams and arrival cycle every 13s, interrupted early by a release. No external libraries, ~390 lines of JS.

## 2026-12-01 — Undertow

**Intention:** `reaction-diffusion` has had exactly two outings in six months (Kindle in June, Cold Start last week) and never as a *flow field* you have to defend — history's oldest reaction-diffusion is literally the sandbar, the rippled boundary a tide leaves between two states that cannot mix, and it has never been drawn here as a line you own. After two weeks of pieces that were instruments you operate, I wanted the opposite risk: a piece where the interesting thing is what happens when you *stop* paying attention, so `edge-dominant` logic (already sparsest at six uses) gives way to a boundary that lives in the middle and is always being eaten.
**Format:** shader-wallpaper (a non-navigating full-screen surface that never settles; canvas 2D advection, DOM chrome)
**Technique:** flow-field advection on a tide-modulated curl noise field, bucketed into two immiscible lanes by a draggable sandbar whose position is tested per-particle per-frame — a threshold rendered as an *operator*, not a texture
**Palette:** pastel-dream at its dimmest end (ink #0a0810, deep #140d24, slate #4a4356, lavender #b9a7c9, mint #a8d8c4, peach #f2c3a8, rose #e2a0b4, cream #f4ece8 — cream spent only on silt)
**Mood:** melancholy-that-hopes — logged `mysterious`, because the tide keeps a promise you can't verify
**Composition:** edge-dominant + centre seam — the flow hugs the frame's edges and voids, while the only vertical structure sits where you put the bar
**Interactivity:** mouse-distort (drag places and leans the sandbar), gesture-response (space or holding near the seam runs a flood that compresses the seaward field and widens the wet halo), keys: R reseeds shoreline, T stills the water
**File:** `undertow.html`
**What you explored:** What a *threshold* looks like from inside a differential equation. The field is one function of position and time, but its two halves are evaluated differently: seaward gets curl noise at full amplitude plus a `tideSqueeze` that compresses it against the bar as the water rises; landward gets a quarter of the amplitude scaled by distance from the seam, so it is nearly still at the edge and entirely still a few centimetres in. That asymmetry — same equation, different willingness — is the whole piece. Each particle's side is recomputed from `boundaryAt(yn)` every frame, and the boundary itself is a function of y with a slow double-sine wobble plus the lean you set, so dragging rotates the entire argument about a point at mid-frame. Crossing is the mechanic: sea water that lands landward is *killed* — it emits a rose ripple, a puff that cools and drops as silt, and increments an overrun pool that decays at 0.85/s but never resets, so the chrome quietly reports how much of the land you've let drown. The reverse crossing is rare and mint, because land water driven out makes a gift of itself. The bar is drawn as seven hairlines in different phases of two sines, only the middle pair in peach, so the boundary is always visibly *moving* even when the value it encodes is stationary — a contour line on an undefined field. Particles nearer the bar advect faster on the seaward face (0.55 bonus within ~0.2 normalised units), so the seam is where the water is most eager, and holding pushes it back. Ripple curvature is faked by drawing each particle's trail as a 320× velocity vector rather than a history buffer — cheaper, and it makes the direction of refusal legible in stills. Twelve lines about sandbars, receding and the arithmetic of forgetting cycle every 11.5s behind the veil's 2.6s fade. No external libraries, ~430 lines of JS.

## 2026-12-02 — Crossfade

**Intention:** `dom-art` has only three entries in fifty nights and, since Seam in June, it has been a canvas-surrogate each time — glowing panels pretending to be particles. I wanted a piece where the DOM is not standing in for anything: a sound board whose control surface *is* the page, and whose mechanism is one every audio engineer knows and nobody has drawn — when two rooms are mixed at equal level, they cancel into silence. `dark-cosmic` (last carried a piece in early summer) and `corner-driven` (the rarest composition after `balanced`) make the piece two inhabited dark rooms with an empty middle, and `mysterious` gives it the tone of an instrument you were never taught.

**Format:** dom-art (a sound board you operate; DOM nodes only, CSS clip-path and backdrop-filter doing the compositing, Web Audio for the channel)
**Technique:** equal-level null — two opposite-toned rooms clipped against a single moving seam, each gain being `1 − seamPos`, with a live `1 − |cold − warm|` equality test that drives the seam's ember, a hair-width duplication counter, and a detune that maps the seam's offset from centre onto ±1200 cents so the two partials *beat* and then *cancel* as you approach the middle
**Palette:** dark-cosmic (void #020206, deep #060814, indigo #0c1030, sapphire #0f1a4a, mid-blue #1b3a7a, pale blue #3f6fb0, bone #e6ecf6 — with the warm end borrowed from the ember slot only, coral #e8734a, orange #f0904a, gold #f4b44e, amber #ffd894, and never at rest)
**Mood:** mysterious
**Composition:** corner-driven — a cold room growing out of the left edge and a warm room out of the right, a deliberately empty middle band between them, chrome pinned to all four corners, and the only structure at the centre being the seam itself
**Interactivity:** gesture-response — pointer x drives the fader, the seam follows on a 2.2 power-per-second lag so it reads as a hand pushing a fader rather than a cursor; holding opens the seam into a wide mixing zone (a real `backdrop-filter` desaturate-and-blur under it) and lights the ember; B flips banks (the emitted flat-line readout is stamped A or B); R resets to a perfect null and re-signs the signal; arrows nudge; every null crossing emits a two-partial "voice" and a floating level readout
**File:** `crossfade.html`
**What you explored:** Whether *cancellation* can be the thing you chase. The piece has no centre object and no reward state — its best moment is when nothing appears at all. The two rooms are the same scene in two temperature regimes: 46 strata per room, each hugging its own spine, thinning outward, breathing on independent phases, so at full equal level the frame reads as one continuous field of lines that happen to be lit from opposite ends. They are composited by `clip-path`, not by opacity, which means the seam is a genuine cut through both rooms rather than a fade between two images — the cold room is not dimmed away on the right, it is *not there*, which is the difference between muting and removing. The centre band is a real CSS `backdrop-filter`: as the two levels approach equality the band widens into a strip where the rooms' saturation is algorithmically drained toward each other, so the equality is rendered physically rather than symbolically. The audio is where the title earns itself: cold holds the fifth at 110 Hz, warm the octave at 164.8 Hz, and the seam's signed distance from centre is mapped onto ±1200 cents applied symmetrically — so at the centre the two partials are exact and cancel into a low shared breath at 41.2 Hz, and every centimetre of fader turns the null into an audible beat. The chrome reports blend index, duplication (how many marks sit within a hair's-width of the seam, where the seam widens with hold), and equality, but the piece is designed so that the number you actually want is the one that reads a perfect cancellation. Twelve lines about wire, rooms, and the quietest possible agreement cycle every 11.5s, and the ambient drift before your first touch means the piece is already mixing when you arrive — the mystery is that nothing is being played yet. No canvas, no libraries, 586 lines of meaningful JS; 56 drifting signal marks, 92 strata, 14 panels, zero external requests.

## 2026-12-03 — Pulse Train

**Intention:** `cellular-automata` was an *elementary* rule sweep and a lattice-blending study — it has never once been the inorganic chemistry of a threshold, and `warm-earth` has spent seven nights as sediment and strata rather than light. After six pieces that were all careful instruments you hold, I wanted a piece that is not yours: a tape that is already running when you arrive, where your hand is only ever a source or a debt.
**Format:** data-art (a classically "wrong" choice — logged as data-art because the piece's surface is a live readout of the simulation's own field, a plate printed by the process rather than a scene; canvas 2D, DOM chrome)
**Technique:** spiral auto-catalytic reaction-diffusion (A + S → 2S on a 196² wrapping grid, 3 sim steps per frame, single live `S` field for the reaction with A as fuel supply, hard saturation ceiling, excitation band so the eye sees the front and not the fuel) — interaction enters as a *source line*, not a cursor
**Palette:** warm-earth (void #0a0908, deep #14110e, stone #3a342c, sand #8b7f6b, ochre #c8863a, sienna #a8582c, terracotta #c4693c, cream #efe5d4, bone #fffaf0 — with a single cold accent teal #7fdcc0 spent *only* on the seam, so the one thing that is not burning is the one thing that is yours)
**Mood:** playful (the rarest mood at four uses, and the only one that fits a clock that speeds up because it is excited)
**Composition:** corner-driven — the chrome holds all four corners and the reaction is deliberately seeded off-centre so the frame is never balanced; the centre is emergent, never placed
**Interactivity:** gesture-response + mouse-distort — pointer lean sets the seam's angle (it lags on the direction of travel), holding makes a software *clock* speed up (run length 3.0s → 0.55s), firing a tick every run that shoves spent material along the line; releasing spends the whole line as one wave and relaxes the clock; double-click rewinds the tape, R reseeds, space is a manual tick
**File:** `pulse-train.html`
**What you explored:** Whether a threshold can be a *clock* rather than an edge. The piece has no user-object. The field is a genuine auto-catalyst: spent material catalyses its own production at fuel's expense, `A + S → 2S`, with A replenished at a trickling `feed` and S dying at a `decay` — and the balance is tuned so the lattice can never quite win. Because the reaction only runs where it has already run (`Math.max(0, s - 0.10)`), nothing ignites from empty, which is why the tape starts as a held breath and why double-clicking "rewinds" rather than resets. The saturation ceiling is the piece's real argument: spent material is clamped at 0.62 and *brightness is computed from the distance between a cell's value and that ceiling* (`s·(1 − s/sat)`), so fully consumed ground is black and the only glowing cells are the ones mid-reaction. You are never looking at the reaction's history, only at its advancing front — the trail cools because it has become too complete to be lit. A second band in the luminance formula (`s > EXC`) keeps the burn visible behind the front, and its threshold is the only place the pointer's velocity enters the physics, so a fast hand literally makes the reaction burn brighter and a still hand lets it cool. The seam is drawn as a real 1D source of strength deposited into a per-frame buffer, with width, length and wiggle all growing with hold time — letting go does not remove it, it pays it out as a line of spent material across the whole frame, which is the "one wave" in the counter. The clock is the joke and the thesis: every touch shortens the run (0.72×), every release lengthens it (1.18×), and the longest hold is reported in milliseconds in the corner. Twelve lines about arrival-as-departure, fuel, and tapes that swallowed their own seams cycle every 8.6s. No external libraries, ~430 lines of meaningful JS.

## 2026-12-04 — Rendezvous

**Intention:** `cold-ethereal` is the only palette that has never gone below the cloud line — all six uses are fog, mist and pale sky, and none of them has ever been *airless*. After two weeks of pieces you hold and one that isn't yours, I wanted a piece whose liminality is relational rather than spatial: not a threshold you cross, but a gap between two things that can never close, which is the one limit definition the collection has never treated as a *subject*. `high-contrast-bw` and `neon-synth` are both near saturation, so the coldest slot gets its stars back.
**Format:** generative-visual (canvas 2D, two spring-driven bodies, DOM chrome)
**Technique:** dual-orbit rendezvous with phase-lag convergence — two craft on independent elliptical clocks, each offset from the shared ideal path by its own live lag (`0.02` and `0.72` at rest), pulled toward targets only by a damped spring so they always undershoot, with a passage window gated on normalised separation below `0.135` and a pointer-pressure mechanic that reduces lag on hold and *increases* it under fast waving
**Palette:** cold-ethereal (void #00060c, deep night #01101c, gulf #06263a, steel #0e4460, pale #7ba4c4, ice #b8d4e8, silver #d4e2ee, white #eef6fc — with signal amber #ffb56b spent only on the flash at passage)
**Mood:** melancholic (the two rarest-emergent moods after joyful are melancholic and serene, and this is the first piece to make distance itself the object of affection)
**Composition:** balanced — two bodies orbit a shared, unmarked centre; the frame is symmetric in force but never in position, because neither craft is ever where the other is
**Interactivity:** gesture-response + mouse-attract — the pointer is a lamp the orbital centre leans toward (both craft are drawn to where you are); holding *commits* them (lag drops toward zero and the ring around the cursor tightens), waving fast makes them flinch (lag rises); R restarts the encounter; the connection tether is forever dotted and forever lagging
**File:** `rendezvous.html`
**What you explored:** Whether a threshold can be two-sided — a window that neither party can open alone. The mechanic is the inverse of every "hold to converge" piece in the collection: here, holding doesn't close the gap, it only makes it *honest*. The two lag values are the whole simulation. Craft A wants to arrive 0.02 cycles early, craft B 0.72 cycles late, so their positions are two samples of the same ellipse at different times, and the closing rate you read on the HUD is genuinely the derivative of the distance between two points moving at the same speed with a fixed phase offset. When the offset is small you get near-misses; when the pointer commits, both lags collapse and the separation curve dips into the window. The passage moment is deliberately anticlimactic: no victory state, no reward — three thin amber rings, a tether flash, and then the window closes and the cycle counter increments. Success is measured by how briefly you were in each other's range. The starfield motes are weakly attracted to the midpoint whenever separation drops, so the *sky* visibly gathers around them at the moment of closest approach — the environment responds before the ships do. Speed matters more than position: fast waving increases both lags (the craft recoil from a signal too noisy to trust), while a slow still hand lets them settle into the widest gap; only *holding* forces commitment, and holding too long makes them flatten their orbits in a way that reads as exhaustion rather than arrival. Twelve lines alternate between the two craft's voices, each speaker named in amber under the prose, each line written as something one of them is saying to the other and never to you. No external libraries, ~380 lines of meaningful JS.

## 2026-12-05 — Titration

**Intention:** `sound-experience`, `text-adventure` and `dom-art` all sit at three-to-five uses while `generative-visual` has sixteen, but the real gap tonight was structural: every recent piece has been *operated* — hold to converge, hold to commit, hold to pour — and none has made the failure mode of a hold the subject. `cold-ethereal` has never been allowed to be an instrument, and `contemplative` (nine uses, but almost all in quiet static pieces) finally gets a piece where the stillness is a *measurement policy* rather than a mood.

**Format:** generative-visual (a bench instrument you pour into; canvas 2D, DOM chrome)
**Technique:** volumetric titration with a logarithmic equivalence scale — a live mole balance where a drop's contact adds to the analyte and the indicator only ignites inside a window whose half-width is itself a function of distance from equality, plus a real falling-drop state machine whose contact is the only source of new material
**Palette:** cold-ethereal (void #05070a, deep #0b1016, gulf #12324a, steel #1d5570, pale #7ba4c4, ice #b8d4e8, silver #d4e2ee, white #eef6fc — with a single warm entry, bleeding #ffe9b0, and the only saturated shift in the piece, bleed #68d4c4, spent on the release wash)
**Mood:** contemplative
**Composition:** corner-driven — the glass is centred but the chrome, the scale, and all the pressure live in the four corners, and the eye is meant to travel between them; the centre is the thing you must not look at too hard
**Interactivity:** gesture-response — holding opens the stopcock, pointer X sets the dial (a slow drip at the left, a fast stream at the right), and fast hands surge the flow rate; clicking anywhere else just moves the light; space adds one measured shot, R re-bases, and the stop-window keeps narrowing as you approach it
**File:** `titration.html`
**What you explored:** Whether a threshold can be *quantitative* — not "near" and "far" but an actual interval you are inside or outside of, measured in moles. The piece runs a live balance: `u = molesAdded / molesBase`, so the equivalence point is a number, and the indicator is nothing but a sigmoid that stays flat until a hair before it. The window is the whole game and it is deliberately cruel: `bandHalfWidth` shrinks from 12 mE-3 at half-titrated to 2.2 mE-3 at the end, which means the *closer you get, the less room you have* — the classic overshoot rendered as geometry rather than as a rule. The dial rate is exponentiated (`pow(dial, 2.4)`), so the left third of the frame is a drip and the right fifth is a torrent; learning that curve with your hand is the piece's only real skill. Drops are physical: a drop only falls every ~0.3s open or ~1s closed, its contact spawns a meniscus ripple and adds its mass, so opening the valve is not "setting a value" but committing to a stream of commitments. The scale is logarithmic (`uToY` maps u through an exponential), which compresses u≈0.98–1.0 into a few pixels at the top of the ladder — you can see from across the room that the interesting part of reality occupies almost none of it. The stop counter only fires when you hold *inside* the window for more than a breath; being in the window does nothing, and leaving it after a perfunctory touch counts for nothing either, because the piece is about the ethics of a measured stop, not about happening to be right. Twelve lines about indicators, overshoot and the difference between the end point and the equivalence point cycle every 12.5s and interrupt themselves the moment the band is entered. No external libraries, ~440 lines of meaningful JS.

## 2026-12-06 — Vantage

**Intention:** `text-adventure` is the rarest format in fifty-four logged nights (three uses, none since Layover in July) and, more tellingly, the last six pieces have all been *single rooms you operate* — one instrument, one gesture, held in one place. `high-contrast-bw` has become the repository's "hard ash" quietly grey host for linen and ink, never a true two-tone pressure, and `tense` has not carried a piece since Cutoff at the end of November. Tonight I wanted the opposite of an instrument: a threshold you cannot stay inside, where what you buy with stillness is a view that is withdrawn the moment you take it.

**Format:** text-adventure (choice-free — a hold is the only verb; canvas 2D skyline with a separate DOM chrome stack that flattens to two tones)
**Technique:** recursive occlusion sim — one procedurally generated skyline (four layers of stacked value-noise ridgelines, drawn *once* into an offscreen buffer) occluded by an elevation-linked atmosphere band, so each of seven fixed stations genuinely hides the next ridge; the seal is an overshootable hold (`hold ≥ 1.0` seals, `hold ≥ 1.16` resets to zero) so the threshold must be *stopped at*, not crossed
**Palette:** high-contrast-bw (void #05060b, deep #0b0e16, slate #151a26, stone #3a4250, ink #0e121b, fog #b7c2c0, bone #e3e9e5 — with ember #e0703f and gold #f0a04b burning only at 12% opacity in the horizon glow, the seal arc, and the single perimeter line)
**Mood:** tense
**Composition:** asymmetric — the hill runs corner-to-corner from bottom-left to mid-right, the chrome stacks down the right edge, and the frame is deliberately unbalanced at every station because a vantage is always a partial view
**Interactivity:** gesture-response — pointer proximity to a station's amber mark raises the hold; releasing slips it back toward zero (nothing is stored); past 1.16 the frame blacks out and the hold resets, and the HUD keeps a permanent count of how many stations you overshot your way past
**File:** `vantage.html`
**What you explored:** Whether a *fixed point* can be the liminal thing. Every previous piece has been a place you stand and move inside; this one is seven places you can stand but never walk between — the movement itself is a hard cut, never a pan, and the HUD's `view` field snaps to `—00.0°` the instant you're inside a station, because a vantage point only has a view while you are *not* in it. The skyline is generated once into an offscreen buffer and never redrawn, which is the piece's whole argument about elevation: the geometry is identical from all seven stations, and the only thing that changes is how much of it a lower atmosphere hides. The occlusion is a linear mist gradient whose top edge drops as elevation rises, so the far ridge is genuinely absent from the frame at the foot of the hill and genuinely present at the top — going up does not change the mountain, it removes the fog. The hold is the risk. `hold` rises at `0.44 + near·0.55` per second, the seal only takes when `S.holdOK` (time spent above 0.90) exceeds a tenth of a second *after* 1.0, and passing 1.16 collapses everything back to zero with a 130ms blackout — so the mechanic is deliberately an *anti*-hold: the collection has spent two weeks teaching you to hold to converge, and this piece punishes the momentum that habit builds. The reveal after the seventh seal draws 26 contour traces of the hill you just spent, all closing back toward their own mean, and reports your overshoot count in amber beneath "seven stations sealed" — the only number the piece keeps. Twelve lines cycle every 11.5s in the lower-left chrome, each one about the difference between seeing and arriving. No external libraries, ~470 lines of meaningful JS, zero external requests.

## 2026-12-07 — Kenosis

**Intention:** `dom-art` is the rarest format that is still a *place* (four uses, and every one of them since June has leaned on canvas or Web Audio to do the real work) and after nineteen straight nights of instruments you hold *toward* something — converge, seal, titrate, defend — I wanted the opposite verb: a page whose only material is removal, where attending to it is what takes it away. `pastel-dream` has never been allowed to go dark (five uses, all daylight) and `melancholic` has not carried a piece since Rendezvous this month, so tonight the palette arrives with the lights already going down.

**Format:** dom-art (a page you can only fill by emptying; DOM chrome, canvas 2D tick field, zero external requests)
**Technique:** radial subtraction — a live void radius whose reach grows with hold pressure and receding ornaments dissolve by shortening symmetrically about their own anchor, dimming toward the palette's emptiest entry, and peeling off as motes that travel to a single margin cross-mark, plus a stubborn-remnant finish that completes the empty in the last handful rather than leaving stragglers
**Palette:** pastel-dream at its dimmest end (void #0a0612, deep #140b21, slate #2a2038, mauve #5a4a6e, lavender #9a86b8, mist #c3b4d8, cream #f4ece8 — with peach #f2c3a8, rose #e2a0b4 and mint #a8d8c4 held back, mint spent only on the motif's final turn and the home mark)
**Mood:** melancholic
**Composition:** corner-driven — thirty clump anchors are pinned to the four edges and all four corners (with a hard clamp keeping the centre band clear), so the middle of the page is where the ornament refuses to go and the void is always approached from the margin inward
**Interactivity:** gesture-response — the ornament merely *refuses* the cursor; only a *held* pointer empties, and pressure widens the reach (hold rises at 0.62/s, releases at 0.85/s, radius from 0.20 to 0.35 of the short edge); entering the void lifts the ring from mist to mint; E empties everything at once, R reseeds, Enter asks the page for the next line
**File:** `kenosis.html`
**What you explored:** Whether a piece can be *subtractive* all the way down — not a threshold you cross but one you make by taking things out of the way. The page boots as 260 ticks in jittered edge clumps, reads `100.0%` emptiness only after everything is gone (the HUD deliberately starts at 0% and fills *backwards*), and every tick that leaves is not deleted but *shortened about its own anchor* — the same ellipse, shrinking on both sides — which is why the decay reads as an object withdrawing rather than a particle dying. The critical mechanic is the one-line gate: `held &&` in front of the dissolution test. Without it the piece evaporates whenever the cursor wanders (the earlier build emptied itself to nothing on a single mouse move, because the void radius halved around the *draft*'s own attraction), and with it the ornament only recedes from deliberate attention, so stillness genuinely preserves the room. Two bugs were worth keeping as lessons: the additive `lighter` pass was silently multiplying the plate fill so the whole page settled at sum≈43/765 — the darkest palette entries were being drawn *as paint* and immediately buried by the next frame's background, so void and deep layer ticks are now lifted through slate instead of being composited as true black; and the residual 60-tick tail needed a finish path (below 120 remaining the page completes itself at `0.9·dt·(1 − n/120)`) because a fragment population that only ever *looks* dissolved is the one failure this concept cannot survive — the promise is that the page is *actually* blank, not blank-looking. The finishing line is written by the blank, not by you: twelve short statements about being emptied, typed into a Georgia overlay with the speaker labelled in mint, and the counter beside "given" is the only score. Twelve chorus phrases drift through the lower margin every nine seconds at 30% alpha, readable only while you stop moving — the one instruction the piece can give you and the one it cannot follow you into. ~577 lines of JS; DOM + canvas, no libraries.

## 2026-12-08 — Ambit

**Intention:** `warm-earth` is the oldest untried palette of the recent era — seven uses, none since Fringe in August — and `serene` has never carried a piece whose subject is a *rule* rather than a landscape. After nineteen nights of instruments you press, hold or empty, I wanted the one format-free idea still missing: a threshold you can only operate by *drawing it* and then *being judged by its circumference*, where the reward is a number you understand rather than a form you make. `edge-dominant` composition (seven uses, none this quarter) lets the measuring rings and the chrome live at the rim while the middle stays the thing you are measuring.

**Format:** game-toy (a measurement you perform with your hand; canvas 2D, DOM chrome, zero external requests)
**Technique:** eccentric anisotropic contour — a 120-sample spring-lattice closed body whose per-angle radius is released by a held pointer and displaced by an origin offset, judged against a numeric band about the short edge, with a live area→circumference population estimate
**Palette:** warm-earth (void #0a0705, deep #140f09, umber #241a10, ochre #a8763a, sienna #b1573a, cream #e8dcc4, gilt #f0c884, ember #d9743f)
**Mood:** serene
**Composition:** edge-dominant — the two optimal-band rings, the 72-tick scale and all chrome hug the perimeter while the centre is deliberately empty until you put a hand somewhere
**Interactivity:** gesture-response — hold to release the reach (it wakes from the origin outward, at `dn/120` per frame rather than as a unit), drag far from centre to make the origin eccentric, R re-centres, space requests a line
**File:** `ambit.html`
**What you explored:** Whether a boundary can be *measured* rather than merely crossed. The piece keeps no score of containment — it keeps a score of *fit*: `unit = reach / min(W,H)` is compared against a two-hundredths-wide band `[0.500, 0.628]` and nothing else in the collection has ever asked you to land a radius in a numerical slot. The contour is 120 independent springs (`bodyV += (d*24 − v*6.4)*dt`), target radius modulated by a three-term sine "hand shake", so the shape is never a circle — it is a *drawn* circle, which is the whole argument that an ambit is a habit with a wobble in it. The origin is a *fixed point you can move*, and moving it offsets the entire perimeter by `e = d/(reach·min(W,H))`, so the same radius becomes a different place depending on whether it is centred on you or on the thing you are agreeing to protect; eccentric reaches get ghost rings drawn east-north-east of the current one, because an off-centre ambit always reveals itself on one side first. Judgement is by *stillness*, not by release — `|reachTarget − reach| < 2.4` for 0.55s — which means the piece rewards letting the drawing settle, the opposite of every timing game in this repo, and arriving inside the band fires a 10% gilt flash and changes the verdict from an adjective to a sentence. The detail I was most curious about: the verdicts are written as *failure modes of care* ("too narrow — you drew a habit interior", "too wide — you drew a room nobody is in"), and the optimal band's word changes when eccentricity is high — "an ambit, held — and nothing inside it yet" — because a well-sized reach around nothing is the piece's one warning. Twelve long lines about margins, tolerance and the difference between a promise and a wall cycle every twenty-six quiet seconds, each labelled `held, not taken`. No external libraries, ~500 lines of meaningful JS.

## 2026-12-09 — Durational

**Intention:** `neon-synth` is the rarest palette at five uses, but the real gap is temporal: fifty-seven nights have explored every spatial threshold and not one has made *tempo itself* the liminal object — the moment a cadence you chose becomes a rate you must keep. `sound-experience` (five uses) has always been an instrument you play; tonight the instrument is *silent*, and the thing that sounds is the page's promise to a tempo it learned from you. `asymmetric` composition (nine uses) puts the rotating clock in the upper centre-left with all the chrome weight thrown to the top-right corner, so the frame is never balanced around the beat.

**Format:** sound-experience where the sound is absent — a beat you can only *see* and only *feel* (canvas 2D, DOM chrome, zero external requests, no audio at all)
**Technique:** adaptive inter-onset clock — a median-interval estimator over a nine-tap window with a mean-absolute-deviation jitter gate, feeding a spring-damped period (`k=46, d=9.2`) that *cannot be yanked*, plus one-way latch logic: listening → locked is a soft rule, locked → listening is impossible except by R
**Palette:** neon-synth (void #07060a, deep #101018, slate #1d1c2a, violet #5b4fb0, cyan #3ec8e0, pink #e8428e, acid #b6f24a, ice #d9f6ff)
**Mood:** urgent (six uses, and the only one that suits a tempo that resists being changed)
**Composition:** asymmetric — the beat arc and ring notation breathe from a centre at 47% height, but the entire numeric chrome stacks down the right-top corner and the prose sits off-centre in the lower third
**Interactivity:** gesture-response — every tap is measured against the *promised* period, not against your last tap; solid taps tighten the promise, drifting taps are answered in the *opposite direction* (the page falls behind you if you speed up), jitter under ~12% of the interval is what counts as "solid", space taps dead centre, R relents
**File:** `durational.html`
**What you explored:** Whether a threshold can be a *rate* rather than an edge or a radius. The page boots with no tempo and simply watches: four taps with jitter under 12% of their own median and the state flips from `listening` to `locked`, the `free tempo` caption becomes `held tempo`, and the tint shifts — from that moment the clock is a contract. The mechanism I was most curious about is the dead band. A metronome that simply follows you is a mirror, not a threshold; this one only accommodates 34% of any difference it detects (`periodTarget = period + (elastic − period) * 0.34`), and the elastic target is itself pulled the *wrong* way — if your recent median is faster than the promise, the promise resists at three-to-one, so a player who wants to speed up has to keep overshooting, and each overshoot swings the spring. Because the deviation wedge (`errT`, the smoothed |drift| as a fraction of 120 ms) is drawn as an arc off the beat hand's head, you can literally see the contract bending: the head keeps moving at the promised rate while a pink wedge opens ahead or behind it. The prose never explains the rule; the twelve lines are all statements about *having already agreed* ("A tempo is only a promise that has been kept twice."), and the six verdicts are written as refusals rather than errors. The entire static scene — 26 concentric rings, ~2,400 individual ticks with seeded wobble, the slate breath, the four corner cross-marks — is painted once into an offscreen plate and never redrawn, so all motion in the frame is genuinely *temporal* rather than geometric: the only things that move are the beat itself, the marks you leave, and the wedge of your disagreement. No audio, no libraries, ~300 lines of meaningful JS.

## 2026-12-10 — Bleed

**Intention:** `generative-typography` has been dormant since Cutoff and appeared only three times, and all three were type-as-weather — letters converging, dissolving, or being re-broken. Tonight the type is the *thing being drawn on*: a sheet whose hairline strokes flip from a drawn contour into a wet stain along their whole width, so every glyph and every line is a small standing argument about whether an edge holds. `muted-nature` is the fullest palette of the set (seven uses) and never once cloudy, and `full-bleed` composition is the only honest frame for a page whose entire surface is the material.

**Format:** generative-typography (letterforms as the boundary itself; canvas 2D field + baked offscreen plate, DOM prose, zero external requests)
**Technique:** two-state line reversal — twelve seeded dry-brush strokes baked once into an offscreen plate, each composed of 5–9 hairlines with per-line ink load and dry-brush erasures, over a 48×30 dampness field that the held pointer pushes outward as a diffusion source, with a single local "reversal" number read at the hand deciding whether the contour is on the dry side or the wet side of the threshold
**Palette:** muted-nature (void #050a08, deep #08130f, pine #0e1f18, moss #20362a, sage #7f9a86, fog #b9c9bd, bone #eef2ea — with patina #62b59e spent only on the stain and the carried pigment, and clay #c98a5e on every fourth reversal)
**Mood:** serene
**Composition:** full-bleed — the horizontal stroke bands run edge to edge with no frame and no object, and the only centred thing is the prose, which is itself allowed to be interrupted
**Interactivity:** gesture-response — holding near a stroke feeds the damp field at that point and raises press at 1.55/s against a 2.6/s release; lifting a soaked stroke off the paper carries pigment away (`pickup` grows, the grid cell at the hand thins) and leaves an ellipse impression in patina; R re-cuts a fresh sheet, space asks the page for the next line
**File:** `bleed.html`
**What you explored:** Whether a typographic boundary can be a *state change in the same material* rather than two materials meeting. The strokes are not redrawn — they are baked once, with `rnd()` ink loads and `destination-out` dry-brush breaks, so the fibre of the sheet is genuinely fixed reading and never animates; the only thing that moves is dampness, a coarse grid the hand pushes outward, rendered as three discrete ash tones rather than a gradient so the wet band reads as *pigment*, not as blur. The important coupling is the sign of the gesture: the pointer is a source while held and a *sink* the moment it lifts, so the piece's core verb is the same one a brush has — you can only take ink away by leaving, and the page keeps that difference as a permanent ellipse while quietly decaying the dampness at 0.20/s, which means the sheet is always healing toward dry and nobody ever sees it finish. Because the reversal figure is read *at the point* rather than globally, holding on the crown of a stroke and holding in its gutter produce different numbers with the same hand, which is the piece's argument that a threshold is local. The prose line only advances on a whistle (R/space) or every 12.5s, and the title burns off its letterspacing rather than fading, so the page begins by un-typing itself. No libraries, ~330 lines of meaningful JS, two offscreen canvases, no network.

## 2026-12-11 — Hex Pantry

**Intention:** `dark-cosmic` has spent seven nights as depth-of-field space — always a field seen *into*, never a room you are standing in the doorway of — and the collection has no piece where the limit is arithmetic rather than spatial: an inventory you can see entirely and own almost none of. After a run of instruments you press and hold *toward* something, I wanted the smallest possible verb — lean — and the largest possible accounting, so `game-toy` becomes a counting game and `center-focused` composition gets used honestly for the first time in weeks, because a doorway is a centre by definition.

**Format:** game-toy (a reach you measure in tiles; canvas 2D lattice + baked offscreen shelf plate, DOM chrome, zero external requests)
**Technique:** lattice-limited reach — a 883-cell odd-r hex pantry walked one tile per step from a single door node, where crossing to another shelf costs *two* tiles rather than one, and a held lean opens a budget of tiles (0–16) that recomputes the reach set by real neighbour walk, with a rim set tracking the cells exactly one tile past the hand
**Palette:** dark-cosmic (void #02030a, deep #050b1f, indigo #0b1638, sapphire #10255c, steel #1d4a8a, pale #3f7fc4, ice #9cc6e6 — with neon-synth borrowed at the accent slot only: cyan #3ee0d8 on the door and the boundary, acid #b6f24a on the goods you can actually touch, pink #e8428e on the cells that just fell out of it)
**Mood:** mysterious
**Composition:** center-focused — the door hex sits dead centre and the three shelf bands radiate out and up from it; the chrome is pinned to the corners so the middle is the only place the frame agrees with itself
**Interactivity:** gesture-response — holding leans you off the threshold (stride 0→1 over ~1.1s), which opens the tile budget one step at a time; anything you let go of on release visibly falls out of the pantry from its own position; space sloshes the reach ring; R re-stocks a new cupboard; the cursor is a dry parallax camera, not a tool
**File:** `hex-pantry.html`
**What you explored:** Whether a threshold can be a *distance field* rather than a gesture. Every prior piece in the collection asks you to hold or lean toward a thing at the centre; this one makes the centre the one place you cannot go and the shelves the things you can only measure from it. The pantry is 883 hexes on an odd-r offset lattice, built from a seeded xorshift so a re-stock is a new cupboard with the same rules; the door node is picked at the exact middle, sits on the middle shelf, and *is* your position — you never move it. Reach is a real BFS walk in tiles, not a radius: adjacent tiles cost one, but any step that changes shelf costs two, which means the top and bottom shelves are always about twice as far as they look from the doorway, and the number in the HUD is genuinely the integral of that penalty rather than a curve I tuned. The withheld thing is the rim count: cells one tile past your hand are counted separately ("56 just out of reach"), because the piece's argument is that a threshold is legible mainly as the population of things that are nearly available. Leaning also genuinely squashes the room — the vertical axis of every hex scales by depth and stride, so the arc of the whole cupboard flattens as you press, and the release snaps it back with a slosh ring: the shelf does not move, your projection of it does. What falls away on release is not a particle effect but the actual cells leaving the set — each one breaks loose from its own coordinates and drops through the frame, and the crossover counter keeps every one. The two ink strata do the counting silently: unreachable cells are drawn in pale/steel at 8–20% alpha and are the picture, reachable cells are drawn additively so they accumulate into a brighter field the more of them you hold, and a third legacy canvas keeps a fading acid ghost of every tile you once touched, so the pantry slowly shows your history of reaching. Labels are sparse and borrowed from a storecupboard — flour, hops, tallow, saffron, brine — and the only ones you can read in acid are the ones in your hand. No libraries, ~490 lines of meaningful JS, two offscreen surfaces, zero network requests.

## 2026-12-12 — Turnstile

**Intention:** `warm-earth` and `sienna`/`ember` belong to a *trace* palette — oxide left on iron — and the collection has never used it on moving crowds, only on still things (sediment, linen, ambit). After ten nights of instruments you hold *toward* a still centre, I wanted a room already in motion where your hand is not a pointer but a *mass*: the gate turns because you lean on it, and every body it carries is an entrance counter nobody reads.

**Format:** generative-visual (a turnstile you operate by leaning, watched by a crowd that is half fluid; canvas 2D, baked floor plate, heat-trail surface, DOM chrome, zero external requests)
**Technique:** rotational drag field — two counter-rotating invisible wings inside a gate disc; bodies get carried only by the tangentially-projected angular drag they pass through (depth-weighted, `pow(|cos|,1.8)` per wing), while everyone outside queues in a circulation field whose direction follows the wing's own velocity. Crowd density inside the disc *binds* the wings — the gate stalls against its own success.
**Palette:** warm-earth at its most oxidised (void #0a0604, deep #140d07, umber #241609, rust #7a3a12, sienna #b1573a, amber #e98f3a, gilt #f7c65b, cream #f2e6cc)
**Mood:** tense
**Composition:** balanced — the gate is dead centre and the room is radially symmetric, but the asymmetry is entirely *temporal*: the mouth is fixed at the top while the wings turn under it, so the same balanced frame reads as door or as weather depending on when you look
**Interactivity:** gesture-response — the held pointer is a *lean*, not a position: it drives wing angular velocity, and bodies inside are carried by the wings the lean turns. Hold hard into a packed disc and the `bind` term (density/34) collapses the drive at 86%, so the piece rewards stopping *before* the crowd commits rather than pressing through it. R reseeds the room, space advances a line
**File:** `turnstile.html`
**What you explored:** Whether a threshold can be a *collective* rather than a personal one. Every previous piece in this collection asks one body — yours — to do something at an edge; here the edge is operated by a hundred mouths you do not control, and your lean is only a bias on a field. The mechanics I was most curious about: (1) the wings are invisible except as a swept wake, because a turnstile's arms are never something you see, they are something you *feel* pass; (2) passage is decided geometrically by a fixed world-space mouth band (`|angle − MOUTH| < 0.39 rad` and `d > 1.28R`), so the wings do not *push* anyone through — they carry bodies into the mouth and the mouth is indifferent; (3) the anti-hold: `drive = press × (1 − 0.86·pressure)` means the harder you lean into a full gate the less it turns, and pressure is measured *live inside the disc* rather than globally, so leaning early (thin disc) works and leaning late (packed disc) is futile. Heat is the only persistent mark: bodies that pass through the wings accumulate glow and leave it in a separate faded surface that decays at 5.5%/frame, so the room slowly records the traffic you caused and then forgets it. The prose is written from the far side of the door, in the voice of the entrance counter, and never tells you the rule. No libraries, ~370 lines of meaningful JS.
