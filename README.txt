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
The site loads Google Fonts (Manrope; the animation also uses IBM Plex Mono if installed), so it needs an internet connection for the fonts.

Things to review before launch
- Phone number is hidden behind "Speak with EVMOS" buttons (search for the N variable in index.html).
- Hausa, Yoruba and Igbo translations (variable D in index.html) need review by native speakers.
  Only navigation, home headings and the footer are translated; other text stays in English.
- Station prices, plans, mechanic listings and dashboard figures are sample data from the app designs.
- Several photos were cropped from mockups and are low resolution: replace the files in assets/ with sharper
  originals (keep the same file names).
- Contact form (page #contact, also on Home and Support) posts to Formspree (FORM_ENDPOINT in index.html).
  Send one real test from the live site and confirm it arrives. The public email is info@evmos.com.
- New wording from the redesign is mostly English only and needs adding to the D translations.
- Home and page headers now use photos full screen: supply originals at least 2400px wide.

Added in the elevate pass:
- Footer rebuilt in an Apple-style layout; page motion (hero settle, scroll drift, staged reveals).
- Home page "How a charge works": pinned, scroll-driven drawn animation (function flow in index.html).
- Search/sharing tags in <head>. Before launch, change og:image to the full address of assets/share.jpg
  (for example https://yourdomain.com/assets/share.jpg), otherwise link previews may not show the image.
- Privacy and Terms pages are not written yet and need legal review.

ChargePoint-style pass:
- Home page now runs: hero, audience selector, charging simulator, tabbed solution tiles, scroll story, Size your site, app, steps, contact.
- "Size your site" uses assumed usage per site type (see T in bindSize, index.html). Check these assumptions with your engineers before launch.
- Not added because there is no real content yet: customer logos, customer stories, headline statistics, certification badges. Add them when you have real ones.

Playbook:
- PDF: assets/EVMOS-Playbook-Solar-Powered-EV-Charging-Nigeria.pdf (page #playbook, home teaser, About menu, footer).
- To publish a new edition, replace the PDF with the same file name and update the page count, size and contents list (PBT) in index.html.
- Downloads are direct and not tracked. To collect emails first, route the button through the contact form or a form service.
