INTERACTIVE RANDOM CHALLENGE WHEEL
==================================

RUN IT
1. Extract this ZIP file.
2. Open index.html in a modern browser.
3. For installable PWA/offline support, host the folder on HTTPS or run a local server:
   - Open a terminal in this folder
   - Run: python -m http.server 8000
   - Visit: http://localhost:8000

FEATURES
- Three independent animated wheels (Element, Input, Annoyance Style)
- Random selection only after pressing each Spin button
- Twist Card random draw
- Editable team name and scoreboard
- Reset challenge
- Optional sound effects toggle
- Responsive layout for phones, tablets and desktops
- PWA manifest and service worker for install/offline caching when served over HTTPS or localhost

CUSTOMIZE
Edit the arrays near the top of app.js:
- wheelData.element
- wheelData.input
- wheelData.annoyance
- twists

TECH
HTML, CSS and vanilla JavaScript. No build step or package installation required.
