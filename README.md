<div align="center">

# TWM · Modern Insulation Technology — Company Website

**مؤسسة تقنية العزل الحديث · جدة**

A responsive, Arabic-first (RTL) website for an insulation and building-chemicals showroom in Jeddah, Saudi Arabia.

[**Live demo**](https://malek-alsawadi.github.io/twm-insulation-website/) · Built with HTML5 · CSS3 · Vanilla JavaScript · Zero dependencies

</div>

![Desktop — hero section](screenshots/desktop-hero.png)

## Overview

TWM is a real, family-run showroom that sells waterproofing, thermal insulation, epoxy and concrete-repair materials from brands such as Builchem, Sika and Fosroc. The goal of this project was to give the business a modern online presence that turns visitors into WhatsApp enquiries and quote requests, without any backend or paid services.

The whole site is a single, self-contained `index.html` file: no frameworks, no build step and no external libraries (only Google Fonts).

## Features

- **Arabic-first, fully RTL layout** using logical CSS properties, with typography built on the Cairo and Tajawal fonts.
- **Responsive design** from large desktops down to small phones (CSS Grid, `clamp()`, three breakpoints and a mobile navigation menu).
- **Animated hero illustration**: an isometric cross-section of roof insulation layers, generated in JavaScript as SVG and animated layer by layer.
- **Product catalogue with category filters**, rendered from a JavaScript data model, with hand-drawn SVG product artwork instead of image files.
- **Interactive insulation guide**: the visitor picks a problem (roof leak, heat, bathroom damp, cracked concrete…) and gets the recommended solution and materials.
- **Quote request form** with validation that builds a structured WhatsApp message and opens it directly, or copies it to the clipboard.
- **Live opening status**: the site reads the current time in Saudi Arabia (`Asia/Riyadh`) and shows whether the showroom is open now, with today's hours highlighted.
- **On-site assistant "Mu'een" (مُعين)**: an SVG mascot that shows short tips depending on the section in view and offers quick actions.
- **Scroll animations and counters** built with `IntersectionObserver`.
- **Accessibility details**: `aria` labels, `aria-live` updates and a `prefers-reduced-motion` fallback that turns all animation off.

## Screenshots

| Products & filters | Insulation guide |
| --- | --- |
| ![Products](screenshots/desktop-products.png) | ![Guide](screenshots/desktop-guide.png) |

<p align="center"><img src="screenshots/mobile.png" width="300" alt="Mobile view"></p>

## Tech stack

| Area | Used |
| --- | --- |
| Markup | Semantic HTML5, inline SVG symbols |
| Styling | CSS3: custom properties, Grid, Flexbox, `clamp()`, `backdrop-filter`, keyframe animations, `:has()` |
| Logic | Vanilla JavaScript (ES6+): data-driven rendering, event delegation, `IntersectionObserver`, `Intl` time zones, Clipboard API |
| Integration | WhatsApp click-to-chat links (`wa.me`) |
| Hosting | GitHub Pages |

## Project structure

```
twm-insulation-website/
├── index.html        # the complete website (markup, styles and scripts)
├── screenshots/      # images used in this README
└── README.md
```

## Run locally

No installation needed. Clone the repository and open `index.html` in any modern browser:

```bash
git clone https://github.com/malek-alsawadi/twm-insulation-website.git
cd twm-insulation-website
# then open index.html
```

## Author

**Malek Alsawadi** · Computer Engineering student, Ankara Yıldırım Beyazıt University

[LinkedIn](https://www.linkedin.com/in/malek-alsawadi) · [GitHub](https://github.com/malek-alsawadi)

---

<sub>Brand names and trademarks shown on the site belong to their respective owners. Content and contact details belong to TWM.</sub>
