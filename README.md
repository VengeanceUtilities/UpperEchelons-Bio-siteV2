<div align="center">

  <h1>⚡ Vengeance Utilities • Apps &amp; Website</h1>
  <p><strong>The landing page for Vengeance Desktop and Vengeance Player — quiet white, oversized type, smooth motion.</strong></p>

  <p>
    <a href="https://vengeanceutilities.de">
      <img src="https://img.shields.io/badge/Live_Site-vengeanceutilities.de-7b5cff?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Live Site">
    </a>
    <img src="https://img.shields.io/badge/Vengeance_Desktop-1.2.0-101014?style=for-the-badge&logo=windows&logoColor=white" alt="Vengeance Desktop 1.1.6">
    <img src="https://img.shields.io/badge/Vengeance_Player-5.3-3ddc84?style=for-the-badge&logo=android&logoColor=white" alt="Vengeance Player 5.3">
    <img src="https://img.shields.io/badge/License-GPL--3.0-blue?style=for-the-badge" alt="License">
  </p>

  <p>
    <img src="https://img.shields.io/badge/Stack-HTML5_%7C_CSS3_%7C_JS-f59e0b?style=flat-square" alt="Stack">
    <img src="https://img.shields.io/badge/Build-none-22c55e?style=flat-square" alt="No build step">
    <img src="https://img.shields.io/badge/Dependencies-0-6d6d77?style=flat-square" alt="Zero dependencies">
    <img src="https://img.shields.io/badge/Hosted_on-GitHub_Pages-181717?style=flat-square&logo=github" alt="GitHub Pages">
  </p>

</div>

---

### ✨ Overview

This site is one static page: no framework, no build step, no database. Everything lives in `index.html` — markup, CSS and JavaScript. It brings both apps together and sends visitors straight to the matching GitHub release.

- **🎧 Two apps, one story:** Vengeance Desktop (Windows x64) and Vengeance Player (Android) side by side, with feature lists and direct download buttons.
- **🌊 Motion that feels smooth:** headlines slide out of a mask, cards fade in with a stagger while scrolling, a feature marquee runs endlessly, the nav shrinks with a scroll progress bar, the app mock tilts with the pointer and drifts slightly on scroll.
- **📱 Fully responsive:** desktop split hero, a stacked tablet layout, and a mobile view where buttons wrap instead of squeezing.
- **🖼️ Real screenshots:** the player in the library and in fullscreen video mode with synced lyrics — compressed JPEGs so the page stays fast.
- **❓ Honest answers:** an FAQ about price, accounts, music sources, the SmartScreen warning and system requirements.
- **⭐ No fake numbers:** the star button in the nav loads the real GitHub star count and only shows the number from 10 stars up — below that it just says "Star".

---

### 🗂️ Page Sections

| Section | Anchor | Content |
| :--- | :--- | :--- |
| Hero | `#top` | oversized title, short pitch, download buttons, live desktop screenshot |
| Marquee | — | endless band of the core features |
| Apps | `#apps` | Vengeance Desktop 1.2.0 and Vengeance Player 5.3 as large cards |
| Features | `#features` | six cards: streaming without ads, DSP, gaming HUD, lyrics & video, Discord RPC, your own files |
| Screens | `#shots` | library view and fullscreen video mode |
| More | `#more` | Bluetooth Bridge, this website, GitHub profile |
| Download | `#download` | release card (free, open source, no account) and the "Latest Builds" list |
| FAQ | `#faq` | five expandable questions |
| Closing | — | "Press play.", buttons and social links |

---

### 🎨 Design System

Everything is driven by CSS variables in `:root` — change one value and the whole page follows:

| Variable | Value | Meaning |
| :--- | :--- | :--- |
| `--paper` | `#ffffff` | page background |
| `--ink` | `#101014` | text and dark surfaces |
| `--muted` | `#6d6d77` | secondary text |
| `--panel` | `#f4f4f6` | alternating section background |
| `--line` | `#e8e8ec` | borders and dividers |
| `--accent` | `#7b5cff` | violet accents (e.g. the dot in the title) |
| `--radius` | `28px` | card corner radius |
| `--ease` | `cubic-bezier(.16,1,.3,1)` | default easing for every movement |

**Type:** [Outfit](https://fonts.google.com/specimen/Outfit) for headings, [Inter](https://fonts.google.com/specimen/Inter) for body copy (both via Google Fonts).

---

### 🛠️ Tech Stack

| Area | Technology |
| :--- | :--- |
| Markup | HTML5, semantic sections, ARIA on the accordion and navigation |
| Styling | Modern CSS3: grid, flexbox, `clamp()`, custom properties, `backdrop-filter` |
| Motion | IntersectionObserver for scroll reveals, `requestAnimationFrame` for tilt and parallax, plain CSS transitions |
| JavaScript | Vanilla ES6+, no libraries |
| Assets | JPEG screenshots + PNG logo (about 400 KB total) |
| Icons | inline SVG, no icon font |
| Hosting | GitHub Pages with a `CNAME` for vengeanceutilities.de |

---

### 📂 Repository Structure

```text
├── index.html          # The whole landing page (markup, CSS and JS in one file)
├── assets/
│   ├── desktop.jpg     # Screenshot: library, right panel and player bar
│   ├── tv.jpg          # Screenshot: fullscreen video mode with lyrics
│   └── logo.png        # Logo and favicon
├── player.html         # Legacy page — kept around, linked from nowhere
├── CNAME               # vengeanceutilities.de
└── README.md           # This file
```

> `player.html` is the old site (the browser player). It is intentionally **not** linked and has no effect on the website — it just sits in the repo.


---

### ✏️ Customizing

| What | Where |
| :--- | :--- |
| Colors, radius, easing | `:root` at the top of the `<style>` block |
| Copy and headlines | directly inside the matching `<section>` |
| Download links | buttons use `releases/latest` — they always point at the newest build |
| FAQ | the `.q` list in `#faq` (add another `<div class="q">` for a new entry) |
| Screenshots | replace `assets/desktop.jpg` and `assets/tv.jpg`, keep the file names |
| Social links | the `.socials` block in the closing section |
| Version line in the hero | the `.meta` line ("Desktop 1.2.0 · Android 5.3 …") |

---

### 🔗 Links

- **Website:** [vengeanceutilities.de](https://vengeanceutilities.de)
- **Vengeance Desktop:** [repository](https://github.com/VengeanceUtilities/VengeanceDesktop) · [latest release](https://github.com/VengeanceUtilities/VengeanceDesktop/releases/latest)
- **Vengeance Player:** [repository](https://github.com/VengeanceUtilities/VengeancePlayer) · [latest release](https://github.com/VengeanceUtilities/VengeancePlayer/releases/latest)
- **Discord:** [discord.gg/GCU3SU5fKH](https://discord.gg/GCU3SU5fKH)
- **Instagram:** [@UpperEchelon.dev](https://www.instagram.com/UpperEchelon.dev)
- **YouTube:** [@UpperEcheloniVrx](https://www.youtube.com/@UpperEcheloniVrx)

---

<div align="center">
  <sub>Built with 💜 by <strong>UpperEchelon</strong> • <a href="https://vengeanceutilities.de">vengeanceutilities.de</a></sub>
</div>
