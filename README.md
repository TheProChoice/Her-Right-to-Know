# Voice For Choice

Static educational website focused on women's health, reproductive rights, bodily autonomy and gender equality in Australia.

## Slogan
**Educate. Advocate. Empower. Support.**

## Features
- Fully responsive, mobile-friendly layout
- Sticky navigation with dropdowns
- Light / dark mode toggle (saved in localStorage)
- Simple site search overlay
- Expandable FAQ sections
- Filterable resource cards
- Quick-exit button on sensitive pages (Understanding Abortion, Get Help)
- Back-to-top button
- Accessible colour contrast and readable typography
- Medical / legal disclaimers throughout
- Custom logo provided by the project owner

## Colour palette
- Soft peach `#F5D5C3`
- Warm white `#FFFCF8`
- Light lavender `#E5DDF3`
- Sage green `#DCE8D8`
- Dusty pink `#E8CED3`
- Muted mauve `#9B829F`
- Deep plum (text) `#493D4D`

## Typography
- Headings: Lora
- Body / UI: DM Sans

## Pages
- Home
- Women's Health (topic overviews)
- Rights & Equality
- Understanding Abortion (detailed, with state law summary)
- Learn & Explore
- Donate & Support (links to verified charities)
- Get Help (filterable service directory)
- News & Articles
- About Us
- Contact

## Deploy to Netlify (recommended)

1. Create a free account at [netlify.com](https://www.netlify.com).
2. Drag and drop the entire folder onto the Netlify dashboard **or** connect a Git repository.
3. Netlify will publish the site and give you a public URL (e.g. `https://something.netlify.app`).
4. Optional: add a custom domain in Netlify settings.

### Alternative free hosts
- **Cloudflare Pages** — similar drag-and-drop or Git deploy.
- **GitHub Pages** — push the folder to a GitHub repo and enable Pages.

## Important notes
- This is an **educational demonstration**. It is not a medical or legal service.
- Contact form is front-end only (no backend). Connect a form service (Netlify Forms, Formspree, etc.) for production.
- Abortion law summaries and health content should be reviewed periodically against official sources.
- Charity links point to official external sites; this platform does not process donations.

## Local preview
Open `index.html` in a browser, or run a simple local server:

```bash
npx serve .
# or
python -m http.server 8000
```

---

Built as a complete static site ready for public upload.
