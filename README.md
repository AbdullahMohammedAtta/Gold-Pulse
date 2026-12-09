# GoldPulse

Live gold prices and a personal gold portfolio, in one Flutter app.

**Demo video:** ADD YOUR DEMO VIDEO LINK HERE

<p align="center">
  <img src="screenshots/homeD.jpeg" width="170" alt="Home, dark mode" />
  <img src="screenshots/chartD.jpeg" width="170" alt="Price chart" />
  <img src="screenshots/PorD.jpeg" width="170" alt="Portfolio" />
  <img src="screenshots/settingD.jpeg" width="170" alt="Settings" />
</p>

## Features

- Live gold prices for 24K, 22K, 21K and 18K, plus the ounce reference
- Currency switching (EGP by default) with every number converted
- Price charts over selectable ranges (fl_chart)
- Gold portfolio: add, edit and delete holdings (name, grams, karat, purchase cost)
- Automatic totals: weight, current value, cost, and profit or loss in money and percent
- Price alerts through local notifications
- Arabic and English, with RTL and LTR layouts
- Dark and light themes
- One hour local cache, so the app opens with numbers on a weak connection

## Tech stack

Flutter, flutter_bloc (Cubit), Dio, fl_chart, shared_preferences, flutter_local_notifications.

Data sources: `api.goldprice.dev` for prices (an optional `x-api-key` header is supported),
`open.er-api.com` for currency rates.

## How to run

```bash
git clone https://github.com/AbdullahMohammedAtta/Gold-Pulse
cd Gold-Pulse
flutter pub get
flutter run
```

An internet connection is needed for live prices. The portfolio and the settings work offline.

## Project structure

```
lib/
  core/         theme, storage, services (gold prices, charts, alerts)
  features/     gold_market, chart, portfolio, settings, lay_out
```

Each feature keeps its view, model and cubit together.
