# Photon Pounder

<a href="https://pnipper.github.io/dark-sky-notes/"><img src="docs/website-banner.png" width="100%" alt="Open the Photon Pounder website at pnipper.github.io/dark-sky-notes"></a>

Astrophotography website: photo gallery, a live sky-tonight forecast and a free newsletter club. **[Open the website →](https://pnipper.github.io/dark-sky-notes/)**

Shot from Greenville, South Carolina. Repo name kept as `dark-sky-notes` so existing links keep working.

## What's here

- `index.html` is the whole site in one page: hero, Sky tonight forecast, New moon guide, gallery, gear, about and footer.
- `images/hero/` holds the rotating home-page backgrounds; `images/gallery/` holds the gallery photos (1200 px wide web copies).
- **Sky tonight** gets live cloud cover, humidity, temperature, wind and sunset times from [Open-Meteo](https://open-meteo.com/), which is free and needs no API key. It defaults to Greenville, SC. Visitors can search a city or ZIP code or use their own location. Moon phase is calculated in the page.
- **New moon guide:** a beginner section on dark-sky windows. The next three new moons are worked out in the page (Meeus formula, accurate to about a minute), with six winter targets that reuse gallery photos. Update the `targets` list in that section as the seasons change.
- If the forecast can't be reached, the page falls back to clearly labelled sample conditions.
- **Join the club:** a free newsletter signup run by [beehiiv](https://www.beehiiv.com/) (publication *Photon Pounder*, free plan). The embedded form is the beehiiv loader script in the `#club` section. If an ad blocker hides it, the page shows a direct link to [photonpounder.beehiiv.com/subscribe](https://photonpounder.beehiiv.com/subscribe) instead. New members confirm by email, then get a welcome email.
- **Visitor counter:** [GoatCounter](https://www.goatcounter.com/) (account `photonpounder`), privacy-friendly with no cookies. The total shows in the footer.

## Hosting

The site is served with GitHub Pages from the `main` branch, root folder.

## Roadmap

1. ✅ Fill in the site: real photos, site name (Photon Pounder), gear, and contact via X and TikTok
2. ✅ Put it on the web: GitHub Pages (free) at https://pnipper.github.io/dark-sky-notes/ (custom domain later if wanted)
3. ✅ Join the club signup (beehiiv) and a visitor counter (GoatCounter)
4. Newsletter agent: monthly or weekly issue with events, moon phases, weather and short writings
5. Alerts: clear nights, aurora warnings, meteor shower peaks
