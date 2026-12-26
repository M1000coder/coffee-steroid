# ☕ Coffee Steroid

**Ratios, extraction and café costs in every cup.**

Twelve calculators with real formulas, live results, favourites, copyable summaries and JSON import/export — in one file that runs entirely in your browser. Built for home baristas and café lovers who want the number now, not another account.

![Coffee Steroid](assets/hero.svg)

## Try it

Open `index.html`, or use the live page: https://m1000coder.github.io/coffee-steroid/

Pick a tool, type your numbers, read the result. Star your favourites; they are remembered on this device only.

## The 12 tools

- **Brew ratio water** (g water)
- **Coffee for water** (g coffee)
- **Espresso yield** (g out)
- **Extraction yield** (%)
- **Caffeine estimate** (mg)
- **Beans monthly** (kg/month)
- **Cost per cup** (€/cup)
- **Café savings yearly** (€/year)
- **Grind retention waste** (g/week)
- **Cold brew concentrate** (ml)
- **Water temperature drop** (°C after pour)
- **Decaf blend** (g decaf)

## Honest limits

- Estimates from standard formulas and the assumptions shown in each field — verify critical values (safety, health, money) before acting.
- Nothing is uploaded: no account, no tracking, works offline after first load.
- Data lives in your browser's localStorage; export JSON to keep a copy.

## Run the tests

```bash
node tests/test.js
```
