# BTC/USD daily Coin Metrics mirror

Standalone repository for a daily, public BTC/USD reference-price CSV, sourced from Coin Metrics Community API (`btc` / `PriceUSD` / `1d`). The two-column `time,PriceUSD` CSV contains completed UTC days; values are not Bitstamp candles or live prices. The daily workflow runs at 13:17 UTC, tests the updater, commits revisions and deploys GitHub Pages. **A schedule is not proven until a `schedule` event has run and the live CSV advances.**

Download: https://al-munazzim.github.io/btc-usd-data/btc-usd.csv (available after Pages is enabled and deployed). The older fork URL https://al-munazzim.github.io/data/btc-usd.csv is not the maintained URL after migration.

Data attribution: Coin Metrics, Inc., [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Non-commercial use only. This independent mirror is not endorsed by Coin Metrics. No warranties of availability or freshness. Do not bundle this dataset in an MIT-licensed extension.

Run tests: `python3 -m unittest discover -s tests -v`. Manual update: `python3 scripts/update_btc_price.py --output docs/btc-usd.csv`. Manual runs do not establish that the schedule works. Check the latest completed day and scheduled run history before relying on freshness.
