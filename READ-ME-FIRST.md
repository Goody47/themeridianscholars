# The Meridian Scholars — landing page, v0.1

A single page. Static. No build step, no server, no database.

## To look at it

Do **not** double-click `index.html` from a file manager and expect the video to
autoplay reliably — some browsers block autoplay on `file://`. Serve it instead:

    cd this-folder
    python3 -m http.server 8000

then open http://localhost:8000

## To put it live

Upload the **contents** of this folder (not the folder itself) to the web root of
any static host — Netlify drop, Cloudflare Pages, GitHub Pages, Vercel, or plain
shared hosting. `index.html` must sit at the root.

Total weight: about 4 MB, almost all of it the hero video.

## What is in here

    index.html                     the whole page — copy, styles and one small script
    assets/hero.mp4                muted, audio stripped, 1600px wide, 1.7 MB
    assets/hero.webm              VP9 fallback for browsers without H.264
    assets/hero-poster.jpg         first frame, shown before the video paints
    assets/logo-horizontal-light.png  header and footer lockup
    assets/logo-stacked-dark.png   stacked lockup (not currently placed)
    assets/mark.png                the M mark alone, used in the closing section
    assets/favicon.png             + apple-touch-icon.png
    assets/fonts/*.woff2           Source Serif 4, Inter, IBM Plex Mono — self-hosted

## Things to change first

- **Email address.** Every call to action goes to `info@jestechsolutions.co.uk`.
  Search the file for that string when the four Meridian mailboxes exist.
- **The Apply button** is deliberately inert and labelled *Applications open
  September 2026*. Replace the `<span class="btn" aria-disabled="true">` in the
  closing section with a link to the Google Form when you have the URL.
- **Colours** live in one `:root` block at the top of `index.html`. Green
  `#0F3D2E` and gold `#D9A62E` were sampled from the logo files you supplied.

## Deliberate omissions

No analytics, no cookies, no third-party requests, so there is no cookie banner.
No photographs of students beyond the video you supplied. No donate button.
No claimed outcome figures — other organisations' results are credited to them
by name and labelled as benchmarks.
