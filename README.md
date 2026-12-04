# Photon Pounder

Astrophotography website: photo gallery and a live sky-tonight forecast. Live at **https://pnipper.github.io/dark-sky-notes/**

Shot from Greenville, South Carolina. Repo name kept as `dark-sky-notes` so existing links keep working.

## What's here

- `index.html` is the whole site in one page: hero, Sky tonight forecast, gallery, gear, about and footer.
- `images/hero/` holds the rotating home-page backgrounds; `images/gallery/` holds the gallery photos (1200 px wide web copies).
- **Sky tonight** gets live cloud cover, humidity, temperature, wind and sunset times from [Open-Meteo](https://open-meteo.com/), which is free and needs no API key. It defaults to Greenville, SC. Visitors can search a city or ZIP code or use their own location. Moon phase is calculated in the page.
- If the forecast can't be reached, the page falls back to clearly labelled sample conditions.

## Hosting

The site is served with GitHub Pages from the `main` branch, root folder.

## Roadmap

1. ✅ Fill in the site: real photos, site name (Photon Pounder), gear, and contact via X and TikTok
2. ✅ Put it on the web: GitHub Pages (free) at https://pnipper.github.io/dark-sky-notes/ (custom domain later if wanted)
3. Join the club signup and a visitor counter
4. Newsletter agent: monthly or weekly issue with events, moon phases, weather and short writings
5. Alerts: clear nights, aurora warnings, meteor shower peaks
