# sanctuary5studios.github.io
Official site for Sanctuary Five Studios, sanctuaryfivestudios.com.

Plain static HTML on GitHub Pages: no build step, no dependencies.

## Pages
- `index.html` Home (services overview, selected projects, how we work, solution finder)
- `software.html`, `ai.html`, `systems.html` Service pages
- `games.html` Sanctuary Five Studios Games (games & digital products division); `interactive.html` redirects here
- `snuggle-sanctuary.html` Snuggle Sanctuary project page
- `world-travel-adventures.html` World Travel Adventures game page (images in `img/world-travel-adventures/`)
- `snuggle-hollow.html` Snuggle Hollow game page (images in `img/snuggle-hollow/`); its hero is an illustrated, animated SVG valley that follows the visitor's time of day (styles under "Snuggle Hollow" in `assets/site.css`)
- `lab.html` Innovation Lab (project showcase with status filters)
- `about.html` About us
- `partnerships.html` Partnerships & Investment Enquiries (expression of interest only)
- `contact.html` Contact form
- `privacy-notice.html` Website privacy notice
- `testers.html`, `test/` Former Snuggle Sanctuary tester pages, now redirects to `snuggle-sanctuary.html` so old shared links still work
- `privacy.html`, `account-deletion.html` Snuggle Sanctuary policy pages
- `music-player-adventure/privacy/` Music Player Adventure (Android) privacy policy, linked from Google Play
- `paper-sanctuary/` Paper Sanctuary game page (images in `img/paper-sanctuary/`, taken from its Google Play listing)
- `paper-sanctuary/privacy/` Paper Sanctuary (Android, Google Play Games on PC, Windows) privacy policy, linked from Google Play and from the game's Settings
- `paper-sanctuary/terms/` Paper Sanctuary terms of service, linked from Google Play (trader status) and the privacy policy
- `apps/` Software overview: lists our own apps. Add new apps to the `SOFTWARE` list in the site generator so they appear here and in the Software menu
- `karaoke/` Sanctuary Five Studios Karaoke product page, with `privacy/`, `licence/`, `open-source/` and `how-we-built-it/`. The installer is hosted on GitHub Releases (tag `karaoke-v1.2.0`), not in this repository. The SmartScreen note on the product page is marked with an HTML comment for easy removal once the installer is code-signed
- `404.html`, `sitemap.xml`, `robots.txt`

## Shared code
- `assets/site.css` Design system (dark navy by default, light theme via the toggle)
- `assets/site.js` Interactions and enquiry delivery

## Security policy
Every page starts with a Content-Security-Policy `<meta>` tag (between the `<!-- security policy -->` comments), because GitHub Pages can't send security headers. It only allows this site's own files, Google Fonts, and form submissions to Formspree, and each page's inline scripts by their SHA-256 hash. If you add or change an inline `<script>`, or add a third-party script, image, font or form service, update that page's policy or the browser will block it. Check the browser console for "Content Security Policy" messages after any change.

## Enquiry forms
All forms send through one function in `assets/site.js`. Set `SITE_CONFIG.formEndpoint`
at the top of that file to a Formspree (or compatible) form URL, for example
`https://formspree.io/f/xxxxxxxx`. That URL is public by design, so it contains no secrets.
It is currently set to the Sanctuary Five Studios Formspree form. If it is ever emptied, forms fall back to opening the visitor's email app with the enquiry pre-filled.
