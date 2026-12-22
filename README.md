# vd-monitor

Watches Vuja Dé stock across 16 retailers and posts to Discord when something new drops, restocks or gets marked down.

It runs on GitHub Actions every 30 minutes, so there's no server to keep running.

## What it pings

- **New stock**: a product that wasn't listed before
- **Restocks**: any size coming back in stock, with the sizes named
- **Price drops**: an in-stock product falling 10% or more. Small moves from exchange rates are ignored.

Each alert tags @everyone once per store, however many messages it takes. Status notices are posted without pinging anyone:

- a store that has been failing for 2+ hours, and again when it recovers
- a store locking behind a password (the official store does this before drops), and unlocking

## Stores

- **Shopify:** Adelaide Addition, Why are you here?, Refnet, Addicted Seoul, Mars, Plus81, Attic Sendai, Chinatown Country Club, In My Book Store, Cedarwood, Vuja De Official
- **Other sites:** Komune, BEAMS (Japan), Barneys Japan, Loftman, FFMT

## How it works

- Shopify stores are read through their `products.json` feed, which includes sizes, stock and prices.
- Other sites are scraped with a CSS selector per store, and recognize Japanese sold-out labels. If a site's layout changes and the selector stops matching, it falls back to links that mention Vuja Dé.
- What's been seen, what's in stock and each store's status are saved to `seen_products.json`, `stock_state.json` and `site_status.json`, which the workflow commits back after every run.
- A newly added store's first check only records what's already listed, so you don't get a flood of pings.
- If Discord is down or rejects a message, nothing is marked as sent, and it tries again on the next run.

## Run your own

1. Fork this repo.
2. In Discord, go to Server Settings > Integrations > Webhooks > New Webhook, and copy the webhook URL.
3. In your fork, go to Settings > Secrets and variables > Actions > New repository secret, and save the URL as `DISCORD_WEBHOOK_URL`.
4. Open the Actions tab and enable workflows (forks have them off by default). You can start a run by hand with "Run workflow".

To test locally without posting anything:

~~~bash
pip install beautifulsoup4 curl-cffi
python monitor.py
~~~

With no `DISCORD_WEBHOOK_URL` set, it's a dry run: it logs what it finds and sends nothing.

## Adding a store

Add an entry to `SITES` in `monitor.py`. For a Shopify store, point it at the brand's collection:

~~~python
{'name': 'Store Name', 'url': 'https://store.com/collections/vuja-de', 'type': 'shopify'},
~~~

For any other site, add a CSS selector that matches one product card:

~~~python
{'name': 'Store Name', 'url': 'https://store.com/brand/vuja-de', 'type': 'custom', 'css_selector': '.product-card'},
~~~

## Settings

At the top of `monitor.py`:

- `PRICE_DROP_THRESHOLD`: how big a markdown has to be to ping (default 10%)
- `FAILURE_ALERT_AFTER`: how long a store can fail before a warning (default 2 hours)
- `FORGET_MISSING_AFTER`: how long before a delisted product is dropped from the stock record (default 60 days)

The schedule is the `cron` line in `.github/workflows/main.yml`.

## License

MIT. See [LICENSE](LICENSE).
