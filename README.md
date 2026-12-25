<!-- Author: Samir Vijay Kumar · © 2026 Samir Vijay Kumar. All rights reserved. -->
# Brand Studio

An internal studio for a creative team that runs campaigns for several partner universities in India. It has brand kits with an India layer, brand checks that run while you design, one key visual adapted to every format, an admissions calendar, and a phone-friendly approval link for partner brand teams.

**Unofficial concept.** Not affiliated with, or endorsed by, Daskalos, Emeritus or any university. The universities, people and numbers in the prototype are fictional. No real logos or brand assets are used. Key visuals are drawn in code.

Concept, brand system, design and prototype by **Samir Vijay Kumar**.

## What's here

| Path | What it is |
|---|---|
| `showcase/` | The story page: `index.html`, `404.html`, `assets/` (screens, wireframes, resume) |
| `app/` | The working prototype: `index.html` |
| `.github/workflows/deploy.yml` | GitHub Pages deploy: the page at the site root, the prototype at `/app/` |

Plain HTML, CSS and JavaScript. No build step, no dependencies, no API keys.

## Preview locally

```sh
rm -rf _site && mkdir -p _site/app && cp -R showcase/. _site/ && cp -R app/. _site/app/ && python3 -m http.server 8765 --directory _site
```

Then open http://localhost:8765

## Prototype modes

- `app/`: full prototype. Built for laptop screens; phones get a simplified layout.
- `app/?embed=1`: used inside the story page, which drives it through `postMessage` (same origin only).
- `app/?view=1` to `7`: opens at that screen (calendar, brief, kits, studio, approvals, partner view, results).

## Rights

© 2026 Samir Vijay Kumar. All rights reserved. No licence is granted to copy, modify or redistribute this work.
