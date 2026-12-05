EVMOS website
=============

Files
- index.html            The whole website (single page app; pages use #hash links such as index.html#drivers)
- charge-animation.html Standalone HTML/CSS charging animation (also embedded in the home page)
- assets/               Logo and photos (img-d = EV drivers, img-i = charging station, img-s = solar station,
                        img-f = fleet, img-c = commercial space, img-a = solar aerial, img-n = dashboard,
                        img-b = battery storage, img-v = investors, img-h = home charger, img-m = mechanic,
                        img-w1..w4 = app screens)

Hosting
Upload the whole folder to any static host (Netlify, Vercel, GitHub Pages, cPanel). No build step or server
configuration is needed because pages use #hash links.
The site loads Google Fonts (Space Grotesk, IBM Plex Mono), so it needs an internet connection for the fonts.

Things to review before launch
- Phone number is hidden behind "Speak with EVMOS" buttons (search for the N variable in index.html).
- Hausa, Yoruba and Igbo translations (variable D in index.html) need review by native speakers.
  Only navigation, home headings and the footer are translated; other text stays in English.
- Station prices, plans, mechanic listings and dashboard figures are sample data from the app designs.
- Several photos were cropped from mockups and are low resolution: replace the files in assets/ with sharper
  originals (keep the same file names).
- No contact form yet: add one once a business email or form service is chosen.
