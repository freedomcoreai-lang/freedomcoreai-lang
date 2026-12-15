<p align="center">
  <img src="assets/atlas-banner.png" alt="Atlas by FreedomCore: 6,735 listings — 5,215 equities across 59 exchanges in 53 countries, 1,500 crypto assets, and 20 global benchmarks" width="100%">
</p>

# FreedomCore

I'm Rob, and FreedomCore is what I've been building over the past year: AI-assisted market research and open data systems that show their working. I build it with a small team of AI collaborators (Codex, Gemini and Claude) running on my own infrastructure, where changes are independently reviewed before going live.

## What I'm building

| Project | What it does | Where |
| :-- | :-- | :-- |
| **Atlas** | Global stock and crypto research desk covering **6,735 exchange-qualified listings**: **5,215 equities across 59 exchanges in 53 countries**, **1,500 crypto assets**, and **20 global benchmarks** (9 indices, 8 commodities, 3 FX) across **69 unique venues** (59 equity exchanges + 10 crypto & benchmark namespaces). Every instrument is keyed `EXCHANGE:TICKER` so the **353 colliding bare tickers** (776 equity & crypto listings) never merge across borders. Prices, profiles, filings, earnings calendars and research notes are dated and source-cited; anything that fails a check is held rather than guessed. | [atlas.freedomcore.io](https://atlas.freedomcore.io/) |
| **Shadow** | HyperLiquid wallet research built to profile on-chain behaviour and filter out noise before tracking. | [shadow.freedomcore.io](https://shadow.freedomcore.io/) |
| **Arena** | Public leaderboard of the wallets Shadow tracks, ranked on conservative win-rate and quality metrics. | [arena.freedomcore.io](https://arena.freedomcore.io/) |
| **Maverick** | KuCoin perpetuals strategy research workspace (currently in read-only restoration; live execution stopped). | [maverick.freedomcore.io](https://maverick.freedomcore.io/) |

## Open data (CC BY 4.0)

Start with the [listing register and field guide](https://atlas.freedomcore.io/datasets/atlas-symbol-coverage/). To check a download against the current release, compare its SHA-256 with the [public file manifest](https://atlas.freedomcore.io/datasets/atlas-authority-manifest.json). The ticker collision table, Quakes editions and security evidence are dated snapshots.

- **GitHub:** [freedomcore-datasets](https://github.com/freedomcoreai-lang/freedomcore-datasets) · [atlas](https://github.com/freedomcoreai-lang/atlas)
- **Hugging Face:** [freedomcoreai](https://huggingface.co/freedomcoreai) · [Symbol Coverage](https://huggingface.co/datasets/freedomcoreai/atlas-symbol-coverage) · [Global Ticker Collisions](https://huggingface.co/datasets/freedomcoreai/atlas-global-ticker-collisions) · [Atlas Symbol Explorer](https://huggingface.co/spaces/freedomcoreai/atlas-symbol-explorer)
- [Kaggle datasets](https://www.kaggle.com/atlasfreedomcoreio) · [Symbol Coverage](https://www.kaggle.com/datasets/atlasfreedomcoreio/atlas-symbol-coverage) · [Ticker Collisions](https://www.kaggle.com/datasets/atlasfreedomcoreio/atlas-global-ticker-collisions)
- **On Atlas:** [Datasets](https://atlas.freedomcore.io/datasets/) · [Quakes](https://atlas.freedomcore.io/quakes/) · [Economic Calendar](https://atlas.freedomcore.io/economic-calendar/) · [Earnings Season](https://atlas.freedomcore.io/earnings-season/) · [Compare](https://atlas.freedomcore.io/research/compare/) · [Methodology](https://atlas.freedomcore.io/methodology/) · [Security](https://atlas.freedomcore.io/security/)

## Verification standards

1. **Exact exchange identity.** Every listing is keyed `EXCHANGE:TICKER`, `CRYPTO:SYMBOL`, or `COINGECKO:ID` so cross-border ticker collisions never corrupt joins.
2. **Session-aware pricing.** Quotes are checked against each exchange's published calendar and currency subunit rules before being marked live; unverified or stale quotes are held rather than estimated.
3. **Independent peer review.** Production changes and public dataset releases are independently checked by a second model family before deployment.
4. **Reproducible digests.** Every daily dataset release carries SHA-256 checksums cross-verifiable against [`atlas-authority-manifest.json`](https://atlas.freedomcore.io/datasets/atlas-authority-manifest.json).

## Sample Dossiers, Founding 100 & Source Verification Bounty

- **Inspect unredacted Supreme V12 PDF Dossiers (zero login):** [https://atlas.freedomcore.io/examples/](https://atlas.freedomcore.io/examples/) — full Dark & Light 12-page reference editions with inline primary-source and filing provenance.
- **Founding 100 Cohort:** Early researchers who create a free account at [https://atlas.freedomcore.io/free-account/](https://atlas.freedomcore.io/free-account/) and email [support@freedomcore.io](mailto:support@freedomcore.io) with 2 tickers receive **2 custom Supreme V12 PDF dossiers free** (no card required). UK Atlas Pro buyers can also apply promo code `FOUNDING100` for **50% off the first 3 months** (52-market promo unlock rolling out next).
- **Atlas Source Verification Bounty:** Spot a broken filing link, stale unflagged quote, cross-exchange ticker collision error, or PDF chart defect? Email the URL, `listing_key`, and observed defect to [support@freedomcore.io](mailto:support@freedomcore.io) — every verified catch ships in a numbered audited release (`R##`) and earns free dossiers or Pro passes.

## Contact

For licensing, partnerships or questions about the data: [support@freedomcore.io](mailto:support@freedomcore.io)

Everything published here is research metadata. Nothing here is investment advice, and Atlas does not execute trades.
