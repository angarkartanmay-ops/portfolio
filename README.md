# Tanmay Angarkar | AI/ML Developer Portfolio

Personal portfolio showcasing AI/ML applications, agent systems, RAG pipelines, and evaluation tooling.

- **Live URL**: [https://tanmay-angarkar.vercel.app](https://tanmay-angarkar.vercel.app)
- **GitHub**: [@angarkartanmay-ops](https://github.com/angarkartanmay-ops)
- **LinkedIn**: [Tanmay Angarkar](https://www.linkedin.com/in/tanmay-angarkar-4b8a47319/)

---

## ✨ Features

- **Dynamic Three.js Particle Mesh**: Interactive 3D WebGL particle field that transforms geometry as you scroll between sections (torus knot, grid, wave, helix, galaxy).
- **Responsive Hero & Timeline**: Interactive scroll-driven career & education timeline with live spine fill and active state tracking.
- **Night-shore theme**: Deep navy, sand and aqua, set in Bricolage Grotesque and Geist. The beach photo blends into the page with `mix-blend-mode: lighten`, so its night sky becomes the page background.
- **Google Student Ambassador section**: The GSA RVCE community, the #TeamGemini AI Challenge and the monthly ambassador tasks.
- **Hackathons and stages**: wHACKiest 2026 at MSRIT, the Meta PyTorch OpenEnv finals, the Google Solution Challenge and the RVCE AI Expo.
- **Project Showcase**: Equal-weight project tiles for **GameGuide-AI**, **DeceptEnv** (with the live Hugging Face demo embedded), **Spillway**, **Newsmap**, **ClipDeck**, **FairScan**, **AgriScan360**, the **Kirana order bot** and **HunarPass**, each revealing details on hover or keyboard focus.
- **A Changelog About Section**: The About section is a `v19.2 changelog`, because a plain bio was deprecated.
- **Interactive Micro-Interactions**: 3D perspective card tilt, animated counters, smooth marquee ticker, live IST clock, and keyboard-accessible navigation.
- **Zero-Dependency Core**: Pure HTML5, modern CSS custom properties, and vanilla JS with Three.js via CDN.

---

## 🚀 Getting Started

To run locally:
```bash
# Clone the repository
git clone https://github.com/angarkartanmay-ops/portfolio.git
cd portfolio

# Open index.html directly or serve using any static server:
npx serve .
# or
python -m http.server 8000
```

---

## 🖼️ Photos

The portrait is embedded in `index.html` as an inline WebP. The beach photo lives in `assets/beach.webp` (desktop) and `assets/beach-sm.webp` (mobile). Boxes with a red and white striped border (`.slot`) mark where more photos will go; swap each `<figure class="slot">` for an `<img>` when the photo is ready. `assets/og.jpg` is the 1200x630 link-preview card used by LinkedIn, WhatsApp and Slack.

---

## 📦 Deployment

Deployed on Vercel as a static site from the `main` branch: [tanmay-angarkar.vercel.app](https://tanmay-angarkar.vercel.app). No build step; Vercel serves `index.html` and `assets/` as they are.
