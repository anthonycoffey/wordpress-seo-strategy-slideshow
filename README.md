# WordPress SEO Strategy — AI-Driven Content Operations

> A client pitch deck proposing an AI-driven SEO workflow for WordPress, built with [Reveal.js](https://revealjs.com).

**Live deck:** `https://anthonycoffey.github.io/wordpress-seo-strategy-slideshow/` *(available after GitHub Pages is enabled — see below)*

---

## What's in here

A single-file HTML presentation (`index.html`) that walks a client through:

1. **Part One — The WordPress plan.** How we'd use Claude Code + MCP to run ongoing SEO operations on the existing WordPress site.
2. **Part Two — The bigger question.** What an AI-native content stack looks like, and whether migrating off WordPress makes sense.
3. **Part Three — Three paths.** From lowest-risk (stay on WordPress, add AI ops) to highest-ceiling (full replatform), with a clear recommendation.

18 slides, ~15 minute pitch.

---

## Viewing the deck

### Option A — Open locally
Just double-click `index.html`. It loads all dependencies (Reveal.js 5.2.1, Google Fonts) from CDN, so no build step.

### Option B — Deploy to GitHub Pages (recommended)
The repo includes a GitHub Actions workflow that auto-deploys on every push to `main`.

**One-time setup:**

1. Go to **Settings → Pages** in this repo
2. Under **Build and deployment → Source**, select **GitHub Actions**
3. Push any commit to `main` — the workflow runs automatically
4. Your deck will be live at `https://<username>.github.io/wordpress-seo-strategy-slideshow/`

### Option C — Local dev server
If you want hot reload while editing:

```bash
npx serve .
# or
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

---

## Keyboard shortcuts (during presentation)

| Key | Action |
|-----|--------|
| `→` / `Space` | Next slide |
| `←` | Previous slide |
| `F` | Fullscreen |
| `S` | Speaker notes view |
| `Esc` / `O` | Slide overview |
| `B` / `.` | Pause (black screen) |
| `?` | All shortcuts |

To print to PDF: add `?view=print` to the URL and use the browser's Print dialog → Save as PDF.

---

## Customizing for a specific client

All branding lives at the top of the `<style>` block in `index.html`:

```css
:root {
  --ink: #0f1014;          /* Near-black body text */
  --paper: #f5f1e8;        /* Warm off-white background */
  --accent: #c8412b;       /* Terracotta accent — change to match client brand */
  --moss: #3d4a2a;         /* Secondary accent */
  --gold: #b8912b;         /* Tertiary accent */
}
```

**Common edits:**

- **Client name:** search for "your site" / "your team" and replace
- **Logo:** slide 1 top-right currently shows "No. 01 / 2026" — swap for a logo
- **Real numbers:** slide 3's stats ("24/7 / 1 wk / 100%") should be replaced with audit findings once you've run one
- **Brand color:** change `--accent` to the client's primary brand color

---

## Tech notes

- **Reveal.js 5.2.1** (current stable as of April 2026)
- No build step — pure HTML/CSS/JS, all dependencies from CDN
- Fonts: Fraunces (display serif), Inter Tight (body), JetBrains Mono (code)
- Designed at 1400×900, scales to any viewport

---

## License

Private / client-facing material. Do not redistribute without permission.
