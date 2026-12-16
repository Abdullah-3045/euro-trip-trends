# Euro Trip trends

`trending.json` feeds the "Trending this week" places in the Euro Trip iPhone app.
A scheduled job refreshes it every week with restaurants, cafés and sweet spots that are newly going viral on TikTok.

The app reads it from:
https://raw.githubusercontent.com/Abdullah-3045/euro-trip-trends/main/trending.json

## Format

```json
{
  "version": 1,
  "updated": "YYYY-MM-DD",
  "cities": {
    "<city name, lowercase, e.g. barcelona or lisbon>": [
      {
        "id": "short-kebab-id",
        "name": "Place name",
        "kind": "restaurant | coffee | sweets",
        "area": "Neighbourhood",
        "address": "Street and number (optional)",
        "mustTry": "The dish people film",
        "why": "One or two sentences on why it is trending now",
        "price": 1,
        "queue": true,
        "bookAhead": false,
        "lat": 41.39,
        "lon": 2.16
      }
    ]
  }
}
```

The app matches a city by its key, ignoring case, accents, spaces and dashes, so cities that people add themselves
(for example "lisbon" or "paris") work too.
