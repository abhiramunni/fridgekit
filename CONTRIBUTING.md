# Contributing

FridgeKit is a single self-contained HTML file — no build step.

1. Open `index.html` in a browser to try changes.
2. Keep storage numbers conservative and sourced from public food-safety guidance.
3. Run the QA suite before sending a change: `node qa-test.js`
   (needs jsdom; the app itself has zero dependencies).
4. No emoji in the UI; inline SVG and text only.
Storage numbers must stay conservative — when sources disagree, use the shorter time.
