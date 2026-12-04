# Hamlet HTML Page Standards

## Shared animated background

HTML pages should load `/hamlet-background.js` to use the animated network background shown on `/members.html`.

- Exclude the two landing pages: `/index.html` and `/app/hamlet/index.html`.
- Exclude `/login.html`, which uses its own photographic background.
- Keep authentication-gated pages on a plain white canvas without animated particle backgrounds, except `/directory.html` and `/members.html`, which retain their constellation backgrounds.
- Exclude all pages in `/app/public/`.
- `/members.html` retains its existing particles.js implementation; the shared script automatically skips that page.
- Keep the content panels readable and interactive above the background effect.

## Branding

Do not add a separate fixed `hamlet` title or badge. Retain each page's existing title and header branding without overlays or duplicates.

For every new page, set Hamlet wordmark links to `/app/public/dashboard.html` by default. The wordmark on `/app/public/dashboard.html` is the sole exception and must link to `/index.html`. Keep these destinations in the page markup so they work even when shared scripts are unavailable; `/hamlet-background.js` also enforces this routing on pages that load it.
