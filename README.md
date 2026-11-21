# Target AU Pokémon TCG monitor

Checks Target (target.com.au) every 15 minutes, one second past each quarter hour, using GitHub Actions, for **Pokémon TCG card product** and posts to Discord. It works the same way as `jb-monitor` and `eb-monitor`.

- **Alerts**: an embed when a product is **newly listed**, comes **back in stock**, or goes from Coming soon to **now available**. Each one shows the price (with the was-price on sales), status and an image.
- **Live board**: one card for every product currently in stock, edited in place on every run, so you pin it once. A message holds 9 cards plus the header. When the count crosses 9, 19 and so on, the board is reposted, and you re-pin it.

## What it tracks

It watches Target's [Pokémon Cards category](https://www.target.com.au/c/toys/trading-card-games/pokemon-cards/W1852642). That category also has plush, sleeves and portfolios, so a product only counts as a card product when:

- its title says Pokémon **and** "TCG" or "Trading Card Game", and
- the title has no accessory word (sleeves, deck protector, portfolio, binder, toploader, pages, playmat, deck box, album, storage, protector).

"Sleeved Booster" still counts as cards. To also track the Pokémon accessories, set `INCLUDE_ACCESSORIES=true`. Plush and figures are never tracked.

| Status | Meaning on Target | Alerts? |
|---|---|---|
| 🟢 In stock | Any variation is in stock | yes |
| 🔵 Coming soon | Listed but marked coming soon | no (alerts "Now available" when it goes live) |
| ⚫ Sold out | Display-only, or dropped out of the category | no (alerts when it returns) |

Target's listing doesn't include stock counts, per-customer limits, release dates or set names, so none of these appear.

## Setup

1. **Create Discord webhooks.** Go to Channel settings → Integrations → Webhooks → New Webhook → Copy URL. You need one for alerts, for example `#target-alerts`. A second one for the board, for example `#target-stock`, is optional.
2. **Push this folder to its own public GitHub repo.** It must be public because the runs wait up to about 7 minutes each, which is around 20k runner-minutes a month. That's free on public repos only.
3. **Add the settings** under repo → Settings → Secrets and variables → Actions:

   | Kind | Name | Value |
   |---|---|---|
   | Secret | `DISCORD_WEBHOOK_URL` | Alerts webhook (required) |
   | Secret | `DISCORD_BOARD_WEBHOOK_URL` | Board webhook (optional) |
   | Variable | `DISCORD_PING` | `<@USER_ID>` or `<@&ROLE_ID>` (optional) |
   | Variable | `INCLUDE_ACCESSORIES` | `true` (optional) |
   | Secret | `TARGET_PROXY` | Fallback proxy, `host:port:user:pass` (optional; only used if Target blocks a direct request) |
4. **Start it.** Go to Actions → *Target Pokemon monitor* → Run workflow. The first run seeds the state without alerting and posts the board. Pin the board message. To preview an alert, run the workflow again with **Send a sample alert** ticked.

## How it works

- The category page is a Next.js page with the full product list embedded as JSON (`__NEXT_DATA__`): price, image, and an in-stock / coming-soon flag for each variation. The monitor makes one normal page request per check, plus one per extra page of 48 if the category grows. No API key, no login. Pages are requested gzipped: about 45 KB instead of 296 KB.
- **Direct first, proxy as fallback.** Each check connects to Target directly, which takes about a second. If that's blocked (HTTP 403/429, or a block page without the product data) or the connection fails, and `TARGET_PROXY` is set, it retries through the proxy and stays on it for the rest of that check. Residential proxies are slow (one measured at about 7 KB/s), so they're kept for when they're needed. Discord requests never use the proxy.
- Every request logs its route, time to respond, download time and size, so a slow route is obvious in the run log. The log also shows the proxy's host and the shape of the value (never the password), so a bad paste can be spotted.
- Manual runs have two test boxes: **no_proxy** (direct only, no fallback) and **proxy_only** (straight through the proxy).
- `state.json` remembers each product and its status, and is committed back only when something changes. Target removes sold-out items from the category, so a product that disappears is marked sold out and alerts again when it returns. If a check comes back empty, it's ignored rather than marking everything sold out.

## Running locally

```bash
python monitor.py --dry-run                            # fetch + print board JSON, no Discord, no state
python monitor.py --test-alert                         # send one sample alert (needs .env)
python monitor.py --loop 30 --state state.local.json   # near-live polling on an always-on machine
```

Loop mode refuses intervals under 5 seconds, backs off for up to 5 minutes on errors, and logs to `logs/polls.csv` and `logs/latency.csv`.

## Caveats

- **Akamai is the main risk.** Target sits behind Akamai. A normal request gets through today, but Akamai may start blocking GitHub's datacenter IPs. If it does, runs fail with "no `__NEXT_DATA__`" or an HTTP 403/429, and GitHub emails you. With `TARGET_PROXY` set, the check falls back to the proxy automatically; otherwise run it in loop mode from a home machine. The monitor doesn't try to get past bot checks.
- GitHub's scheduled runs are best-effort and occasionally late or dropped. GitHub also disables schedules in public repos after 60 days with no repository activity.
