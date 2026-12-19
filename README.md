# My Profile Card

An animated, responsive personal profile card built with HTML, CSS, JavaScript and Three.js.

🔗 **Live demo:** https://kishore-dev-96.github.io/My_Profile_card/

![Profile card preview](screenshot.png)

## About

A single-page profile card for **Middina Kishore**, a Software Engineer (Fresher) focused on Python, Cloud and AI. It combines a clean card interface with a live 3D background where each skill is represented by an orbiting orb.

This project was built with the help of OpenAI Codex as part of a front-end assignment.

## Features

- **Light/dark mode toggle** that follows the system preference, saves your choice and transitions smoothly
- **Three.js background** with a starfield and three orbiting skill orbs that change with the theme
- **Interactive skill chips** that expand to show related tools and sync with the 3D orbs on hover and focus
- **About, Projects and Experience tabs** with keyboard navigation
- **Project detail panels** for Career AI and ReconAI, with highlights, tech tags and live links
- **Download Resume** button
- **Save Contact** that downloads a `.vcf` vCard compatible with Google Contacts, Outlook and Apple Contacts
- **Copy Email**, **Say hello** and a **Share** modal with a QR code
- **Connect dock** with icon links to GitHub, LinkedIn, Email and Portfolio
- **Keyboard shortcuts:** `T` toggles the theme and `R` downloads the resume
- **Fully responsive** from 320px to 1920px, with a fallback gradient background if WebGL is unavailable

## Tech Stack

| Area | Technology |
|---|---|
| Structure | HTML5 |
| Styling | CSS3 (custom properties, Grid, Flexbox, animations) |
| Logic | Vanilla JavaScript (ES modules) |
| 3D graphics | Three.js (pinned CDN version) |
| Tooling | OpenAI Codex, Git, GitHub Pages |

## Getting Started

No build step or dependencies are needed.

**Option 1: Open directly**
1. Clone or download this repository.
2. Double-click `index.html` to open it in your browser.

**Option 2: Run a local server**
```bash
git clone https://github.com/Kishore-dev-96/My_Profile_card.git
cd My_Profile_card
python -m http.server 8000
```
Then open http://localhost:8000 in your browser.

## Project Structure

```
My_Profile_card/
├── index.html      # Markup, styles and scripts in one file
├── README.md
└── (resume PDF)    # Optional, used by the Download Resume button
```

## Customization

All editable content (name, role, skills, projects, experience, links and resume file name) lives in a single config object at the top of the script in `index.html`. Update the values there. No HTML changes are needed.

## Accessibility and Performance

- Semantic HTML, labelled controls, visible focus states and `aria-pressed`/`aria-expanded` states
- Respects `prefers-reduced-motion`
- Focus is trapped in dialogs and returned to the opening button
- Pixel ratio is capped and rendering pauses when the tab is hidden

## Testing

Manually tested for:
- Theme toggle in both directions, with persistence after refresh
- Layout at 360px, 768px and 1280px widths
- Resume download, Save Contact and Copy Email
- Project panels with mouse, touch and keyboard

## Author

**Middina Kishore**
Software Engineer (Fresher) | Python, Cloud & AI

- GitHub: [Kishore-dev-96](https://github.com/Kishore-dev-96)
- LinkedIn: [add your link]
- Email: middinakishoreyadav2005@gmail.com

## License

This project is open source and available under the [MIT License](LICENSE).
