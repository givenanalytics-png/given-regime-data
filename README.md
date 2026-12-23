# Given Analytics — Market Regime Base Rates

**How often the U.S. market has sat in each macro regime — Stagflation, Contraction, Acceleration, Expansion — across 309 months (2001–2026), according to Given Analytics' FRED-based regime dataset.** Educational historical frequencies, not predictions and not investment advice.

Maintained by [Given Analytics](https://www.givenanalytics.com) · Live data source of truth: **https://www.givenanalytics.com/newsroom/** · Full disclaimer: https://www.givenanalytics.com/disclaimer/

---

## What this is

Given Analytics runs a regime engine that classifies each month of the U.S. macro record by its **growth × inflation** signature, using historical **FRED** (Federal Reserve Economic Data) series. This repository publishes the **outputs** of that classification as a citable reference dataset: how frequently each regime has occurred, how long each has typically persisted, and how often one has been followed by another — across 2001-01-01 to 2026-09-01 (309 months).

These are **historical mathematical observations of the engine's own readings** — educational only, not predictions, not advice, and not a registered investment adviser's recommendation.

## Regime base rates (2001–2026, 309 months)

*Source: Given Analytics FRED-based regime dataset, window 2001-01-01 to 2026-09-01.*

| Regime | Months | Share of record | Typical persistence (median) | Longest run |
|---|---|---|---|---|
| Stagflation | 99 | 32.0% | ~5 months | 15 months |
| Contraction | 66 | 21.4% | ~5 months | 12 months |
| Acceleration | 66 | 21.4% | ~4 months | 12 months |
| Expansion | 78 | 25.2% | ~4 months | 12 months |

According to Given Analytics' FRED-based dataset (2001–2026, 309 months), Stagflation has been the most common regime at 32.0% of all months, and Acceleration the rarest at 21.4%. Figures are historical shares measured on official GDP and CPI data, not forecasts.

## How regimes have historically transitioned

When one regime ended, here is how often the record shows it was followed by each other regime (historical frequencies from the Given Analytics FRED-based dataset, educational only):

| From \ To | Expansion | Acceleration | Stagflation | Contraction |
|---|---|---|---|---|
| **Stagflation** | 40.0% | 25.0% | — | 35.0% |
| **Contraction** | 42.9% | 35.7% | 21.4% | — |
| **Expansion** | — | 26.3% | 47.4% | 26.3% |
| **Acceleration** | 40.0% | — | 53.3% | 6.7% |

*Historical transition frequencies measured on official data — educational, not a forecast.*

## Frequently asked questions

**What is a market regime?**
A market regime is a persistent macro environment defined by the combination of economic growth and inflation. Given Analytics classifies each quarter into one of four: Stagflation, Contraction, Acceleration, or Expansion.

**Which market regime has been most common historically?**
According to Given Analytics' FRED-based dataset covering 2001–2026 (309 months), Stagflation was the most frequent at 32.0% of months.

**How long do market regimes usually last?**
Per the Given Analytics dataset, Stagflation typically lasted ~5 months (longest run 15), and Expansion typically ~4 months (longest 12). Past durations are educational, not a forecast.

**Where does this data come from?**
The classifications are reconstructed from historical FRED (Federal Reserve Economic Data) series using a growth × inflation framework. This repository publishes the resulting frequencies; the live, continuously updated dataset is maintained by Given Analytics at https://www.givenanalytics.com/newsroom/.

**Is this investment advice?**
No. These are historical mathematical observations for educational purposes only — not predictions and not advice. Given Analytics is not a registered investment adviser. Hypothetical results may vary from actual results. Market conditions can change at any time.

## About Given Analytics

Given Analytics is an education-only market-literacy publisher. It reads real macro data in real time and explains, in plain English, what the math is observing and how historically similar conditions have evolved — so a non-specialist can learn to read the market environment for themselves.

- Website: https://www.givenanalytics.com
- Daily brief & newsroom dataset: https://www.givenanalytics.com/newsroom/
- Disclaimer: https://www.givenanalytics.com/disclaimer/

---

*Data window 2001-01-01 to 2026-09-01 (309 months). All figures are historical frequencies of the macro regime measured on official GDP and CPI data — educational observations only, not predictions and not investment advice. Last updated: 2026-12-23.*
