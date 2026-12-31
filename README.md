<div align="center">
  <img src="./assets/images/favicon.svg" alt="LUMA Botanical Soda Logo" width="76" />

  <h1>LUMA — Botanical Soda Web Experience</h1>

  <p>
    <strong>A zero-dependency, buildless botanical beverage showcase featuring pure-CSS 330 ml soda cans, magnetic kinetic typography, an interactive 3-flavor switcher, and a 106 BPM procedural Web Audio soundtrack.</strong>
  </p>

  <p>
    <a href="https://annorisfdez.github.io/luma/">
      <img src="https://img.shields.io/badge/Live%20Demo-annorisfdez.github.io%2Fluma-c9ff49?style=for-the-badge&labelColor=111111" alt="Live Demo" />
    </a>
    &nbsp;
    <a href="https://github.com/annorisfdez/luma">
      <img src="https://img.shields.io/badge/GitHub-annorisfdez%2Fluma-ff85b3?style=for-the-badge&labelColor=111111" alt="GitHub Repository" />
    </a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/HTML5-Semantic%20Markup-111111?style=for-the-badge&logo=html5&logoColor=c9ff49" alt="HTML5" />
    <img src="https://img.shields.io/badge/CSS3-Pure--CSS%20Can%20Art-111111?style=for-the-badge&logo=css3&logoColor=ff85b3" alt="CSS3" />
    <img src="https://img.shields.io/badge/Vanilla%20JS-Zero%20Dependencies-69d2ff?style=for-the-badge&labelColor=111111" alt="Vanilla JS" />
    <img src="https://img.shields.io/badge/Web%20Audio%20API-106%20BPM%20Synth-c9ff49?style=for-the-badge&labelColor=111111" alt="Web Audio API" />
  </p>
</div>

---

<div align="center">
  <a href="https://annorisfdez.github.io/luma/">
    <img src="./docs/linkedin-screenshots/luma-live-showcase.gif" alt="LUMA Botanical Soda live interactive walkthrough" width="100%" />
  </a>
  <br />
  <sub><em>Live 60 FPS showcase recording — <a href="https://annorisfdez.github.io/luma/">open the interactive demo</a>.</em></sub>
</div>

---

## What It Does

**LUMA** is a sun-drenched, zero-dependency beverage concept website built purely with **HTML5**, **CSS3**, and **Vanilla JavaScript**. It combines magnetic display typography, a tilted pure-CSS 330 ml soda can, tactile scrapbook storytelling sections, an interactive three-flavor theme switcher (**Lime & Lemon**, **Wild Berries**, **Mint & Cucumber**), scroll-driven timeline cards, an accessible pull-tab menu drawer, and a 122-line real-time **106 BPM Web Audio synthesizer**—with zero build step and zero audio files.

---

## What Problem It Solves

Interactive consumer brand sites often ship megabytes of bundled JavaScript, heavy video backgrounds, and licensed MP3 loops just to feel playful. **LUMA** proves that tactile brand storytelling, responsive physics, custom product visuals, and ambient sound can load instantaneously straight from static files while staying accessible and motion-safe.

---

## Who It's For

- **Consumer beverage, food, and lifestyle brands** looking for a bright, memorable product launch site without heavy CMS overhead.
- **Creative frontend developers** exploring pure-CSS illustration, magnetic typography, and procedural **Web Audio API** synthesis with zero npm packages.
- **Small agencies and designers** studying accessible drawer isolation (`inert`), focus trapping, and progressive enhancement.

---

## Key Features

- **Zero Dependencies & Zero Build Step:** Pure static HTML, CSS, and JS—no Webpack, Vite, `node_modules`, or external media codecs.
- **106 BPM Procedural Web Audio Synth:** Synthesizes a lo-fi botanical groove in real time using `AudioContext`, oscillators, filters, dynamics compression, and automatic pause on tab hide (`visibilitychange`).
- **Pure-CSS 330 ml Soda Can:** Layered CSS gradients, specular rims, and dynamic label theming tilted by pointer coordinates and scroll rotation.
- **Interactive 3-Flavor Switcher:** Instantly shifts palette tokens, flavor tasting notes, and can artwork between `citrus`, `berry`, and `mint` with smooth Web Animations transitions.
- **Magnetic Typography & Scrapbook Timeline:** Splits hero display letters for subtle cursor response and pins three storytelling chapters (`Time to Pause`, `Made to Share`, `Free to Flow`) on desktop scroll.
- **Accessibility-First Controls:** Includes skip links, `inert` background locking for the pull-tab drawer, keyboard focus trapping, `aria-pressed` states, and full `prefers-reduced-motion` support.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Markup** | Semantic HTML5 with ARIA landmarks & live regions |
| **Styling & Art** | Modular CSS3 (layout, pure-CSS soda can art, keyframe animations, a11y) |
| **Interactivity** | Vanilla JavaScript (zero runtime dependencies) |
| **Sound Engine** | Web Audio API (122-line procedural 106 BPM synthesizer) |
| **Vector Graphics** | Custom lightweight SVGs (botanical leaf, citrus slices, favicon) |
| **Hosting** | GitHub Pages (`gh-pages` branch static deployment) |

---

## Live Demo

Explore the live interactive experience here: **[https://annorisfdez.github.io/luma/](https://annorisfdez.github.io/luma/)**

**What to try:**
1. Toggle **`SOUND OFF / SOUND ON`** in the floating control to hear the **106 BPM Web Audio groove** generated live in your browser.
2. Sweep your cursor over the **hero headline and pure-CSS soda can**, then scroll through the **scrapbook spirit section** and infinite marquee.
3. Click between **Lime & Lemon**, **Wild Berries**, and **Mint & Cucumber** in the flavors section to watch the can and palette transform instantaneously.

---

## How to Install & Run Locally

### Option 1 — Run the deployed static site locally (quickest)

```bash
git clone --branch gh-pages https://github.com/annorisfdez/luma.git
cd luma
npx serve .
```

Open the local URL printed in your terminal (typically `http://localhost:3000`).

### Option 2 — Inspect the public showcase repository

```bash
git clone https://github.com/annorisfdez/luma.git
cd luma
```

The `main` branch hosts this documentation, the animated showcase GIF, the SVG brand artwork (`assets/images/`), and the desktop/mobile screenshots (`docs/screenshots/`).

---

## Key Screenshots

### Desktop Experience Walkthrough

| Hero & Pure-CSS Soda Can | The Spirit Scrapbook & Marquee |
| :---: | :---: |
| <img src="./docs/screenshots/01-hero.png" alt="LUMA Hero Section with pure-CSS soda can" width="420" /> | <img src="./docs/screenshots/02-spirit.png" alt="LUMA Spirit Scrapbook and Marquee" width="420" /> |

| Interactive 3-Flavor Showcase | Scroll-Driven Moments Timeline |
| :---: | :---: |
| <img src="./docs/screenshots/03-flavors.png" alt="LUMA Interactive 3-Flavor Showcase" width="420" /> | <img src="./docs/screenshots/04-moments.png" alt="LUMA Scroll-Driven Moments Timeline" width="420" /> |

<div align="center">
  <p><strong>Mobile Responsive View (<code>390×844</code>)</strong></p>
  <img src="./docs/screenshots/06-mobile.png" alt="LUMA Mobile Responsive View" width="280" />
</div>

---

## What I Learned Building It

- **Procedural sound without bloat:** Composing a musical loop strictly with Web Audio nodes eliminated audio file downloads while keeping playback smooth with proper gain ramps.
- **Pure-CSS product rendering:** Layering cylindrical shading, specular highlights, and dynamic CSS variables made flavor switching instant without swapping heavy PNG assets.
- **Accessible modal isolation:** Using native `inert` alongside a lightweight focus trap kept the pull-tab drawer keyboard-safe without external libraries.
- **Graceful progressive enhancement:** Building stacked fallbacks for narrow viewports and `prefers-reduced-motion` ensured the narrative reads cleanly in every browser configuration.

---

## Project Status & Future Improvements

**Current status:** Live, responsive, and deployed on GitHub Pages (`gh-pages`) with zero dependencies, zero external audio assets, and full desktop/mobile coverage.

**Planned improvements:**
- Additional **seasonal botanical flavors** with custom gradient can finishes and synth chord variations.
- Subtle **volume slider and mute persistence** across sessions using `localStorage`.
- Interactive **nutritional & ingredient drawer** accessible directly from the flavor stage.
- Expanded **keyboard arrow controls** for switching flavors without leaving the hero flow.
