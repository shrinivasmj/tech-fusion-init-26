# Tech-Fusion: init()

An immersive, interactive welcome experience for the newly admitted BCA students of the **Department of BCA, GFGC Hubli**.

The project is a self-contained, single-file website built with HTML, CSS, and JavaScript. It presents a cinematic, cyber-themed introduction using animated typography, a live code-rain background, synthesized audio, and a simulated system-breach sequence before welcoming the new batch.

## Event Details

- **Department:** Department of BCA
- **Institution:** GFGC Hubli
- **Event date shown in the presentation:** 07-10-2026
- **Venue:** GFGC Hubli
- **Audience:** BCA freshers

## Features

- Single-file implementation — the complete website is contained in `index.html`.
- Responsive, full-screen presentation layout.
- Animated code-rain canvas and network-node background.
- Cinematic text reveals, glitch effects, and transitions.
- Interactive opening prompt: enter `welcome` to begin.
- Browser-generated sound effects and ambient audio using the Web Audio API.
- Sound toggle using the on-screen control or the `M` key.
- Presentation navigation using Space, Arrow Right, Enter (where applicable), or a click.
- Reduced-motion consideration for selected animations.

## Project Structure

```text
Tech-Fusion-init/
└── index.html
```

## Run Locally

No build process, package installation, or backend server is required.

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. Enter `welcome` in the opening prompt and press Enter.
4. Follow the on-screen instruction to continue through the presentation.

You can also use the VS Code **Live Server** extension if you prefer to preview the page through a local development server.

## Technologies Used

- HTML5
- CSS3 (animations, transitions, responsive styling)
- Vanilla JavaScript
- HTML Canvas API
- Web Audio API
- Google Fonts — JetBrains Mono

## Browser Notes

- Use a modern browser such as Google Chrome, Microsoft Edge, or Firefox.
- Audio starts after the first user interaction because browsers generally restrict autoplay.
- An internet connection is needed to load the JetBrains Mono font from Google Fonts. The page has system monospace font fallbacks.
- The experience is designed as a full-screen presentation; use a desktop or a mobile browser with sufficient screen space for the best experience.

## Deployment

This is a static website and can be hosted using GitHub Pages, Cloudflare Pages, or another static-site hosting service.

### GitHub Pages

1. Push `index.html` and this `README.md` to the root of a GitHub repository.
2. Open **Settings → Pages** in the repository.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and the `/ (root)` folder.
5. Save and wait for GitHub Pages to publish the site.

## Customization

The event text, date, venue, colors, and presentation sequence are defined in `index.html`. Edit the relevant HTML, CSS, and JavaScript in that file to customize the experience.

---

Created as an interactive welcome presentation for the BCA freshers of GFGC Hubli.
