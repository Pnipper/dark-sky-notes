# Dark Sky Notes

Astrophotography website: gallery, live sky-tonight forecast, and a club newsletter.

"Dark Sky Notes" is a working title.

## What's here

- `index.html` is the whole site in one page: hero, Sky tonight forecast, gallery, gear, about and footer.
- **Sky tonight** gets live cloud cover, humidity, temperature, wind and sunset times from [Open-Meteo](https://open-meteo.com/), which is free and needs no API key. Visitors can search a city or ZIP code or use their own location. Moon phase is calculated in the page.
- If the forecast can't be reached, the page falls back to clearly labelled sample conditions.

## Hosting

The site is served with GitHub Pages from the `main` branch, root folder.

## Roadmap

1. Fill in the site: real photos, site name, gear and contact email
2. Put it on the web: GitHub Pages, then a custom domain
3. Join the club signup and a visitor counter
4. Newsletter agent: monthly or weekly issue with events, moon phases, weather and short writings
5. Alerts: clear nights, aurora warnings, meteor shower peaks
