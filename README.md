# NM. Roshaan Akther | Systems Engineer

A single-page portfolio for NM. Roshaan Akther, built for recruiters and hiring managers. Open to full-time AI Engineer, Systems Engineer, and Product Development roles worldwide.

## Open the page

No build step, no dependencies to install.

- Double-click `index.html`, or
- Serve the folder locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

Keep `index.html` and `roshaan_akther_headshot.jpg` together in the same folder. The photo is linked by filename, so moving only the HTML file will break the image.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole page: content, styles, and the two small scripts (scroll nav, photo lightbox) |
| `roshaan_akther_headshot.jpg` | Profile photo, shown in the hero and enlarged in the lightbox |

## What is on the page

- **Hero bento grid:** name, target roles, based/availability list, intro, photo, Email/LinkedIn/GitHub buttons, and Availability, Preferred countries, and Visa cells.
- **Skills:** Backend and APIs, AI and developer tools, Web, Engineering.
- **Experience:** openvoidnet LLC (Voidnet and VoidAI), and SN Constructions (IT Technician, Aug to Nov 2026).
- **Selected Work:** voidnet-cli, webpad, PurchAI, Quaxar (prototype), then university projects led by Roshaan Akther, including PurchAI and careconn.
- **Education:** ICST University Park (HND in IT, Feb 2025 to Dec 2026) and National School, Sammanthurai (GCE A/L, 2021 to 2023).
- **Writing:** Medium and openvoidnet Newsroom essays.
- **Contact:** personal email, LinkedIn, and GitHub only, by design.

## Design notes

- Inter font from Google Fonts, with system sans fallbacks when offline.
- White background, soft blue accents, blue underlined links, monochrome icons.
- Sticky navigation that reserves space at the top of the page, transparent at rest, with a blurred background, border, and shadow after scrolling on desktop. On mobile it is a centred bar without Education and Writing links, and the name is centred above a full-width photo.
- Clicking the photo opens a minimal lightbox. Close with the × button, a click outside the photo, or the Escape key.
- Mobile layout is fully reworked under 760px and 480px breakpoints. Desktop layout is unchanged by those rules.
- Written in first person. `openvoidnet` is always styled in lowercase. No em dashes.

## Editing

- Text, links, and styles are all in `index.html`. Search for the heading you want to change.
- To change the photo, replace `roshaan_akther_headshot.jpg` in the same folder. The page references it by filename in the hero and the lightbox.
- To add a CV download button, drop the PDF in this folder and link it from the hero buttons or the Contact panel.
- Keep facts verifiable. Do not add metrics, dates, or claims that are not sourced.

## Contact

- Email: roshaanakther.nrf@gmail.com
- LinkedIn: https://www.linkedin.com/in/roshaanakther
- GitHub: https://github.com/roshaan-akther
