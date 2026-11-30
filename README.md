<div align="center">

# NEWNIOM

### An independent digital studio

**Ideas into experiences.**

[![Website](https://img.shields.io/badge/Website-Live-7030A0?style=for-the-badge&logo=githubpages&logoColor=white)](https://newniom.github.io/Newniom/)
[![Newniom AI](https://img.shields.io/badge/Newniom_AI-Explore-536DFE?style=for-the-badge&logo=sparkles&logoColor=white)](https://newniom.github.io/ai-assistant-compare/)
[![License](https://img.shields.io/badge/License-All_Rights_Reserved-333333?style=for-the-badge)](#license)

*Technology · Creativity · Practical thinking*

</div>

---

## ✦ About Newniom

Newniom is an independent digital studio exploring technology, building practical digital products, and creating thoughtful media and learning experiences.

This repository contains the source code for the official Newniom website. It brings the studio's projects, capabilities, media work, and ways to connect together in one responsive experience.

**Live website:** https://newniom.github.io/Newniom/

## ✧ Explore the ecosystem

| Project | Description | Link |
|---|---|---|
| **Newniom AI** | An AI-powered device comparison experience for phones, laptops, tablets, and computers. | [Explore Newniom AI ↗](https://newniom.github.io/ai-assistant-compare/) |
| **Canvas** | A visual workspace concept for digital creators, bringing ideas, assets, and creative work into one focused space. | Featured on the website |
| **NEWSNIOM** | Newniom's technology and artificial intelligence media project, featuring video podcast episodes. | [YouTube ↗](https://youtube.com/@newniom) |
| **Canvas Pro** | The premium offering associated with the Canvas project. | Featured on the website |

## ✦ Website features

- **Responsive layout** — adapts to desktop, tablet, and mobile screens.
- **Liquid-glass inspired interface** — translucent surfaces, soft borders, blur, and a dark visual foundation.
- **Project showcase** — dedicated sections for Newniom initiatives and capabilities.
- **English and Persian comparison UI** — switch the comparison interface between EN and فارسی.
- **Newniom AI feature section** — an integrated studio feature card that introduces the standalone AI-powered device comparison experience.
- **NEWSNIOM episodes** — embedded YouTube video episodes.
- **Accessibility details** — semantic landmarks, keyboard focus styles, reduced-motion support, and descriptive labels.

## ✧ Newniom AI

The website includes a built-in device comparison interface and a separate shortcut to the standalone Newniom AI experience.

**[Launch Newniom AI Assistant Compare →](https://newniom.github.io/ai-assistant-compare/)**

The floating **Newniom AI** control is available from the website interface. Selecting it opens the AI comparison project in a new browser tab.

The embedded comparison interface sends comparison requests to the configured Cloudflare Worker endpoint:

```text
https://newniom-compare.newniom-com.workers.dev/compare
```

The browser-side website does not contain an AI provider secret key. Keep private credentials and provider API keys on the server side; never commit them to this repository.

## ✦ Tech stack

- **HTML5** — page structure and semantic content
- **CSS3** — responsive styling, visual effects, and motion
- **Vanilla JavaScript** — navigation, video embeds, language switching, and comparison UI
- **Cloudflare Workers** — backend endpoint used by the embedded comparison feature
- **Wikipedia API** — optional device thumbnail lookup
- **GitHub Pages** — static website hosting

No frontend framework or build step is required for the current website.

## ✧ Repository structure

```text
.
├── index.html       # Main website, styles, and client-side interactions
├── README.md        # Project documentation
└── favicon.svg      # Website icon (if included in the repository)
```

The page references some media assets hosted externally. Keep those asset URLs available, or download and serve the assets from the repository if you want the site to be fully self-contained.

## ✦ Run locally

Because this is a static website, you can open `index.html` directly in a browser.

For a local HTTP server, run:

```bash
python -m http.server 8000
```

Then visit:

```text
http://localhost:8000
```

Some browser features and external API requests may behave differently when the page is opened through a local file URL. Using a local server is recommended.

## ✧ Deploy with GitHub Pages

1. Push `index.html`, `README.md`, and the required assets to your GitHub repository.
2. Open **Settings → Pages** in the repository.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose the branch containing the website (usually `main`) and the root (`/`) folder.
5. Save and wait for GitHub Pages to publish the site.

The configured canonical website address is:

**https://newniom.github.io/Newniom/**

If you rename the repository or change the deployment URL, update the canonical URL, Open Graph metadata, and structured data inside `index.html`.

## ✦ Customization

### Change the accent color

The main visual theme is controlled by CSS custom properties near the beginning of the stylesheet:

```css
:root {
  --accent: #7030A0;
  --accent-light: #b58bd3;
  --accent-soft: rgba(112, 48, 160, .16);
}
```

### Change the Newniom AI destination

Search in `index.html` for:

```text
https://newniom.github.io/ai-assistant-compare/
```

Update the URL in the Newniom AI feature section and its navigation link if the standalone application moves.

### Change the comparison backend

The standalone comparison application defines its Cloudflare Worker endpoint in its own source code. Update that project if the backend changes.

## ✧ Connect

- **Website:** https://newniom.github.io/Newniom/
- **Newniom AI:** https://newniom.github.io/ai-assistant-compare/
- **Instagram:** https://instagram.com/newniom
- **YouTube:** https://youtube.com/@newniom
- **Telegram:** https://t.me/newniom
- **Email:** Newniom.com@gmail.com

## License

© Newniom. All rights reserved.

Unless a separate license is added to this repository, the source code and brand assets are provided for viewing and reference. Reuse, redistribution, or commercial use requires prior permission from Newniom.

