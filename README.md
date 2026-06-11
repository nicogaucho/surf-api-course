# Surf API from Zero — Course Site

Interactive course-style webpage for the **Surf API from Zero** workshop guide
(Agüita House · Sustainability Lab · Las Palmas de Gran Canaria).

Build your own ocean-conditions web app with Claude Code: 17 lessons across
3 units, covering the full guide — toolkit setup, Claude Code basics, the
10 build steps, customization, debugging, and deployment.

## Run locally

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

No build step — plain HTML/CSS/JS static site, deployable as-is to Vercel,
Netlify, or GitHub Pages.

## Structure

```
index.html              page shell (sidebar, topbar, slide container)
template/template.css   styles (azure theme)
template/template.js    runtime: builds cover + lessons from course data
data/course-data.js     course metadata (units, lessons, colors)
content/surf-api.md     lesson bodies, split by <!-- slug: NN --> markers
assets/                 images + downloadable workshop guide PDF
```

## Credits

By **Nicola Gasparro** & **Vicente Matus** · Sponsored by IDeTIC · ULPGC.
Page template adapted from the inventor-loco course template.
