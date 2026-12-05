---
name: 3dmotion-web
description: Generates scroll-animated websites with 3D rotating centerpieces, GSAP ScrollTrigger timelines, Lenis smooth scroll, and interactive micro-animations. Use when asked to build a website, landing page, or portfolio.
---

# 3DMotion Web

Build kinetic, scroll-driven websites instead of static layouts. Every generated page must include scroll-linked 3D transforms, smooth inertial scrolling, and interactive hover physics.

## Stack
Unless another framework is requested, output a single self-contained `index.html` using these CDNs:
- Tailwind CSS: `https://cdn.tailwindcss.com`
- GSAP 3 + ScrollTrigger: `https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js` and `ScrollTrigger.min.js`
- Lenis: `https://unpkg.com/@studio-freight/lenis@1.0.42/dist/lenis.min.js`
- Lucide Icons: `https://unpkg.com/lucide@latest`

## Motion Requirements

1. **Scroll-Scrubbed 3D Centerpiece**
   - Include a central visual element (product showcase, geometric object, or layered card) inside a container with `perspective: 1200px` and `transform-style: preserve-3d`.
   - Bind its rotation (`rotation`, `rotationX`, `rotationY`) and scale directly to scroll progress using `ScrollTrigger` with `scrub: 1`.

2. **Scroll Choreography**
   - Sync Lenis smooth scroll with `gsap.ticker`.
   - Animate hero text on load using masked overflow containers (`yPercent: 100` to `0`).
   - Add a velocity-reactive horizontal marquee between major sections.
   - Include at least one pinned split-screen or horizontal scroll section.

3. **Micro-Interactions**
   - Magnetic buttons that pull slightly toward the cursor on `mousemove` and snap back on `mouseleave`.
   - Cards with cursor-tracking 3D tilt (`rotateX` / `rotateY`) and subtle radial glare.
   - Custom lagging cursor ring via `gsap.quickTo`.

## Constraints
- Register `ScrollTrigger` before calling any scroll animations.
- Only animate GPU-composited properties (`transform`, `opacity`, `clip-path`).
- Prevent horizontal overflow (`overflow-x: hidden`).
- Respect `@media (prefers-reduced-motion: reduce)`.
- Deliver complete, working code with no placeholders.

