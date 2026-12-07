# Crypto liquidations, weekly

Weekly totals of liquidated leveraged positions on ten crypto exchanges, as published in the Charts liquidation report: https://chartsgg.com/liquidation-report

Each week runs Monday to Sunday, full days in UTC. A new week is added every Monday.

## Exchanges

Perpetual markets of Binance, Bybit, OKX, Hyperliquid, Gate, HTX, Bitfinex, Kraken, dYdX and Deribit. Other exchanges are not included, so the market-wide total is higher. The `exchanges_count` column shows how many of them are in a given week.

## Files

| File | One row per | Columns |
| --- | --- | --- |
| `data/weekly.csv` | week | `from`, `to`, `total_usd`, `long_usd`, `short_usd`, `count`, `exchanges_count`, `hours` |
| `data/weekly_by_exchange.csv` | week and exchange | `from`, `to`, `exchange`, `usd`, `count`, `long_count`, `short_count` |
| `data/weekly_by_asset.csv` | week and asset | `from`, `to`, `asset`, `long_usd`, `short_usd`, `count` |
| `data/daily.csv` | day | `date`, `long_usd`, `short_usd`, `count` |

- `from`, `to`, `date` – dates in UTC, `YYYY-MM-DD`. `to` is the last day of the week, inclusive.
- `*_usd` – liquidated size in US dollars, rounded to a dollar. `long_usd` is liquidated longs, `short_usd` is liquidated shorts, `total_usd` is their sum.
- `count` – number of liquidations. `long_count` and `short_count` split it by side.
- `hours` – hours of the week covered by the data, out of 168.
- `weekly_by_asset.csv` holds the 30 assets with the largest liquidated size in the week. Asset names are as reported by the exchanges.

`datapackage.json` describes the same files in Frictionless Data format.

## Method

- Totals are sums of hourly totals over the hours in the period. Each day runs from 00:05 to 00:05 UTC.
- Figures by asset are built from the individual liquidations listed in each hour, up to the 5,000 largest per hour.

The live pages with the same data: [weekly liquidation report](https://chartsgg.com/liquidation-report) and [crypto liquidations, last 24 hours](https://chartsgg.com/crypto-liquidations).

The same files are on Kaggle: [Crypto Liquidations Weekly: 10 Exchanges](https://www.kaggle.com/datasets/chartsgg/crypto-liquidations-weekly-10-exchanges).

## License and citation

The data is under [CC BY 4.0](LICENSE). It is free to use and quote with a link to https://chartsgg.com/liquidation-report

Source line: Charts, chartsgg.com/liquidation-report

Citation details are in `CITATION.cff`.
