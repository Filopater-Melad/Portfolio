Filopater Melad — Portfolio
Personal site for network, CCTV and IT work in Egypt. Arabic-first with a full English version, light and dark themes.
Live: https://filopater-melad.github.io/Portfolio/
Static HTML, CSS and vanilla JavaScript. No build step, no framework, no dependencies.
Structure
index.html        Home
services.html     Services
devices.html      Devices
404.html          Not found
src/css/          Stylesheets
assets/images/    Photos and preview image
assets/fonts/     Self-hosted fonts

Editing
Text — every element carries data-ar and data-en. Change both, never one.
Styles — src/css/mobile.css and src/css/split/. New rules must be scoped to @media (min-width:641px); mobile is fixed.
Images — drop into assets/images/ and reference with a relative path.
Language and theme are stored in the browser under filo-lang and filo-theme.
Deploy
Commit to main. GitHub Pages serves the repository root as-is. Refresh with a hard reload after deploying.
<sub>© 2026 Filopater Melad. All rights reserved.</sub>
