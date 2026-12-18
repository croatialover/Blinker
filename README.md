# Blinker

Watches Facebook Marketplace for car listings, scores each one against the median price and mileage for its make and model, and sends a Telegram alert when something looks underpriced.

## Setup

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install playwright requests
playwright install chromium
```

`.env`:

```env
TELEGRAM_BOT_TOKEN=
TELEGRAM_CHAT_ID=
MARKETPLACE_QUERY=cars for sale
MARKETPLACE_LOCATION=
```

The first run opens Chromium. Log in to Facebook once and the session is kept in `profile/`.

## Run

```bash
python run.py        # scrape, score and alert on a loop
python -m core.main  # one cycle
python rescore.py    # rescore stored listings
```

A score of 25 or more sends an alert. Listings under $800 and dealer posts are skipped.
