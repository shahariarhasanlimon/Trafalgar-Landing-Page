# Trafalgar Landing Page — Tailwind CSS

Module 14 assignment: a fully responsive travel landing page built with Tailwind CSS.

> **Note on the Figma reference:** the provided Figma link requires a logged-in
> account to view, so I couldn't pull exact measurements, colors, or copy from
> it. Instead this is an original interpretation of a "Trafalgar-style" guided
> travel landing page — same kind of layout a real tour operator's marketing
> site would have (hero, featured trips, why-us, testimonials, CTA, footer),
> built from scratch with its own design system. If you *can* open the Figma
> file, it's worth a 10-minute pass to nudge spacing/colors/copy to match it
> more closely before you submit — the structure here makes that easy.

## What's inside

- `index.html` — the entire page (Tailwind via CDN + a small config block for
  custom colors/fonts, vanilla JS for the mobile menu, sticky nav, and
  scroll-reveal animation)
- No build step, no `node_modules` — open the file and it works

## Design system

- **Colors:** deep forest ink (`#14231C`), warm canvas cream (`#FBF7EE`), gold
  accent (`#C89B3C`), rust accent (`#A64B2A`), slate body text (`#2B2F2A`)
- **Type:** Fraunces (display/headings), Inter (body), JetBrains Mono
  (labels, route codes, eyebrows)
- **Signature motif:** journey cards styled like boarding-pass tickets, with a
  dashed perforation and a dotted "flight path" line used in the hero and
  route strip

## Run it locally

No install needed — just open `index.html` in a browser. If you want a local
dev server (nicer for live-reload while editing):

```bash
# Python
python3 -m http.server 8000

# or Node
npx serve .
```

Then visit `http://localhost:8000`.

## Deploy for the "Live Demo Link"

Easiest option is **GitHub Pages**:

1. Push this folder to a new GitHub repo
2. Repo → **Settings → Pages**
3. Under "Build and deployment", set **Source: Deploy from a branch**,
   branch `main`, folder `/ (root)`
4. Save — your live link will be
   `https://<your-username>.github.io/<repo-name>/`

## Submission checklist

- [ ] Push this project to a public GitHub repo
- [ ] Enable GitHub Pages (or deploy to Netlify/Vercel instead, if you prefer)
- [ ] Submit the **GitHub Repository Link** and the **Live Demo Link**

## Images

Photos are hotlinked from Unsplash (free to use, no attribution required
under the Unsplash License). Swap any `<img src="...">` for your own if
you'd rather self-host.
