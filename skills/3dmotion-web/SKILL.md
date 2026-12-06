---
name: 3dmotion-web
description: Builds Apple-keynote-caliber, scroll-choreographed 3D product showcases and editorial websites using Three.js WebGL, custom HDR softbox studio lighting, dual-layer soft shadows, precision procedural PBR hardware modeling, GSAP ScrollTrigger camera choreography, and liquid Lenis smooth scroll. Use whenever the user asks to create a website, product showcase, landing page, or portfolio.
---

# 3DMotion Web — Apple-Grade Industrial 3D & Silky Scroll Architecture

Generate flagship, industrial-design-caliber 3D websites in a single self-contained `index.html` unless another framework is explicitly requested. Every page must feel crafted by an Apple hardware photographer and motion designer: sculptural studio light bars gliding across brushed titanium and glass, grounded multi-layer soft shadows, optically accurate multi-part geometry, telephoto camera compression, and liquid scroll inertia.

Never fake 3D hardware with flat CSS divs, stacked CSS box-shadows, un-beveled primitives, neon gamer clichés, or abstract placeholder CSS circles.

## 1. Stack & Strict Initialization Order

Use an ES import map for Three.js so core modules and addons resolve cleanly with zero version drift:

```html
<script type="importmap">
{
  "imports": {
    "three": "[https://cdn.jsdelivr.net/npm/three@0.164.1/build/three.module.js](https://cdn.jsdelivr.net/npm/three@0.164.1/build/three.module.js)",
    "three/addons/": "[https://cdn.jsdelivr.net/npm/three@0.164.1/examples/jsm/](https://cdn.jsdelivr.net/npm/three@0.164.1/examples/jsm/)"
  }
}
</script>
```

Load UI and motion libraries via CDN:
- Tailwind CSS: `https://cdn.tailwindcss.com`
- GSAP 3 + ScrollTrigger: `https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/gsap.min.js` and `https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/ScrollTrigger.min.js`
- Lenis: `https://cdn.jsdelivr.net/npm/@studio-freight/lenis@1.0.42/dist/lenis.min.js`

Initialize inside a single `<script type="module">` in strict order:
1. Detect `prefers-reduced-motion` and pointer capability (`hover: hover`)
2. Initialize Lenis with silky inertia and bind directly to `gsap.ticker`
3. Create Three.js renderer, camera, custom HDR softbox studio environment, and dual-layer shadow rig
4. Generate procedural micro-surface textures (`bumpMap`, `roughnessMap`, crisp UI `CanvasTexture`)
5. Construct the high-precision multi-part procedural 3D subject
6. Build responsive `gsap.matchMedia()` ScrollTrigger choreography (position, rotation, camera FOV, lookAt target, and lighting mood shifts)
7. Bind interactive finish/material controls, micro-interactions, resize handler, and start the damped `requestAnimationFrame` loop

## 2. Custom HDR Softbox Studio Lighting & Real Shadows

Generic default lighting makes 3D look like plastic. Replicate real Apple product photography using procedural high-dynamic-range softbox lightformers baked into a PMREM environment map, paired with calibrated directional soft shadows.

### Renderer Setup
- `WebGLRenderer({ canvas, antialias: true, alpha: true, powerPreference: 'high-performance' })`
- `renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))`
- `renderer.outputColorSpace = THREE.SRGBColorSpace`
- `renderer.toneMapping = THREE.ACESFilmicToneMapping`
- `renderer.toneMappingExposure = 1.12`
- `renderer.shadowMap.enabled = true`
- `renderer.shadowMap.type = THREE.PCFSoftShadowMap`

### Procedural Softbox Lightformer Environment (Mandatory)
Build an offscreen `envScene = new THREE.Scene()` containing emissive studio softboxes using `MeshBasicMaterial` with HDR-range RGB multipliers (`color.setRGB(...)` > 1.0) so curved metal chamfers catch crisp, razor-clean white specular streaks as the product rotates:

```js
function createStudioEnvironment(renderer) {
  const pmrem = new THREE.PMREMGenerator(renderer);
  pmrem.compileEquirectangularShader();
  const envScene = new THREE.Scene();
  envScene.background = new THREE.Color(0x0c0d10);

  const addLightformer = (w, h, pos, rot, rgb) => {
    const mat = new THREE.MeshBasicMaterial({ side: THREE.DoubleSide });
    mat.color.setRGB(rgb[0], rgb[1], rgb[2]);
    const mesh = new THREE.Mesh(new THREE.PlaneGeometry(w, h), mat);
    mesh.position.set(...pos);
    mesh.rotation.set(...rot);
    envScene.add(mesh);
  };

  // Long overhead hero strip light (creates signature Apple horizon reflection on bevels)
  addLightformer(14, 2.2, [0, 7, 2], [Math.PI / 2.2, 0, 0], [3.6, 3.55, 3.5]);
  // Large soft right key diffuser (warm-neutral)
  addLightformer(8, 10, [8, 2, 4], [0, -Math.PI / 2.6, 0], [2.2, 2.1, 1.95]);
  // Crisp cool left rim strip (carves out silhouette edge)
  addLightformer(2.4, 12, [-8, 1.5, -3], [0, Math.PI / 2.3, 0], [2.4, 2.7, 3.3]);
  // Rear backlight strip for glass/lens rim gleam
  addLightformer(10, 3, [0, 3, -9], [0, 0, 0], [1.8, 1.9, 2.2]);
  // Soft bounce floor
  addLightformer(20, 20, [0, -6, 0], [-Math.PI / 2, 0, 0], [0.45, 0.45, 0.48]);

  const envRT = pmrem.fromScene(envScene, 0.035);
  pmrem.dispose();
  return envRT.texture;
}
```

Assign `scene.environment = createStudioEnvironment(renderer)` and tune `scene.environmentIntensity = 1.0`.

### Dual-Layer Realistic Shadow System
Combine real cast shadows with an elevation-reactive contact shadow so the product never looks artificially floating:
1. **Directional Key Light with Soft Cast Shadow:**
   - `keyLight = new THREE.DirectionalLight(0xfff8f0, 1.85)` at `(4.5, 7.5, 5.5)`
   - `keyLight.castShadow = true`
   - `keyLight.shadow.mapSize.set(2048, 2048)`
   - `keyLight.shadow.camera.near = 1; keyLight.shadow.camera.far = 22;`
   - Tight orthographic shadow frustum (`left = -3.2, right = 3.2, top = 3.2, bottom = -3.2`) for razor-sharp texel density
   - `keyLight.shadow.bias = -0.0004; keyLight.shadow.normalBias = 0.025; keyLight.shadow.radius = 4;`
   - Pair with a subtle cool rim `DirectionalLight(0xcde0ff, 1.4)` at `(-5, 3.5, -4.5)` and soft `HemisphereLight(0xf6f8ff, 0x1a1c22, 0.35)`.
   - Place a horizontal shadow catcher plane (`new THREE.PlaneGeometry(14, 14)`) with `new THREE.ShadowMaterial({ opacity: 0.14 })` beneath the hero (`receiveShadow = true`) and enable `castShadow = true` on primary opaque chassis meshes.
2. **Dynamic Contact AO Shadow Disc:**
   - Generate a multi-stop soft radial alpha gradient on a `512x512` offscreen canvas (dense core `#000000` at 0.34 alpha fading smoothly through 0.14 to 0.0).
   - Mount beneath the model on `y = -1.35`, with `depthWrite: false`.
   - In the RAF loop, scale and attenuate its opacity slightly in sync with `floatRig.position.y` and scroll transitions so the shadow breathes physically with every micro-movement.

## 3. Industrial-Design 3D Geometry & Micro-Details

Normalize the entire hero subject inside an approximate `2.4`-unit bounding sphere centered at `(0, 0, 0)`.

### Sculptural Precision Rules
- **Continuous Curvature & Chamfers:** Never use sharp `BoxGeometry` edges. Build enclosures using rounded `THREE.Shape` paths (`absarc` / cubic Bezier squircle corners) extruded with `ExtrudeGeometry({ depth, bevelEnabled: true, bevelThickness, bevelSize, bevelSegments: 8, curveSegments: 32 })`, or `RoundedBoxGeometry` (`segments: 8+`). Always call `geometry.center()` after extrusion so pivots stay exact.
- **High Mesh Granularity (14 to 28+ sub-meshes):** Real hardware is made of distinct machined assemblies with visible seams, recessed steps, and contrasting finishes. Every visible side (front, back, top, bottom, left, right) must be fully detailed.
- **Zero Z-Fighting:** Separate all coplanar layers (display glass over OLED panel, camera plateau over frosted back glass, metallic lens rings over camera plateau, button caps protruding from frame) by explicit `0.004` to `0.018` offsets.
- **Optical Realism for Lenses & Glass:** Never represent a camera lens as a flat black disc. Stack at least 4 concentric parts per lens: machined metallic outer ring (`LatheGeometry` or beveled `CylinderGeometry`), matte black stepped inner baffle, deep sapphire/indigo anti-reflective dome (`SphereGeometry` cap with `clearcoat: 1.0`, `roughness: 0.03`, `ior: 1.52`), and a tiny recessed central aperture core.

### Product Anatomy Blueprints
- **Smartphones / Tablets:** Chamfered brushed-titanium perimeter band with thin dark dielectric antenna break inlays, micro-beveled front ceramic shield over a recessed ultra-crisp OLED `CanvasTexture` screen + sculpted Dynamic Island pill with subtle green/amber indicator micro-dot, frosted matte rear glass plate, subtly elevated glass camera plateau with smooth bevel, triple concentric optical lens modules with metallic trims, dual-tone flash diffuser (`CanvasTexture` Fresnel ring), LiDAR dark glass disc, machined side volume/action/power buttons, and bottom USB-C port cavity + precision speaker perforation dots.
- **Headphones / Audio:** Smooth `TubeGeometry` stainless-steel canopy frame with breathable knit/leatherette inner cushion, telescopic polished stems, sculptural `LatheGeometry` anodized aluminum earcups with recessed acoustic grilles, plush toroidal ear cushions with subtle fabric bump map, machined Digital Crown + control button.
- **Watches / Wearables:** Contoured squircle titanium case with integrated strap lugs, knurled rotating crown (`CylinderGeometry` + radial fluted ridges), domed sapphire crystal, multi-layer dial with 3D applied hour indices and smoothly sweeping real-time hands, articulated link or ribbed fluoroelastomer band.
- **Laptops / Displays:** CNC-milled unibody wedge chassis, recessed keyboard well with crisp keycap matrix texture, precision glass trackpad seam, hinged ultra-thin display assembly with micro-bezel and crisp macOS-inspired wallpaper `CanvasTexture`, machined side Thunderbolt/MagSafe cutouts.
- **Bottles / Objects / Abstract Sculpture:** High-segment `LatheGeometry` glass vessel with physical wall thickness, recessed inner liquid volume, crisp editorial typographic label (`CanvasTexture`), knurled metallic cap; or for portfolios, a precision-machined interlocking titanium & refractive glass kinetic sculpture.

## 4. Calibrated PBR Materials & Procedural Micro-Textures

Always generate at least two procedural `CanvasTexture` maps for surface authenticity so metals and matte finishes catch micro-specular light like real hardware:
1. **Brushed Titanium Grain (`512x512`):** Fine directional horizontal micro-streaks used as both `roughnessMap` and ultra-subtle `bumpMap` (`bumpScale: 0.003`).
2. **Bead-Blasted Matte Glass (`512x512`):** Ultra-fine monochrome high-frequency stipple noise for subtle `bumpMap` (`bumpScale: 0.0015`) on frosted backs.
3. **High-DPI Display / Dial / Label Texture (`1024x2048` or `1024x1024`):** Drawn cleanly with gradients, crisp typography, subtle glass reflections, `colorSpace = THREE.SRGBColorSpace`, and `anisotropy = Math.min(8, renderer.capabilities.getMaxAnisotropy())`.

### Calibrated Material Matrix (`MeshPhysicalMaterial`)

| Material | metalness | roughness | clearcoat | clearcoatRoughness | ior / reflectivity | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Brushed Titanium Frame | 0.92 | 0.23 | 0.12 | 0.22 | 1.5 | Attach brushed grain `roughnessMap` + `bumpMap` |
| Polished Chamfer / Steel | 0.98 | 0.09 | 0.20 | 0.08 | 1.5 | Catches razor-sharp softbox edge glints |
| Frosted Back Glass | 0.06 | 0.34 | 0.55 | 0.14 | 1.5 | Silky satin sheen with subtle stipple `bumpMap` |
| Front Display Shield | 0.04 | 0.05 | 1.00 | 0.03 | 1.52 | Transparent overlay (`opacity: 0.12` or glossy screen top) |
| Optical Lens Coating | 0.12 | 0.03 | 1.00 | 0.02 | 1.6 | Deep sapphire tint (`0x0c1b33`) over obsidian barrel |
| Matte Anodized Accent | 0.84 | 0.32 | 0.08 | 0.28 | 1.5 | Target material for live finish switcher |
| Soft Silicone / Cushion | 0.00 | 0.82 | 0.00 | 0.00 | 1.35 | Subtle grain `bumpMap` |

## 5. Silky-Smooth Flow ("Kaygan Akış") & Camera Choreography

Buttery motion requires strict separation of transform ownership, tuned Lenis inertia, smooth GSAP scrubbing, and interpolated camera targeting.

### 3-Tier Transform Rig + Smooth Camera Target
Never let GSAP and RAF write to the same `.position` or `.rotation` property:

```js
const scrollRig = new THREE.Group(); // Owned exclusively by GSAP ScrollTrigger
const floatRig  = new THREE.Group(); // Owned exclusively by RAF (idle float + mouse parallax)
const subject   = new THREE.Group(); // Holds all sub-meshes + named parts for exploded view

floatRig.add(subject);
scrollRig.add(floatRig);
scene.add(scrollRig);

const cameraTarget = new THREE.Vector3(0, 0, 0); // Animated smoothly by GSAP
const currentLookAt = new THREE.Vector3(0, 0, 0); // Lerped each frame in RAF
```

In the `requestAnimationFrame` loop:
- Smoothly damp pointer parallax (`targetRotX/Y`) with `lerp` factor `0.055` (`hover: hover` devices only).
- Layer ultra-gentle sinusoidal levitation (`Math.sin(t * 0.9) * 0.045`) on `floatRig.position.y` and subtle tilt (`Math.cos(t * 0.7) * 0.02`).
- Smoothly lerp `currentLookAt.lerp(cameraTarget, 0.08)` and call `camera.lookAt(currentLookAt)` every frame.
- Update contact shadow scale/opacity proportionally to `floatRig.position.y`.

### Liquid Lenis + GSAP Sync
```js
gsap.registerPlugin(ScrollTrigger);

const lenis = new Lenis({
  lerp: 0.075,
  smoothWheel: true,
  wheelMultiplier: 0.9,
  touchMultiplier: 1.4
});
lenis.on('scroll', ScrollTrigger.update);
gsap.ticker.add((time) => lenis.raf(time * 1000));
gsap.ticker.lagSmoothing(0);
```

### 5-Chapter Cinematic Storyboard (`scrub: 1.25`)
Mount the WebGL `<canvas>` as `position: fixed; inset: 0; z-index: 1; pointer-events: none;` and layer clean editorial HTML sections over it (`position: relative; z-index: 2;`). Drive the entire journey with seamless easing (`power2.inOut` / `sine.inOut`) and dynamic telephoto FOV compression (always calling `camera.updateProjectionMatrix()` in `onUpdate`):

1. **Chapter 1 — Hero Reveal (Alabaster Light or Pure Obsidian Studio):**
   - Iconic 3/4 sculptural angle (`camera.fov = 35`), subtle slow zoom-in on load, masked headline rise (`yPercent: 105` -> `0`) with subtle blur-clear reveal (`filter: blur(10px)` -> `blur(0px)`).
2. **Chapter 2 — Industrial Profile & Craft (Glide Right, Side Profile):**
   - Product glides smoothly to the right column (desktop) while rotating ~85° to showcase razor-thin profile, brushed titanium chamfers, and tactile side buttons catching the overhead softbox line.
3. **Chapter 3 — Dark Studio Transition & Telephoto Macro Detail:**
   - Smoothly cross-fade page background and CSS theme tokens into deep studio obsidian (`#07080a`) while simultaneously brightening the cool rim light and lowering shadow plane opacity.
   - Rotate the product 180° to showcase the rear optics/hardware, pull the camera closer, shift `cameraTarget` directly onto the camera module/crown/core, and narrow `camera.fov` from `35` down to `26` for authentic Apple telephoto macro depth compression.
4. **Chapter 4 — Exploded Precision View (Depth Showcase):**
   - Briefly separate key named sub-assemblies along their local Z/Y axes (`parts.frontAssembly.position.z += 0.22`, `parts.cameraCluster.position.z -= 0.18`, `parts.midFrame` stationary) during mid-scroll to reveal layered engineering, then click smoothly back together into a unified body.
5. **Chapter 5 — Interactive Finish Studio (Centered Showcase):**
   - Re-center the model at a flattering 3/4 rear/front hero angle, return `camera.fov` to `34`, and pair with an Apple-style floating frosted-glass finish dock (`backdrop-filter: blur(22px) saturate(180%)`).
   - Clicking any finish swatch smoothly tweens the 3D frame color, back glass color, metalness, roughness, and rim accent tint via GSAP, accompanied by a subtle celebratory 12° spin impulse on `floatRig` so light rolls across the newly chosen finish.

## 6. Apple Editorial Visual System & Responsive Framing

- **Typography:** Pair a refined geometric neo-grotesk (`Plus Jakarta Sans` or `Inter` + `Syne` / `Instrument Sans` via Google Fonts). Use tight negative tracking (`letter-spacing: -0.04em`), crisp line-height (`0.98`), subtle eyebrow labels (`11px`, uppercase, `0.18em` tracking, 55% opacity), and restrained copy density.
- **Frosted Glass UI:** Use `rgba` translucent surfaces with `backdrop-filter: blur(22px) saturate(180%)` and `1px solid rgba(255,255,255,0.14)` hairline borders for the top minimal nav, chapter progress rail, and finish switcher dock.
- **Zero Visual Clutter:** Never crowd the center where the 3D hero lives. Alternate left/right editorial copy blocks (`max-width: 420px`) on desktop; never add fake CSS diagrams or stock progress bars.
- **Responsive Camera Math (`gsap.matchMedia()`):**
  - Desktop (`min-width: 900px`): alternate `scrollRig.position.x` between `-1.1` and `+1.1`, `camera.position.z ≈ 5.2`.
  - Mobile (`max-width: 899px`): keep `scrollRig.position.x = 0`, pull `camera.position.z` to `6.6–7.4` so the product stays gracefully framed inside narrow portrait screens, and stack editorial cards cleanly with generous vertical rhythm and translucent frosted backdrops so text stays 100% legible over the 3D object.
- **Resize Handling:** On `window.resize`, update `camera.aspect`, `camera.updateProjectionMatrix()`, `renderer.setSize(w, h)`, and call `ScrollTrigger.refresh()`.

## 7. Pre-Output Engineering Verification

Before delivering the final `index.html`, verify every single item:
- Zero external `.glb`, `.gltf`, `.hdr`, or remote image URLs that can fail or 404.
- Custom HDR softbox `PMREMGenerator` environment is assigned to `scene.environment` so metals and glass gleam cleanly.
- Dual-layer shadows (`PCFSoftShadowMap` + elevation-reactive contact AO shadow) are active without shadow acne (`bias` + `normalBias` tuned).
- Zero Z-fighting between layered surfaces; both front and rear sides are modeled cleanly.
- `camera.updateProjectionMatrix()` runs whenever `camera.fov` is animated.
- `overflow-x: hidden` is strictly applied to `html, body`.
- `@media (prefers-reduced-motion: reduce)` cleanly disables scroll scrubbing, mouse parallax, and idle levitation while still rendering the crisp, lit 3D hero and interactive finish switcher.
- Output is 100% complete, runnable, and free of placeholder comments or truncated code.
