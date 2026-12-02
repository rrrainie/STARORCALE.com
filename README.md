# Star Oracle
An experimental interface: explore a night sky, find your own star from your birthday, then draw tarot cards.

Run: use GitHub Pages, or `python3 -m http.server` in this folder (avoid double-clicking index.html).

Files: astro.js (Sun/Moon/Rising maths, no library), tarot.js (22 Major Arcana, SVG art), script.js (sky, states, interaction), style.css, index.html.
Swap in real card images: set `image: "images/major_0.jpg"` on an entry in TAROT (tarot.js).

API: Open-Meteo Geocoding (city -> lat/lon/time zone). Falls back to a built-in city list when offline.
Moon/Sun formulas: Meeus, "Astronomical Algorithms" (low-precision). Entertainment only; constellations are stylised.
