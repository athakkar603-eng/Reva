# Reva
Reva for ai studio

## Overview

Bilingual static website (**English** & **Gujarati**) for **Reva Women's Care & IVF Centre, Rajkot**, exported from `Reva-Premium-Netlify.zip` with all static pages, styles, scripts, fonts, images, motion assets, videos, hosting headers, and third-party license notices preserved intact.

- **Languages / Routes**:
  - `/` (`index.html`) — English entry page with `localStorage` (`reva-language`) redirect support for `/gu/`
  - `/en/` (`en/index.html`) — English page
  - `/gu/` (`gu/index.html`) — Gujarati page
- **Address**: Behind Khadi Bhavan, Anand Bunglow Chowk, Naval Nagar, Sardar Nagar, Rajkot, Gujarat 360004
- **Contact**: `+91 93130 51656`, `+91 73833 91914` · Instagram: `@reva_womens_care`
- **Clinical Team Featured**:
  - Dr. Jenil Manek Kansagara (Gynaecologist & Obstetrician — MBBS · DNB · DGO)
  - Dr. Kevin A. Kansagara (Laparoscopic Surgeon — DNB (Gynaecology))
  - Dr. Khayati Surve (Physiotherapist — Master in Physiotherapy)

---

## Repository Structure

```text
.
├── index.html                           # Root English entrypoint
├── en/index.html                        # Localized English route (/en/)
├── gu/index.html                        # Localized Gujarati route (/gu/)
├── _astro/                              # Compiled CSS & client-side JS bundle (2 files)
│   ├── index.reva-c6ab937c9a.css
│   └── Layout.astro_astro_type_script_index_0_lang.7bMQhL8U.js
├── fonts/                               # Self-hosted WOFF2 fonts (5 files)
├── images/                              # Photos, doctor portraits, illustrations, SVGs, QR/cards (106 files)
├── motion/                              # Animated WebPs, reduced-motion stills & hospital tour MP4 (14 files)
├── video/                               # Intro, operating theatre & family MP4 clips (5 files)
├── licenses/                            # Third-party notices & font/library licenses (8 files)
├── wg-preview.css                       # Proposal preview bar styles
├── wg-preview.js                        # Proposal preview countdown script
├── wg-preview-clock.txt                 # Proposal preview clock HEAD sync target
├── _headers                             # Cache-Control headers for /_astro/*
└── robots.txt                           # Search crawler directives
```

---

## Local Preview & Deployment

Because HTML pages reference root-relative paths (`/_astro/`, `/images/`, `/fonts/`, `/motion/`, `/video/`), serve the repository root over HTTP rather than opening files via `file://`:

```bash
# Using Node.js
npx serve .

# Or using Python
python -m http.server 8080
```

For static hosting (such as Netlify), set the **publish directory** to `.` with no build step required.
