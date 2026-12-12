# Turgor · app da fazenda com agente de IA

Static site and free farm app served by GitHub Pages.

| Path | What it is |
|---|---|
| `/` | Site in Portuguese |
| `/en/` | Site in English |
| `/app/` | Free farm app (Portuguese and English, `?lang=pt` or `?lang=en`) |
| `/es/`, `/fr/` | Redirect to the English site |

## Free app (`app/index.html`)

One HTML file, no server and no sign-up. Data stays in the browser (IndexedDB); users can download and restore a JSON copy.

- **Field boundaries:** tap a field and the app segments it on the clearest recent Sentinel-2 L2A image (NDVI, B11 and B02, region growing from the tapped point), or draw the corners by hand.
- **NDVI history:** 12 months of Sentinel-2 scenes per field; scenes with more than 10% cloud, shadow or no data over the field (SCL classes 0, 1, 3, 8, 9, 10) are dropped. Tap a point to show that date's NDVI map.
- **Rain and forecast:** last 7 and 30 days, 7-day forecast, at the field centre.
- **Field notes:** text, photo (resized on the device) and GPS position, linked to the field it falls in.
- **Rotation and growth stage:** seasons per field for 12 crops; stage estimated from the share of the entered cycle for soybean, corn, wheat, rice and beans, plus degree days (base 10 °C) and rain since sowing, with a warning when the flowering and grain-fill phase has had less than 20 mm in 14 days.

Data sources, all called from the browser: Sentinel-2 L2A via the Microsoft Planetary Computer STAC and data APIs; Open-Meteo forecast, archive and geocoding APIs; Esri World Imagery as the base map.

Charts on the site come from the October 2026 startup report; the field and stress-map imagery is illustrative.
