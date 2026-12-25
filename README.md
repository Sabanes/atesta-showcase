# Atesta

An iPhone app that finds the cheapest fuel near you in mainland Portugal, using official prices from DGEG, the national energy authority.

[App Store](https://apps.apple.com/pt/app/atesta-abastece-por-menos/id6825085982) · [Website](https://atesta.tsera.agency)

![Atesta App Store screenshots](images/atesta-app.jpg)

> This repo describes how Atesta works. The source code is private because it's a live product, but I'm happy to walk through it on a call.

## What it does

- Shows stations on a map and in a list, sorted by price or distance
- Charts each station's prices over 7, 30 or 90 days
- Sends price alerts, at most three a day
- Works out whether a cheaper station is worth the detour
- Shows the cheapest station nearby in a Home Screen widget
- Speaks Portuguese, English and Spanish

## How it works

1. Every 15 minutes, a Cloudflare Worker fetches the latest DGEG prices.
2. It saves only what changed to a D1 database.
3. It rebuilds the cached JSON that the app downloads.
4. When a price drops, it checks the alerts and notifies phones through Expo Push.

| Part | Built with |
|---|---|
| App | Expo, React Native, TypeScript, Expo Router, Reanimated, Skia |
| Backend | Cloudflare Workers, D1, Wrangler |
| Tests and tooling | Vitest, Bun, Biome |

## Decisions worth explaining

**Write only what changed.** The feed has about 14,000 prices, and saving them all every 15 minutes would far exceed the database's free daily limit. Each run compares the feed with the last known prices and writes only the differences. A test checks that an unchanged run stays within a fixed write budget.

**Keep location on the phone.** The app downloads the prices for one fuel and filters by distance on the device, so station searches never send your location to the server. Area alerts do need a location, so the server stores one rounded to about 1 km.

**Store prices as whole numbers.** 2.049 € is saved as 2049, which avoids decimal rounding errors when comparing prices.

**Build responses ahead of time.** The price lists are prepared when data changes, not on every request. If nothing is new, the phone gets a short "not modified" reply.
