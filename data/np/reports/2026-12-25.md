# Net Pressure (TP) — Cohort Snapshot

**Generated:** 2026-12-25T21:24:06.687Z
**As-of:** 2026-12-25

Formula:

```
Net Pressure = (Unlocks + Treasury Sells) − (Buybacks + Burns + Treasury accumulation + Net staking lockups)
```

Coverage is per-protocol. Components without an on-chain source contribute zero and are flagged `verification: n/a` in the component table for that protocol.

Unlocks are **sell-probability weighted** (team 0.10, foundation/emissions 0.30-0.40, airdrop 0.20) so scheduled vesting that is mostly re-staked does not overstate market pressure. Gross (100% sell-through) net pressure is carried alongside as `net_pressure_usd_gross`. HM is unaffected — it uses gross 24mo unlocks for Adjusted MCap.

## Hyperliquid (HYPE)

**Price:** $69.50    **Circulating:** 617.40M HYPE    **AF balance:** 50.55M HYPE    **Total staked:** 438.21M HYPE (71.0% of circ)

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | 1/1d | 0 | 15.2K | 🟢 −162.5K HYPE | −$11.29M | today @ $69.50 | -0.0163% |
| 7d | 7/7d | 0 | 80.4K | 🟢 −3.91M HYPE | −$271.43M | today @ $69.50 | -0.3905% |
| 30d | 30/30d | 17.45M | 335.7K | 🟢 −1.09M HYPE | −$75.72M | today @ $69.50 | -0.1089% |
| 90d | 90/90d | 52.34M | 789.6K | 🟢 −1.76M HYPE | −$122.44M | today @ $69.50 | -0.1762% |

Sign convention: positive = supply hitting market (net seller); negative = protocol absorbing more than it emits (net buyer). 🟢 = net buyer, 🔴 = net seller.

### Component coverage

| Component | Source | Verification | Note |
|---|---|---|---|
| unlocks | scripts/onchain/hype/tokenomics.js | onchain_equivalent | TP weights scheduled unlocks by sell-probability (team mostly re-stakes). HM uses gross. future_emissions is tagged foundation=0.40 since community rewards sell more than pure foundation treasury. |
| buybacks | data/onchain/hype-af/buybacks.json | onchain |  |
| burns | — | n/a | HYPE does not burn |
| treasury_accumulation | — | n/a | AF is buyback_wallet not treasury_wallet — already counted as buybacks |
| treasury_sells | — | n/a | AF only buys |
| net_staking_lockups | data/onchain/hype/staking.json | onchain | Net daily lockup = today's total_staked_tokens − yesterday's (delegations minus undelegations). Recomputed at compute time from the snapshot column, since the stored delta_tokens field is corrupted by intra-day cron re-runs (each hourly write overwrites today's row, so its persisted delta becomes intra-day flux instead of day-over-day). |

### Recent daily series (last 14 days)

| Date | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) |
|---|---|---|---|---|
| 2026-12-12 | 0 | 11.6K | −11.6K | −$805.7K |
| 2026-12-13 | 0 | 13.4K | −96.6K | −$6.71M |
| 2026-12-14 | 0 | 6.8K | −6.8K | −$472.6K |
| 2026-12-15 | 0 | 6.4K | −378.0K | −$26.27M |
| 2026-12-16 | 0 | 9.9K | −9.9K | −$686.1K |
| 2026-12-17 | 0 | 6.2K | −6.2K | −$432.7K |
| 2026-12-18 | 0 | 3.6K | −108.3K | −$7.53M |
| 2026-12-19 | 0 | 6.7K | −3.30M | −$229.02M |
| 2026-12-20 | 0 | 451 | −98.8K | −$6.87M |
| 2026-12-21 | 0 | 1.0K | −1.0K | −$73.0K |
| 2026-12-22 | 0 | 12.0K | −12.0K | −$836.6K |
| 2026-12-23 | 0 | 22.9K | −224.5K | −$15.61M |
| 2026-12-24 | 0 | 22.0K | −111.3K | −$7.73M |
| 2026-12-25 | 0 | 15.2K | −162.5K | −$11.29M |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-29 | 7.53M | $523.43M |
| 2027-01-06 | 9.92M | $689.21M |
| 2027-01-29 | 7.53M | $523.43M |
| 2027-02-06 | 9.92M | $689.21M |
| 2027-03-01 | 7.53M | $523.43M |
| 2027-03-06 | 9.92M | $689.21M |
| 2027-03-29 | 7.53M | $523.43M |
| 2027-04-06 | 9.92M | $689.21M |


---

## Aave (AAVE)

**Price:** $94.25    **Circulating:** 0 AAVE    **AF balance:** 0 AAVE    **Total staked:** 0 AAVE

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 AAVE | $0 | today @ $94.25 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | 🟢 −11.7K AAVE | −$1.10M | today @ $94.25 | 0.0000% |
| 30d | ⚠ 1/30d partial | 0 | 6.7K | 🟢 −33.1K AAVE | −$3.12M | today @ $94.25 | 0.0000% |
| 90d | ⚠ 1/90d partial | 0 | 6.7K | 🟢 −101.4K AAVE | −$9.55M | today @ $94.25 | 0.0000% |

Sign convention: positive = supply hitting market (net seller); negative = protocol absorbing more than it emits (net buyer). 🟢 = net buyer, 🔴 = net seller.

### Component coverage

| Component | Source | Verification | Note |
|---|---|---|---|
| unlocks | — | n/a | No team vesting active; 99.9% circulating |
| buybacks | data/onchain/aave/buybacks.json | onchain_aggregate | ALL AAVE inflows to Collector — dominated by CoW-routed TokenLogic buybacks but may include non-buyback deposits |
| burns | — | n/a | AAVE does not burn |
| treasury_accumulation | — | n/a | Collector inflows already counted as buybacks; double-counting avoided |
| treasury_sells | — | n/a | Collector mostly accumulates; rare outflows uncategorized for now |
| net_staking_lockups | data/onchain/aave/staking.json | onchain | stkAAVE.totalSupply() snapshotted daily, diffed day-over-day |

### Recent daily series (last 14 days)

| Date | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) |
|---|---|---|---|---|
| 2026-11-21 | 0 | 0 | −20.7K | −$1.95M |
| 2026-11-25 | 0 | 0 | 0 | $0 |
| 2026-11-26 | 0 | 0 | 0 | $0 |
| 2026-11-27 | 0 | 0 | 0 | $0 |
| 2026-11-28 | 0 | 0 | −7.3K | −$691.4K |
| 2026-11-29 | 0 | 0 | −1.2K | −$108.5K |
| 2026-12-04 | 0 | 6.7K | −6.7K | −$628.9K |
| 2026-12-06 | 0 | 0 | −5.9K | −$560.5K |
| 2026-12-10 | 0 | 0 | 0 | $0 |
| 2026-12-13 | 0 | 0 | 0 | $0 |
| 2026-12-16 | 0 | 0 | −270 | −$25.4K |
| 2026-12-22 | 0 | 0 | −11.7K | −$1.10M |
| 2026-12-23 | 0 | 0 | 0 | $0 |
| 2026-12-24 | 0 | 0 | 0 | $0 |


---

## Sky (SKY)

**Price:** $0.04    **Circulating:** 0 SKY    **AF balance:** 0 SKY    **Total staked:** 0 SKY

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 SKY | $0 | today @ $0.04 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | 🟢 −17.28M SKY | −$750.7K | today @ $0.04 | 0.0000% |
| 30d | ⚠ 0/30d partial | 0 | 0 | 🟢 −122.33M SKY | −$5.31M | today @ $0.04 | 0.0000% |
| 90d | ⚠ 0/90d partial | 0 | 0 | 🟢 −250.96M SKY | −$10.90M | today @ $0.04 | 0.0000% |

Sign convention: positive = supply hitting market (net seller); negative = protocol absorbing more than it emits (net buyer). 🟢 = net buyer, 🔴 = net seller.

### Component coverage

| Component | Source | Verification | Note |
|---|---|---|---|
| unlocks | — | n/a | 98.9% circulating; no remaining schedule |
| buybacks | data/onchain/sky/sbe-burns.json | onchain | SBE / MCD_FLAP burns to 0x0. Currently zero (Phase 1 bypass). Will become non-zero when ABC fill threshold ($150M) is reached. |
| burns | — | n/a | For SKY, burns and buybacks are the same thing (SBE IS the burn engine); counted once under buybacks |
| treasury_accumulation | — | n/a | ABC fill — contract address still TBD via ChainLog. Will track when discovered. |
| treasury_sells | — | n/a |  |
| net_staking_lockups | data/onchain/sky/lockstake.json | onchain | SKY.balanceOf(LockStakeEngine) daily Δ. ~10B SKY currently locked. |

### Recent daily series (last 14 days)

| Date | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) |
|---|---|---|---|---|
| 2026-11-19 | 0 | 0 | −3.71M | −$161.3K |
| 2026-11-21 | 0 | 0 | 0 | $0 |
| 2026-11-25 | 0 | 0 | 0 | $0 |
| 2026-11-26 | 0 | 0 | −7.43M | −$322.9K |
| 2026-11-27 | 0 | 0 | 0 | $0 |
| 2026-11-28 | 0 | 0 | 0 | $0 |
| 2026-11-29 | 0 | 0 | 0 | $0 |
| 2026-12-06 | 0 | 0 | −73.62M | −$3.20M |
| 2026-12-10 | 0 | 0 | 0 | $0 |
| 2026-12-13 | 0 | 0 | −10.71M | −$465.1K |
| 2026-12-16 | 0 | 0 | −13.29M | −$577.3K |
| 2026-12-22 | 0 | 0 | 0 | $0 |
| 2026-12-23 | 0 | 0 | −17.03M | −$739.7K |
| 2026-12-24 | 0 | 0 | −252.9K | −$11.0K |


---

## Lighter (LIT)

**Price:** $2.61    **Circulating:** 0 LIT    **AF balance:** 0 LIT    **Total staked:** 0 LIT

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 LIT | $0 | today @ $2.61 | 0.0000% |
| 7d | ⚠ 4/7d partial | 0 | 172.9K | 🟢 −172.9K LIT | −$430.3K | per-day (100%) | 0.0000% |
| 30d | 27/30d | 0 | 2.46M | 🟢 −2.46M LIT | −$5.44M | per-day (100%) | 0.0000% |
| 90d | 87/90d | 0 | 4.91M | 🟢 −4.91M LIT | −$13.11M | per-day (100%) | 0.0000% |

Sign convention: positive = supply hitting market (net seller); negative = protocol absorbing more than it emits (net buyer). 🟢 = net buyer, 🔴 = net seller.

### Component coverage

| Component | Source | Verification | Note |
|---|---|---|---|
| unlocks | — | n/a | Pre-cliff (Dec 22 2026) — no team unlocks. Tokenomics module pending. |
| buybacks | data/onchain/lit/buybacks.json | proxy | DL holdersRevenue proxy ($ ÷ daily price → estimated LIT bought). Direct zkLighter trade feed pending a Lighter API key — will upgrade to onchain when available. |
| burns | — | n/a | Unknown — verify whether Lighter burns vs holds after API key obtained |
| treasury_accumulation | — | n/a | L2 protocol accounts not yet discovered |
| treasury_sells | — | n/a |  |
| net_staking_lockups | — | n/a | LIT L2 staking contract not yet identified |

### Recent daily series (last 14 days)

| Date | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) |
|---|---|---|---|---|
| 2026-12-09 | 0 | 61.1K | −61.1K | −$113.2K |
| 2026-12-10 | 0 | 57.2K | −57.2K | −$113.2K |
| 2026-12-11 | 0 | 40.8K | −40.8K | −$79.9K |
| 2026-12-12 | 0 | 22.4K | −22.4K | −$41.9K |
| 2026-12-13 | 0 | 22.7K | −22.7K | −$45.0K |
| 2026-12-14 | 0 | 39.7K | −39.7K | −$82.8K |
| 2026-12-15 | 0 | 56.5K | −56.5K | −$112.5K |
| 2026-12-16 | 0 | 35.9K | −35.9K | −$77.4K |
| 2026-12-17 | 0 | 52.0K | −52.0K | −$120.4K |
| 2026-12-18 | 0 | 40.4K | −40.4K | −$97.5K |
| 2026-12-19 | 0 | 41.9K | −41.9K | −$106.1K |
| 2026-12-20 | 0 | 38.5K | −38.5K | −$100.5K |
| 2026-12-21 | 0 | 36.9K | −36.9K | −$91.4K |
| 2026-12-22 | 0 | 55.5K | −55.5K | −$132.3K |


---

## Morpho (MORPHO)

**Price:** $1.56    **Circulating:** 0 MORPHO    **AF balance:** 0 MORPHO    **Total staked:** 0 MORPHO

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 202.7K | 0 | 🔴 +97.4K MORPHO | +$151.9K | today @ $1.56 | 0.0000% |
| 7d | ⚠ 0/7d partial | 1.42M | 0 | 🔴 +681.5K MORPHO | +$1.06M | today @ $1.56 | 0.0000% |
| 30d | ⚠ 0/30d partial | 6.08M | 0 | 🔴 +2.92M MORPHO | +$4.56M | today @ $1.56 | 0.0000% |
| 90d | ⚠ 0/90d partial | 19.24M | 0 | 🔴 +8.96M MORPHO | +$13.98M | today @ $1.56 | 0.0000% |

Sign convention: positive = supply hitting market (net seller); negative = protocol absorbing more than it emits (net buyer). 🟢 = net buyer, 🔴 = net seller.

### Component coverage

| Component | Source | Verification | Note |
|---|---|---|---|
| unlocks | data/onchain/proxy/morpho/unlocks.json | proxy | Editorial schedule transcribed from defillama.com/unlocks/morpho (2026-05-29) |
| buybacks | — | n/a | Fee switch proposed but not activated — Cat A buyback mechanism dormant |
| burns | — | n/a |  |
| treasury_accumulation | — | n/a |  |
| treasury_sells | — | n/a |  |
| net_staking_lockups | — | n/a |  |

### Recent daily series (last 14 days)

| Date | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) |
|---|---|---|---|---|
| 2026-12-12 | 202.7K | 0 | +97.4K | +$151.9K |
| 2026-12-13 | 202.7K | 0 | +97.4K | +$151.9K |
| 2026-12-14 | 202.7K | 0 | +97.4K | +$151.9K |
| 2026-12-15 | 202.7K | 0 | +97.4K | +$151.9K |
| 2026-12-16 | 202.7K | 0 | +97.4K | +$151.9K |
| 2026-12-17 | 202.7K | 0 | +97.4K | +$151.9K |
| 2026-12-18 | 202.7K | 0 | +97.4K | +$151.9K |
| 2026-12-19 | 202.7K | 0 | +97.4K | +$151.9K |
| 2026-12-20 | 202.7K | 0 | +97.4K | +$151.9K |
| 2026-12-21 | 202.7K | 0 | +97.4K | +$151.9K |
| 2026-12-22 | 202.7K | 0 | +97.4K | +$151.9K |
| 2026-12-23 | 202.7K | 0 | +97.4K | +$151.9K |
| 2026-12-24 | 202.7K | 0 | +97.4K | +$151.9K |
| 2026-12-25 | 202.7K | 0 | +97.4K | +$151.9K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-26 | 202.7K | $316.2K |
| 2026-12-27 | 202.7K | $316.2K |
| 2026-12-28 | 202.7K | $316.2K |
| 2026-12-29 | 202.7K | $316.2K |
| 2026-12-30 | 202.7K | $316.2K |
| 2026-12-31 | 202.7K | $316.2K |
| 2027-01-01 | 202.7K | $316.2K |
| 2027-01-02 | 202.7K | $316.2K |


---

## Pendle (PENDLE)

**Price:** $0.96    **Circulating:** 0 PENDLE    **AF balance:** 0 PENDLE    **Total staked:** 0 PENDLE

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 PENDLE | $0 | today @ $0.96 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | · 0 PENDLE | $0 | today @ $0.96 | 0.0000% |
| 30d | ⚠ 0/30d partial | 0 | 0 | · 0 PENDLE | $0 | today @ $0.96 | 0.0000% |
| 90d | ⚠ 0/90d partial | 0 | 0 | · 0 PENDLE | $0 | today @ $0.96 | 0.0000% |

Sign convention: positive = supply hitting market (net seller); negative = protocol absorbing more than it emits (net buyer). 🟢 = net buyer, 🔴 = net seller.

### Component coverage

| Component | Source | Verification | Note |
|---|---|---|---|
| unlocks | data/onchain/proxy/pendle/unlocks.json | proxy | Fully unlocked per DL (100%) — events: [] |
| buybacks | — | n/a | fee-share-lockers (Cat B yield to vePENDLE) — no supply-side compression |
| burns | — | n/a |  |
| treasury_accumulation | — | n/a |  |
| treasury_sells | — | n/a |  |
| net_staking_lockups | — | n/a |  |


---

## Jito (JTO)

**Price:** $0.17    **Circulating:** 0 JTO    **AF balance:** 0 JTO    **Total staked:** 0 JTO

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 JTO | $0 | today @ $0.17 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | · 0 JTO | $0 | today @ $0.17 | 0.0000% |
| 30d | ⚠ 0/30d partial | 6.89M | 0 | 🔴 +2.36M JTO | +$402.1K | today @ $0.17 | 0.0000% |
| 90d | ⚠ 0/90d partial | 44.46M | 0 | 🔴 +15.22M JTO | +$2.60M | today @ $0.17 | 0.0000% |

Sign convention: positive = supply hitting market (net seller); negative = protocol absorbing more than it emits (net buyer). 🟢 = net buyer, 🔴 = net seller.

### Component coverage

| Component | Source | Verification | Note |
|---|---|---|---|
| unlocks | data/onchain/proxy/jito/unlocks.json | proxy | Editorial schedule from defillama.com/unlocks/jito (2026-05-29) |
| buybacks | — | n/a | JIP-31 paused buybacks Q1-Q3 2026 — BAM validator subsidies redirect. Will resume. |
| burns | — | n/a |  |
| treasury_accumulation | — | n/a |  |
| treasury_sells | — | n/a |  |
| net_staking_lockups | — | n/a |  |

### Recent daily series (last 14 days)

| Date | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) |
|---|---|---|---|---|
| 2026-11-23 | 626.2K | 0 | +214.3K | +$36.6K |
| 2026-11-24 | 626.2K | 0 | +214.3K | +$36.6K |
| 2026-11-25 | 626.2K | 0 | +214.3K | +$36.6K |
| 2026-11-26 | 626.2K | 0 | +214.3K | +$36.6K |
| 2026-11-27 | 626.2K | 0 | +214.3K | +$36.6K |
| 2026-11-28 | 626.2K | 0 | +214.3K | +$36.6K |
| 2026-11-29 | 626.2K | 0 | +214.3K | +$36.6K |
| 2026-11-30 | 626.2K | 0 | +214.3K | +$36.6K |
| 2026-12-01 | 626.2K | 0 | +214.3K | +$36.6K |
| 2026-12-02 | 626.2K | 0 | +214.3K | +$36.6K |
| 2026-12-03 | 626.2K | 0 | +214.3K | +$36.6K |
| 2026-12-04 | 626.2K | 0 | +214.3K | +$36.6K |
| 2026-12-05 | 626.2K | 0 | +214.3K | +$36.6K |
| 2026-12-06 | 626.2K | 0 | +214.3K | +$36.6K |


---

## Jupiter (JUP)

**Price:** $0.20    **Circulating:** 0 JUP    **AF balance:** 0 JUP    **Total staked:** 0 JUP

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 JUP | $0 | today @ $0.20 | 0.0000% |
| 7d | ⚠ 3/7d partial | 0 | 661.9K | 🟢 −661.9K JUP | −$132.8K | per-day (100%) | 0.0000% |
| 30d | 26/30d | 53.47M | 9.38M | 🔴 +6.18M JUP | +$1.70M | per-day (100%) | 0.0000% |
| 90d | 86/90d | 160.41M | 31.55M | 🔴 +15.11M JUP | +$5.28M | per-day (100%) | 0.0000% |

Sign convention: positive = supply hitting market (net seller); negative = protocol absorbing more than it emits (net buyer). 🟢 = net buyer, 🔴 = net seller.

### Component coverage

| Component | Source | Verification | Note |
|---|---|---|---|
| unlocks | data/onchain/proxy/jupiter/unlocks.json | proxy | Editorial schedule from defillama.com/unlocks/jupiter (2026-05-29) |
| buybacks | data/onchain/proxy/jupiter/buybacks.json | proxy | DL daily holdersRevenue (50% revenue → JUP buybacks since Feb 2025) |
| burns | — | n/a |  |
| treasury_accumulation | — | n/a |  |
| treasury_sells | — | n/a |  |
| net_staking_lockups | — | n/a |  |

### Recent daily series (last 14 days)

| Date | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) |
|---|---|---|---|---|
| 2026-12-08 | 0 | 513.3K | −513.3K | −$102.6K |
| 2026-12-09 | 0 | 467.4K | −467.4K | −$92.7K |
| 2026-12-10 | 0 | 232.1K | −232.1K | −$47.4K |
| 2026-12-11 | 0 | 255.8K | −255.8K | −$49.7K |
| 2026-12-12 | 0 | 227.9K | −227.9K | −$44.5K |
| 2026-12-13 | 0 | 218.8K | −218.8K | −$43.8K |
| 2026-12-14 | 0 | 243.0K | −243.0K | −$48.8K |
| 2026-12-15 | 0 | 275.2K | −275.2K | −$51.8K |
| 2026-12-16 | 0 | 416.6K | −416.6K | −$75.4K |
| 2026-12-17 | 0 | 391.4K | −391.4K | −$71.4K |
| 2026-12-18 | 0 | 85.6K | −85.6K | −$16.5K |
| 2026-12-19 | 0 | 433.4K | −433.4K | −$86.6K |
| 2026-12-20 | 0 | 227.6K | −227.6K | −$46.0K |
| 2026-12-21 | 0 | 958 | −958 | −$187.00 |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-27 | 53.47M | $10.59M |
| 2027-01-27 | 53.47M | $10.59M |
| 2027-02-27 | 53.47M | $10.59M |
| 2027-03-27 | 53.47M | $10.59M |
| 2027-04-27 | 53.47M | $10.59M |
| 2027-05-27 | 53.47M | $10.59M |
| 2027-06-27 | 53.47M | $10.59M |
| 2027-07-27 | 53.47M | $10.59M |


---

## Fluid (FLUID)

**Price:** $1.13    **Circulating:** 0 FLUID    **AF balance:** 0 FLUID    **Total staked:** 0 FLUID

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 9.1K | 0 | 🔴 +2.7K FLUID | +$3.1K | today @ $1.13 | 0.0000% |
| 7d | ⚠ 0/7d partial | 63.9K | 0 | 🔴 +19.2K FLUID | +$21.7K | today @ $1.13 | 0.0000% |
| 30d | ⚠ 0/30d partial | 774.0K | 0 | 🔴 +232.2K FLUID | +$262.4K | today @ $1.13 | 0.0000% |
| 90d | ⚠ 0/90d partial | 2.32M | 0 | 🔴 +696.6K FLUID | +$787.1K | today @ $1.13 | 0.0000% |

Sign convention: positive = supply hitting market (net seller); negative = protocol absorbing more than it emits (net buyer). 🟢 = net buyer, 🔴 = net seller.

### Component coverage

| Component | Source | Verification | Note |
|---|---|---|---|
| unlocks | data/onchain/proxy/fluid/unlocks.json | proxy | Editorial schedule from defillama.com/unlocks/fluid (2026-05-29) |
| buybacks | data/onchain/proxy/fluid/buybacks.json | proxy | DL daily holdersRevenue (100% mainnet rev → FLUID buybacks since Oct 2025) |
| burns | — | n/a |  |
| treasury_accumulation | — | n/a |  |
| treasury_sells | — | n/a |  |
| net_staking_lockups | — | n/a |  |

### Recent daily series (last 14 days)

| Date | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) |
|---|---|---|---|---|
| 2026-12-12 | 9.1K | 0 | +2.7K | +$3.1K |
| 2026-12-13 | 9.1K | 0 | +2.7K | +$3.1K |
| 2026-12-14 | 9.1K | 0 | +2.7K | +$3.1K |
| 2026-12-15 | 9.1K | 0 | +2.7K | +$3.1K |
| 2026-12-16 | 9.1K | 0 | +2.7K | +$3.1K |
| 2026-12-17 | 9.1K | 0 | +2.7K | +$3.1K |
| 2026-12-18 | 9.1K | 0 | +2.7K | +$3.1K |
| 2026-12-19 | 9.1K | 0 | +2.7K | +$3.1K |
| 2026-12-20 | 9.1K | 0 | +2.7K | +$3.1K |
| 2026-12-21 | 9.1K | 0 | +2.7K | +$3.1K |
| 2026-12-22 | 9.1K | 0 | +2.7K | +$3.1K |
| 2026-12-23 | 9.1K | 0 | +2.7K | +$3.1K |
| 2026-12-24 | 9.1K | 0 | +2.7K | +$3.1K |
| 2026-12-25 | 9.1K | 0 | +2.7K | +$3.1K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-26 | 9.1K | $10.3K |
| 2026-12-27 | 9.1K | $10.3K |
| 2026-12-28 | 9.1K | $10.3K |
| 2026-12-29 | 9.1K | $10.3K |
| 2026-12-30 | 9.1K | $10.3K |
| 2026-12-31 | 9.1K | $10.3K |
| 2027-01-01 | 9.1K | $10.3K |
| 2027-01-02 | 9.1K | $10.3K |


---

## Collector Crypt (CARDS)

**Price:** $0.15    **Circulating:** 0 CARDS    **AF balance:** 0 CARDS    **Total staked:** 0 CARDS

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 CARDS | $0 | today @ $0.15 | 0.0000% |
| 7d | ⚠ 5/7d partial | 0 | 122.0K | 🟢 −122.0K CARDS | −$18.2K | per-day (100%) | 0.0000% |
| 30d | ⚠ 21/30d partial | 44.67M | 673.8K | 🔴 +11.26M CARDS | +$1.71M | per-day (95%) | 0.0000% |
| 90d | ⚠ 67/90d partial | 134.02M | 5.49M | 🔴 +30.32M CARDS | +$5.36M | per-day (97%) | 0.0000% |

Sign convention: positive = supply hitting market (net seller); negative = protocol absorbing more than it emits (net buyer). 🟢 = net buyer, 🔴 = net seller.

### Component coverage

| Component | Source | Verification | Note |
|---|---|---|---|
| unlocks | data/onchain/proxy/collector-crypt/unlocks.json | proxy | Editorial schedule from collector-crypt portal — TEAM CLIFF Sep 1 2026 (32.5M CARDS/month × 12mo) |
| buybacks | data/onchain/proxy/collector-crypt/buybacks.json | proxy | DL daily revenue × 0.875 accrual_pct (DL doesn't classify burn as holdersRevenue) |
| burns | — | n/a | Counted under buybacks (buyback-burn mechanism) |
| treasury_accumulation | — | n/a |  |
| treasury_sells | — | n/a |  |
| net_staking_lockups | — | n/a |  |

### Recent daily series (last 14 days)

| Date | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) |
|---|---|---|---|---|
| 2026-12-09 | 0 | 14.1K | −14.1K | −$1.8K |
| 2026-12-10 | 0 | 17.4K | −17.4K | −$2.4K |
| 2026-12-11 | 0 | 11.3K | −11.3K | −$1.5K |
| 2026-12-12 | 0 | 8.0K | −8.0K | −$1.0K |
| 2026-12-13 | 0 | 8.9K | −8.9K | −$1.2K |
| 2026-12-14 | 0 | 33.8K | −33.8K | −$4.7K |
| 2026-12-15 | 0 | 14.4K | −14.4K | −$2.0K |
| 2026-12-16 | 0 | 12.2K | −12.2K | −$1.6K |
| 2026-12-18 | 0 | 7.0K | −7.0K | −$1.0K |
| 2026-12-19 | 0 | 14.5K | −14.5K | −$2.1K |
| 2026-12-20 | 0 | 22.0K | −22.0K | −$3.4K |
| 2026-12-21 | 0 | 24.3K | −24.3K | −$3.6K |
| 2026-12-22 | 0 | 34.1K | −34.1K | −$5.0K |
| 2026-12-23 | 0 | 27.2K | −27.2K | −$4.1K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2027-01-01 | 44.67M | $6.77M |
| 2027-02-01 | 44.67M | $6.77M |
| 2027-03-01 | 44.67M | $6.77M |
| 2027-04-01 | 44.67M | $6.77M |
| 2027-05-01 | 44.67M | $6.77M |
| 2027-06-01 | 44.67M | $6.77M |
| 2027-07-01 | 44.67M | $6.77M |
| 2027-08-01 | 44.67M | $6.77M |


---

## pump.fun (PUMP)

**Price:** $0.00    **Circulating:** 0 PUMP    **AF balance:** 0 PUMP    **Total staked:** 0 PUMP

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 359.91M | 0 | 🔴 +160.31M PUMP | +$501.0K | today @ $0.00 | 0.0000% |
| 7d | ⚠ 4/7d partial | 2.52B | 579.67M | 🔴 +542.49M PUMP | +$1.68M | per-day (57%) | 0.0000% |
| 30d | 27/30d | 20.80B | 4.80B | 🔴 +3.00B PUMP | +$7.42M | per-day (90%) | 0.0000% |
| 90d | 87/90d | 62.39B | 15.85B | 🔴 +7.57B PUMP | +$28.57M | per-day (97%) | 0.0000% |

Sign convention: positive = supply hitting market (net seller); negative = protocol absorbing more than it emits (net buyer). 🟢 = net buyer, 🔴 = net seller.

### Component coverage

| Component | Source | Verification | Note |
|---|---|---|---|
| unlocks | data/onchain/proxy/pump.fun/unlocks.json | proxy | Editorial schedule from defillama.com/unlocks/pump-fun |
| buybacks | data/onchain/proxy/pump.fun/buybacks.json | proxy | DL daily holdersRevenue (~100% fees → PUMP buyback) |
| burns | — | n/a |  |
| treasury_accumulation | — | n/a |  |
| treasury_sells | — | n/a |  |
| net_staking_lockups | — | n/a |  |

### Recent daily series (last 14 days)

| Date | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) |
|---|---|---|---|---|
| 2026-12-12 | 10.36B | 203.42M | +2.96B | +$6.95M |
| 2026-12-13 | 359.91M | 189.05M | −28.74M | −$67.8K |
| 2026-12-14 | 359.91M | 176.82M | −16.51M | −$40.0K |
| 2026-12-15 | 359.91M | 191.46M | −31.15M | −$72.1K |
| 2026-12-16 | 359.91M | 190.33M | −30.02M | −$69.2K |
| 2026-12-17 | 359.91M | 200.24M | −39.93M | −$96.7K |
| 2026-12-18 | 359.91M | 180.37M | −20.06M | −$50.7K |
| 2026-12-19 | 359.91M | 148.46M | +11.85M | +$32.5K |
| 2026-12-20 | 359.91M | 128.95M | +31.35M | +$90.9K |
| 2026-12-21 | 359.91M | 138.26M | +22.05M | +$61.8K |
| 2026-12-22 | 359.91M | 164.00M | −3.69M | −$9.6K |
| 2026-12-23 | 359.91M | 0 | +160.31M | +$501.0K |
| 2026-12-24 | 359.91M | 0 | +160.31M | +$501.0K |
| 2026-12-25 | 359.91M | 0 | +160.31M | +$501.0K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-26 | 359.91M | $1.12M |
| 2026-12-27 | 359.91M | $1.12M |
| 2026-12-28 | 359.91M | $1.12M |
| 2026-12-29 | 359.91M | $1.12M |
| 2026-12-30 | 359.91M | $1.12M |
| 2026-12-31 | 359.91M | $1.12M |
| 2027-01-01 | 359.91M | $1.12M |
| 2027-01-02 | 359.91M | $1.12M |


---

## LayerZero (ZRO)

**Price:** $0.63    **Circulating:** 0 ZRO    **AF balance:** 0 ZRO    **Total staked:** 0 ZRO

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 ZRO | $0 | today @ $0.63 | 0.0000% |
| 7d | ⚠ 0/7d partial | 23.63M | 0 | 🔴 +11.46M ZRO | +$7.17M | today @ $0.63 | 0.0000% |
| 30d | ⚠ 1/30d partial | 23.63M | 125.5K | 🔴 +11.34M ZRO | +$7.04M | per-day (50%) | 0.0000% |
| 90d | ⚠ 2/90d partial | 70.89M | 314.2K | 🔴 +34.07M ZRO | +$21.09M | per-day (40%) | 0.0000% |

Sign convention: positive = supply hitting market (net seller); negative = protocol absorbing more than it emits (net buyer). 🟢 = net buyer, 🔴 = net seller.

### Component coverage

| Component | Source | Verification | Note |
|---|---|---|---|
| unlocks | data/onchain/proxy/layerzero/unlocks.json | proxy | Editorial schedule from defillama.com/unlocks/layerzero |
| buybacks | data/onchain/proxy/layerzero/buybacks.json | proxy | DL daily holdersRevenue (Dec 2025 fee-switch activation — 100% LZ fees → ZRO burn) |
| burns | — | n/a | Burns counted under buybacks (Firepit destination) |
| treasury_accumulation | — | n/a |  |
| treasury_sells | — | n/a |  |
| net_staking_lockups | — | n/a |  |

### Recent daily series (last 14 days)

| Date | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) |
|---|---|---|---|---|
| 2026-06-02 | 0 | 124.1K | −124.1K | −$141.2K |
| 2026-06-03 | 0 | 120.5K | −120.5K | −$154.0K |
| 2026-06-20 | 23.63M | 0 | +11.46M | +$7.17M |
| 2026-07-08 | 0 | 143.8K | −143.8K | −$134.5K |
| 2026-07-20 | 23.63M | 0 | +11.46M | +$7.17M |
| 2026-08-06 | 0 | 170.3K | −170.3K | −$131.6K |
| 2026-08-20 | 23.63M | 0 | +11.46M | +$7.17M |
| 2026-09-04 | 0 | 169.3K | −169.3K | −$191.1K |
| 2026-09-20 | 23.63M | 0 | +11.46M | +$7.17M |
| 2026-10-20 | 23.63M | 0 | +11.46M | +$7.17M |
| 2026-11-06 | 0 | 188.7K | −188.7K | −$300.3K |
| 2026-11-20 | 23.63M | 0 | +11.46M | +$7.17M |
| 2026-12-03 | 0 | 125.5K | −125.5K | −$133.7K |
| 2026-12-20 | 23.63M | 0 | +11.46M | +$7.17M |

### Next 7 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2027-01-20 | 23.63M | $14.79M |
| 2027-02-20 | 23.63M | $14.79M |
| 2027-03-20 | 23.63M | $14.79M |
| 2027-04-20 | 23.63M | $14.79M |
| 2027-05-20 | 23.63M | $14.79M |
| 2027-06-20 | 23.63M | $14.79M |
| 2027-07-20 | 23.63M | $14.79M |


---

## Ethena (ENA)

**Price:** $0.13    **Circulating:** 0 ENA    **AF balance:** 0 ENA    **Total staked:** 0 ENA

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 10.75M | 0 | 🔴 +4.11M ENA | +$524.4K | today @ $0.13 | 0.0000% |
| 7d | ⚠ 0/7d partial | 75.22M | 0 | 🔴 +28.77M ENA | +$3.67M | today @ $0.13 | 0.0000% |
| 30d | ⚠ 0/30d partial | 322.39M | 0 | 🔴 +123.30M ENA | +$15.73M | today @ $0.13 | 0.0000% |
| 90d | ⚠ 0/90d partial | 967.16M | 0 | 🔴 +369.89M ENA | +$47.20M | today @ $0.13 | 0.0000% |

Sign convention: positive = supply hitting market (net seller); negative = protocol absorbing more than it emits (net buyer). 🟢 = net buyer, 🔴 = net seller.

### Component coverage

| Component | Source | Verification | Note |
|---|---|---|---|
| unlocks | data/onchain/proxy/ethena/unlocks.json | proxy | Editorial schedule from defillama.com/unlocks/ethena |
| buybacks | — | n/a | Mechanism=none — only mint fees (~$2.6M/yr) to ENA; sUSDe yield doesn't accrue to ENA holders |
| burns | — | n/a |  |
| treasury_accumulation | — | n/a |  |
| treasury_sells | — | n/a |  |
| net_staking_lockups | — | n/a |  |

### Recent daily series (last 14 days)

| Date | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) |
|---|---|---|---|---|
| 2026-12-12 | 10.75M | 0 | +4.11M | +$524.4K |
| 2026-12-13 | 10.75M | 0 | +4.11M | +$524.4K |
| 2026-12-14 | 10.75M | 0 | +4.11M | +$524.4K |
| 2026-12-15 | 10.75M | 0 | +4.11M | +$524.4K |
| 2026-12-16 | 10.75M | 0 | +4.11M | +$524.4K |
| 2026-12-17 | 10.75M | 0 | +4.11M | +$524.4K |
| 2026-12-18 | 10.75M | 0 | +4.11M | +$524.4K |
| 2026-12-19 | 10.75M | 0 | +4.11M | +$524.4K |
| 2026-12-20 | 10.75M | 0 | +4.11M | +$524.4K |
| 2026-12-21 | 10.75M | 0 | +4.11M | +$524.4K |
| 2026-12-22 | 10.75M | 0 | +4.11M | +$524.4K |
| 2026-12-23 | 10.75M | 0 | +4.11M | +$524.4K |
| 2026-12-24 | 10.75M | 0 | +4.11M | +$524.4K |
| 2026-12-25 | 10.75M | 0 | +4.11M | +$524.4K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-26 | 10.75M | $1.37M |
| 2026-12-27 | 10.75M | $1.37M |
| 2026-12-28 | 10.75M | $1.37M |
| 2026-12-29 | 10.75M | $1.37M |
| 2026-12-30 | 10.75M | $1.37M |
| 2026-12-31 | 10.75M | $1.37M |
| 2027-01-01 | 10.75M | $1.37M |
| 2027-01-02 | 10.75M | $1.37M |


---

## Aerodrome (AERO)

**Price:** $0.41    **Circulating:** 0 AERO    **AF balance:** 0 AERO    **Total staked:** 0 AERO

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 AERO | $0 | today @ $0.41 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | · 0 AERO | $0 | today @ $0.41 | 0.0000% |
| 30d | ⚠ 0/30d partial | 0 | 0 | · 0 AERO | $0 | today @ $0.41 | 0.0000% |
| 90d | ⚠ 0/90d partial | 0 | 0 | · 0 AERO | $0 | today @ $0.41 | 0.0000% |

Sign convention: positive = supply hitting market (net seller); negative = protocol absorbing more than it emits (net buyer). 🟢 = net buyer, 🔴 = net seller.

### Component coverage

| Component | Source | Verification | Note |
|---|---|---|---|
| unlocks | data/onchain/proxy/aerodrome/unlocks.json | proxy | 100% unlocked — events: []; emissions handled at runtime if/when on-chain feed wired |
| buybacks | — | n/a | fee-share-lockers (Cat B) — 100% fees to veAERO, no supply compression |
| burns | — | n/a |  |
| treasury_accumulation | — | n/a |  |
| treasury_sells | — | n/a |  |
| net_staking_lockups | — | n/a |  |


---

## dYdX (DYDX)

**Price:** $0.05    **Circulating:** 0 DYDX    **AF balance:** 0 DYDX    **Total staked:** 0 DYDX

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 DYDX | $0 | today @ $0.05 | 0.0000% |
| 7d | ⚠ 4/7d partial | 0 | 103.5K | 🟢 −103.5K DYDX | −$5.5K | per-day (100%) | 0.0000% |
| 30d | 27/30d | 0 | 2.04M | 🟢 −2.04M DYDX | −$115.6K | per-day (100%) | 0.0000% |
| 90d | 87/90d | 0 | 5.68M | 🟢 −5.68M DYDX | −$501.9K | per-day (100%) | 0.0000% |

Sign convention: positive = supply hitting market (net seller); negative = protocol absorbing more than it emits (net buyer). 🟢 = net buyer, 🔴 = net seller.

### Component coverage

| Component | Source | Verification | Note |
|---|---|---|---|
| unlocks | data/onchain/proxy/dydx/unlocks.json | proxy | Editorial schedule from defillama.com/unlocks/dydx — 99.26% already unlocked, vesting tail completes ~Q3 2026 |
| buybacks | data/onchain/proxy/dydx/buybacks.json | proxy | DL daily holdersRevenue (75% fees → TWAP buyback by Treasury SubDAO; forward run-rate is fwd-correct) |
| burns | — | n/a |  |
| treasury_accumulation | — | n/a | Bought tokens are staked to validators, not burned — accumulation = buybacks, no double-count |
| treasury_sells | — | n/a |  |
| net_staking_lockups | — | n/a |  |

### Recent daily series (last 14 days)

| Date | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) |
|---|---|---|---|---|
| 2026-12-09 | 0 | 173.7K | −173.7K | −$9.3K |
| 2026-12-10 | 0 | 124.8K | −124.8K | −$6.8K |
| 2026-12-11 | 0 | 143.3K | −143.3K | −$7.5K |
| 2026-12-12 | 0 | 43.8K | −43.8K | −$2.4K |
| 2026-12-13 | 0 | 6.5K | −6.5K | −$347.00 |
| 2026-12-14 | 0 | 85.0K | −85.0K | −$4.6K |
| 2026-12-15 | 0 | 119.1K | −119.1K | −$6.3K |
| 2026-12-16 | 0 | 99.2K | −99.2K | −$5.1K |
| 2026-12-17 | 0 | 156.3K | −156.3K | −$8.2K |
| 2026-12-18 | 0 | 109.2K | −109.2K | −$5.9K |
| 2026-12-19 | 0 | 19.4K | −19.4K | −$1.1K |
| 2026-12-20 | 0 | 10.6K | −10.6K | −$587.00 |
| 2026-12-21 | 0 | 33.7K | −33.7K | −$1.8K |
| 2026-12-22 | 0 | 39.9K | −39.9K | −$2.0K |


---

## Meteora (MET)

**Price:** $0.16    **Circulating:** 0 MET    **AF balance:** 0 MET    **Total staked:** 0 MET

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 291.3K | 0 | 🔴 +110.1K MET | +$17.9K | today @ $0.16 | 0.0000% |
| 7d | ⚠ 0/7d partial | 2.04M | 0 | 🔴 +770.9K MET | +$125.1K | today @ $0.16 | 0.0000% |
| 30d | ⚠ 0/30d partial | 8.74M | 0 | 🔴 +3.30M MET | +$536.2K | today @ $0.16 | 0.0000% |
| 90d | ⚠ 0/90d partial | 26.21M | 0 | 🔴 +9.91M MET | +$1.61M | today @ $0.16 | 0.0000% |

Sign convention: positive = supply hitting market (net seller); negative = protocol absorbing more than it emits (net buyer). 🟢 = net buyer, 🔴 = net seller.

### Component coverage

| Component | Source | Verification | Note |
|---|---|---|---|
| unlocks | data/onchain/proxy/meteora/unlocks.json | proxy | Editorial schedule from defillama.com/unlocks/meteora |
| buybacks | — | n/a | Fee-share proposed but not live — no buyback mechanism |
| burns | — | n/a |  |
| treasury_accumulation | — | n/a |  |
| treasury_sells | — | n/a |  |
| net_staking_lockups | — | n/a |  |

### Recent daily series (last 14 days)

| Date | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) |
|---|---|---|---|---|
| 2026-12-12 | 291.3K | 0 | +110.1K | +$17.9K |
| 2026-12-13 | 291.3K | 0 | +110.1K | +$17.9K |
| 2026-12-14 | 291.3K | 0 | +110.1K | +$17.9K |
| 2026-12-15 | 291.3K | 0 | +110.1K | +$17.9K |
| 2026-12-16 | 291.3K | 0 | +110.1K | +$17.9K |
| 2026-12-17 | 291.3K | 0 | +110.1K | +$17.9K |
| 2026-12-18 | 291.3K | 0 | +110.1K | +$17.9K |
| 2026-12-19 | 291.3K | 0 | +110.1K | +$17.9K |
| 2026-12-20 | 291.3K | 0 | +110.1K | +$17.9K |
| 2026-12-21 | 291.3K | 0 | +110.1K | +$17.9K |
| 2026-12-22 | 291.3K | 0 | +110.1K | +$17.9K |
| 2026-12-23 | 291.3K | 0 | +110.1K | +$17.9K |
| 2026-12-24 | 291.3K | 0 | +110.1K | +$17.9K |
| 2026-12-25 | 291.3K | 0 | +110.1K | +$17.9K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-26 | 291.3K | $47.3K |
| 2026-12-27 | 291.3K | $47.3K |
| 2026-12-28 | 291.3K | $47.3K |
| 2026-12-29 | 291.3K | $47.3K |
| 2026-12-30 | 291.3K | $47.3K |
| 2026-12-31 | 291.3K | $47.3K |
| 2027-01-01 | 291.3K | $47.3K |
| 2027-01-02 | 291.3K | $47.3K |


---

## Sanctum (CLOUD)

**Price:** $0.05    **Circulating:** 0 CLOUD    **AF balance:** 0 CLOUD    **Total staked:** 0 CLOUD

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 347.8K | 0 | 🔴 +118.1K CLOUD | +$5.4K | today @ $0.05 | 0.0000% |
| 7d | ⚠ 0/7d partial | 2.43M | 0 | 🔴 +826.5K CLOUD | +$37.6K | today @ $0.05 | 0.0000% |
| 30d | ⚠ 0/30d partial | 10.43M | 0 | 🔴 +3.54M CLOUD | +$161.3K | today @ $0.05 | 0.0000% |
| 90d | ⚠ 0/90d partial | 46.30M | 0 | 🔴 +15.13M CLOUD | +$688.7K | today @ $0.05 | 0.0000% |

Sign convention: positive = supply hitting market (net seller); negative = protocol absorbing more than it emits (net buyer). 🟢 = net buyer, 🔴 = net seller.

### Component coverage

| Component | Source | Verification | Note |
|---|---|---|---|
| unlocks | data/onchain/proxy/sanctum/unlocks.json | proxy | Editorial schedule from defillama.com/unlocks/sanctum |
| buybacks | — | n/a | Mechanism=none — protocol earns ~$6M/yr retained by treasury, no holder accrual |
| burns | — | n/a |  |
| treasury_accumulation | — | n/a |  |
| treasury_sells | — | n/a |  |
| net_staking_lockups | — | n/a |  |

### Recent daily series (last 14 days)

| Date | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) |
|---|---|---|---|---|
| 2026-12-12 | 347.8K | 0 | +118.1K | +$5.4K |
| 2026-12-13 | 347.8K | 0 | +118.1K | +$5.4K |
| 2026-12-14 | 347.8K | 0 | +118.1K | +$5.4K |
| 2026-12-15 | 347.8K | 0 | +118.1K | +$5.4K |
| 2026-12-16 | 347.8K | 0 | +118.1K | +$5.4K |
| 2026-12-17 | 347.8K | 0 | +118.1K | +$5.4K |
| 2026-12-18 | 347.8K | 0 | +118.1K | +$5.4K |
| 2026-12-19 | 347.8K | 0 | +118.1K | +$5.4K |
| 2026-12-20 | 347.8K | 0 | +118.1K | +$5.4K |
| 2026-12-21 | 347.8K | 0 | +118.1K | +$5.4K |
| 2026-12-22 | 347.8K | 0 | +118.1K | +$5.4K |
| 2026-12-23 | 347.8K | 0 | +118.1K | +$5.4K |
| 2026-12-24 | 347.8K | 0 | +118.1K | +$5.4K |
| 2026-12-25 | 347.8K | 0 | +118.1K | +$5.4K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-26 | 347.8K | $15.8K |
| 2026-12-27 | 347.8K | $15.8K |
| 2026-12-28 | 347.8K | $15.8K |
| 2026-12-29 | 347.8K | $15.8K |
| 2026-12-30 | 347.8K | $15.8K |
| 2026-12-31 | 347.8K | $15.8K |
| 2027-01-01 | 347.8K | $15.8K |
| 2027-01-02 | 347.8K | $15.8K |


---

## Drift (DRIFT)

**Price:** $0.01    **Circulating:** 0 DRIFT    **AF balance:** 0 DRIFT    **Total staked:** 0 DRIFT

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 644.2K | 0 | 🔴 +302.8K DRIFT | +$1.9K | today @ $0.01 | 0.0000% |
| 7d | ⚠ 0/7d partial | 4.51M | 0 | 🔴 +2.12M DRIFT | +$13.4K | today @ $0.01 | 0.0000% |
| 30d | ⚠ 0/30d partial | 19.33M | 0 | 🔴 +9.08M DRIFT | +$57.4K | today @ $0.01 | 0.0000% |
| 90d | ⚠ 0/90d partial | 57.98M | 0 | 🔴 +27.25M DRIFT | +$172.2K | today @ $0.01 | 0.0000% |

Sign convention: positive = supply hitting market (net seller); negative = protocol absorbing more than it emits (net buyer). 🟢 = net buyer, 🔴 = net seller.

### Component coverage

| Component | Source | Verification | Note |
|---|---|---|---|
| unlocks | data/onchain/proxy/drift/unlocks.json | proxy | Editorial schedule from defillama.com/unlocks/drift |
| buybacks | — | n/a | Mechanism=none — $1M DIP-4 buyback proposed but not confirmed executing; DIP-9 sends $1.5M/mo to Drift Labs (extractive) |
| burns | — | n/a |  |
| treasury_accumulation | — | n/a |  |
| treasury_sells | — | n/a |  |
| net_staking_lockups | — | n/a |  |

### Recent daily series (last 14 days)

| Date | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) |
|---|---|---|---|---|
| 2026-12-12 | 644.2K | 0 | +302.8K | +$1.9K |
| 2026-12-13 | 644.2K | 0 | +302.8K | +$1.9K |
| 2026-12-14 | 644.2K | 0 | +302.8K | +$1.9K |
| 2026-12-15 | 644.2K | 0 | +302.8K | +$1.9K |
| 2026-12-16 | 644.2K | 0 | +302.8K | +$1.9K |
| 2026-12-17 | 644.2K | 0 | +302.8K | +$1.9K |
| 2026-12-18 | 644.2K | 0 | +302.8K | +$1.9K |
| 2026-12-19 | 644.2K | 0 | +302.8K | +$1.9K |
| 2026-12-20 | 644.2K | 0 | +302.8K | +$1.9K |
| 2026-12-21 | 644.2K | 0 | +302.8K | +$1.9K |
| 2026-12-22 | 644.2K | 0 | +302.8K | +$1.9K |
| 2026-12-23 | 644.2K | 0 | +302.8K | +$1.9K |
| 2026-12-24 | 644.2K | 0 | +302.8K | +$1.9K |
| 2026-12-25 | 644.2K | 0 | +302.8K | +$1.9K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-26 | 644.2K | $4.1K |
| 2026-12-27 | 644.2K | $4.1K |
| 2026-12-28 | 644.2K | $4.1K |
| 2026-12-29 | 644.2K | $4.1K |
| 2026-12-30 | 644.2K | $4.1K |
| 2026-12-31 | 644.2K | $4.1K |
| 2027-01-01 | 644.2K | $4.1K |
| 2027-01-02 | 644.2K | $4.1K |


---

## Uniswap (UNI)

**Price:** $4.42    **Circulating:** 0 UNI    **AF balance:** 0 UNI    **Total staked:** 0 UNI

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 UNI | $0 | today @ $4.42 | 0.0000% |
| 7d | ⚠ 5/7d partial | 0 | 157.7K | 🟢 −157.7K UNI | −$690.2K | per-day (100%) | 0.0000% |
| 30d | 28/30d | 0 | 1.40M | 🟢 −1.40M UNI | −$5.82M | per-day (100%) | 0.0000% |
| 90d | 88/90d | 0 | 3.69M | 🟢 −3.69M UNI | −$21.58M | per-day (100%) | 0.0000% |

Sign convention: positive = supply hitting market (net seller); negative = protocol absorbing more than it emits (net buyer). 🟢 = net buyer, 🔴 = net seller.

### Component coverage

| Component | Source | Verification | Note |
|---|---|---|---|
| unlocks | — | n/a | No editorial unlock schedule yet |
| buybacks | data/onchain/proxy/uniswap/buybacks.json | proxy | DL daily holdersRevenue (17% LP fees → TokenJar → Firepit burn since Dec 2025) |
| burns | — | n/a | Burns counted under buybacks (Firepit destination) |
| treasury_accumulation | — | n/a |  |
| treasury_sells | — | n/a |  |
| net_staking_lockups | — | n/a |  |

### Recent daily series (last 14 days)

| Date | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) |
|---|---|---|---|---|
| 2026-12-10 | 0 | 39.2K | −39.2K | −$154.3K |
| 2026-12-11 | 0 | 36.1K | −36.1K | −$134.8K |
| 2026-12-12 | 0 | 22.1K | −22.1K | −$83.6K |
| 2026-12-13 | 0 | 16.8K | −16.8K | −$63.8K |
| 2026-12-14 | 0 | 39.3K | −39.3K | −$155.6K |
| 2026-12-15 | 0 | 44.3K | −44.3K | −$168.2K |
| 2026-12-16 | 0 | 43.8K | −43.8K | −$166.2K |
| 2026-12-17 | 0 | 46.4K | −46.4K | −$178.5K |
| 2026-12-18 | 0 | 42.1K | −42.1K | −$167.5K |
| 2026-12-19 | 0 | 34.9K | −34.9K | −$152.0K |
| 2026-12-20 | 0 | 20.0K | −20.0K | −$91.2K |
| 2026-12-21 | 0 | 23.6K | −23.6K | −$104.0K |
| 2026-12-22 | 0 | 42.0K | −42.0K | −$180.3K |
| 2026-12-23 | 0 | 37.2K | −37.2K | −$162.7K |


---

## Raydium (RAY)

**Price:** $1.35    **Circulating:** 0 RAY    **AF balance:** 0 RAY    **Total staked:** 0 RAY

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 RAY | $0 | today @ $1.35 | 0.0000% |
| 7d | ⚠ 5/7d partial | 0 | 83.0K | 🟢 −83.0K RAY | −$103.8K | per-day (100%) | 0.0000% |
| 30d | 28/30d | 0 | 572.0K | 🟢 −572.0K RAY | −$692.2K | per-day (100%) | 0.0000% |
| 90d | 88/90d | 0 | 2.21M | 🟢 −2.21M RAY | −$3.65M | per-day (100%) | 0.0000% |

Sign convention: positive = supply hitting market (net seller); negative = protocol absorbing more than it emits (net buyer). 🟢 = net buyer, 🔴 = net seller.

### Component coverage

| Component | Source | Verification | Note |
|---|---|---|---|
| unlocks | — | n/a | No editorial unlock schedule yet — RAY largely vested |
| buybacks | data/onchain/proxy/raydium/buybacks.json | proxy | DL daily holdersRevenue (12% trading fees → automatic RAY buyback & burn) |
| burns | — | n/a | Burns counted under buybacks |
| treasury_accumulation | — | n/a |  |
| treasury_sells | — | n/a |  |
| net_staking_lockups | — | n/a |  |

### Recent daily series (last 14 days)

| Date | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) |
|---|---|---|---|---|
| 2026-12-10 | 0 | 19.9K | −19.9K | −$24.1K |
| 2026-12-11 | 0 | 19.2K | −19.2K | −$22.1K |
| 2026-12-12 | 0 | 13.3K | −13.3K | −$15.2K |
| 2026-12-13 | 0 | 13.6K | −13.6K | −$15.0K |
| 2026-12-14 | 0 | 16.9K | −16.9K | −$18.8K |
| 2026-12-15 | 0 | 23.6K | −23.6K | −$25.0K |
| 2026-12-16 | 0 | 23.1K | −23.1K | −$24.3K |
| 2026-12-17 | 0 | 22.7K | −22.7K | −$25.0K |
| 2026-12-18 | 0 | 18.0K | −18.0K | −$21.4K |
| 2026-12-19 | 0 | 12.6K | −12.6K | −$16.2K |
| 2026-12-20 | 0 | 11.9K | −11.9K | −$15.4K |
| 2026-12-21 | 0 | 16.1K | −16.1K | −$20.4K |
| 2026-12-22 | 0 | 23.7K | −23.7K | −$28.6K |
| 2026-12-23 | 0 | 18.7K | −18.7K | −$23.1K |


---

## Euler (EUL)

**Price:** $0.70    **Circulating:** 0 EUL    **AF balance:** 0 EUL    **Total staked:** 0 EUL

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 EUL | $0 | today @ $0.70 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | · 0 EUL | $0 | today @ $0.70 | 0.0000% |
| 30d | ⚠ 0/30d partial | 0 | 0 | · 0 EUL | $0 | today @ $0.70 | 0.0000% |
| 90d | ⚠ 4/90d partial | 0 | 0 | 🟢 −0 EUL | −$0.32 | per-day (100%) | 0.0000% |

Sign convention: positive = supply hitting market (net seller); negative = protocol absorbing more than it emits (net buyer). 🟢 = net buyer, 🔴 = net seller.

### Component coverage

| Component | Source | Verification | Note |
|---|---|---|---|
| unlocks | — | n/a | No editorial unlock schedule yet |
| buybacks | data/onchain/proxy/euler/buybacks.json | proxy | DL daily holdersRevenue (FeeFlow automated buyback) |
| burns | — | n/a |  |
| treasury_accumulation | — | n/a |  |
| treasury_sells | — | n/a |  |
| net_staking_lockups | — | n/a |  |

### Recent daily series (last 14 days)

| Date | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) |
|---|---|---|---|---|
| 2026-04-13 | 0 | 9 | −9 | −$8.63 |
| 2026-04-15 | 0 | 1.6K | −1.6K | −$1.8K |
| 2026-04-18 | 0 | 52 | −52 | −$82.00 |
| 2026-04-19 | 0 | 62 | −62 | −$82.00 |
| 2026-04-21 | 0 | 244 | −244 | −$317.00 |
| 2026-04-25 | 0 | 552 | −552 | −$795.00 |
| 2026-08-12 | 0 | 1 | −1 | −$1.15 |
| 2026-08-26 | 0 | 0 | −0 | −$0.01 |
| 2026-09-09 | 0 | 0 | −0 | −$0.01 |
| 2026-09-23 | 0 | 0 | −0 | −$0.02 |
| 2026-10-07 | 0 | 0 | −0 | −$0.02 |
| 2026-10-18 | 0 | 0 | −0 | −$0.22 |
| 2026-10-31 | 0 | 0 | −0 | −$0.07 |
| 2026-11-14 | 0 | 0 | −0 | −$0.01 |


---

## Gains Network (GNS)

**Price:** $0.16    **Circulating:** 0 GNS    **AF balance:** 0 GNS    **Total staked:** 0 GNS

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 GNS | $0 | today @ $0.16 | 0.0000% |
| 7d | ⚠ 5/7d partial | 0 | 2 | 🟢 −2 GNS | −$0.28 | per-day (100%) | 0.0000% |
| 30d | 27/30d | 0 | 68.2K | 🟢 −68.2K GNS | −$19.1K | per-day (100%) | 0.0000% |
| 90d | 87/90d | 0 | 303.3K | 🟢 −303.3K GNS | −$106.6K | per-day (100%) | 0.0000% |

Sign convention: positive = supply hitting market (net seller); negative = protocol absorbing more than it emits (net buyer). 🟢 = net buyer, 🔴 = net seller.

### Component coverage

| Component | Source | Verification | Note |
|---|---|---|---|
| unlocks | — | n/a | No editorial unlock schedule yet — GNS mostly vested |
| buybacks | data/onchain/proxy/gains-network/buybacks.json | proxy | DL daily holdersRevenue (algorithmic GNS buyback at TWAP +1% then burn) |
| burns | — | n/a | Burns counted under buybacks |
| treasury_accumulation | — | n/a |  |
| treasury_sells | — | n/a |  |
| net_staking_lockups | — | n/a |  |

### Recent daily series (last 14 days)

| Date | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) |
|---|---|---|---|---|
| 2026-12-10 | 0 | 0 | −0 | −$0.07 |
| 2026-12-11 | 0 | 0 | −0 | −$0.04 |
| 2026-12-12 | 0 | 0 | −0 | −$0.04 |
| 2026-12-13 | 0 | 0 | −0 | −$0.04 |
| 2026-12-14 | 0 | 9 | −9 | −$1.43 |
| 2026-12-15 | 0 | 1 | −1 | −$0.14 |
| 2026-12-16 | 0 | 1 | −1 | −$0.10 |
| 2026-12-17 | 0 | 0 | −0 | −$0.07 |
| 2026-12-18 | 0 | 0 | −0 | −$0.07 |
| 2026-12-19 | 0 | 0 | −0 | −$0.03 |
| 2026-12-20 | 0 | 0 | −0 | −$0.03 |
| 2026-12-21 | 0 | 0 | −0 | −$0.07 |
| 2026-12-22 | 0 | 1 | −1 | −$0.07 |
| 2026-12-23 | 0 | 1 | −1 | −$0.08 |


---

## Orca (ORCA)

**Price:** $0.98    **Circulating:** 0 ORCA    **AF balance:** 0 ORCA    **Total staked:** 0 ORCA

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 ORCA | $0 | today @ $0.98 | 0.0000% |
| 7d | ⚠ 5/7d partial | 0 | 8.6K | 🟢 −8.6K ORCA | −$8.5K | per-day (100%) | 0.0000% |
| 30d | 28/30d | 0 | 47.8K | 🟢 −47.8K ORCA | −$51.4K | per-day (100%) | 0.0000% |
| 90d | 88/90d | 0 | 303.4K | 🟢 −303.4K ORCA | −$510.6K | per-day (100%) | 0.0000% |

Sign convention: positive = supply hitting market (net seller); negative = protocol absorbing more than it emits (net buyer). 🟢 = net buyer, 🔴 = net seller.

### Component coverage

| Component | Source | Verification | Note |
|---|---|---|---|
| unlocks | — | n/a | No editorial unlock schedule yet |
| buybacks | data/onchain/proxy/orca/buybacks.json | proxy | DL daily holdersRevenue (40% Whirlpool fees → xORCA buyback) |
| burns | — | n/a |  |
| treasury_accumulation | — | n/a |  |
| treasury_sells | — | n/a |  |
| net_staking_lockups | — | n/a |  |

### Recent daily series (last 14 days)

| Date | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) |
|---|---|---|---|---|
| 2026-12-10 | 0 | 1.6K | −1.6K | −$1.7K |
| 2026-12-11 | 0 | 1.3K | −1.3K | −$1.3K |
| 2026-12-12 | 0 | 832 | −832 | −$862.00 |
| 2026-12-13 | 0 | 804 | −804 | −$816.00 |
| 2026-12-14 | 0 | 1.4K | −1.4K | −$1.4K |
| 2026-12-15 | 0 | 1.3K | −1.3K | −$1.3K |
| 2026-12-16 | 0 | 1.8K | −1.8K | −$1.7K |
| 2026-12-17 | 0 | 1.5K | −1.5K | −$1.4K |
| 2026-12-18 | 0 | 2.2K | −2.2K | −$2.1K |
| 2026-12-19 | 0 | 1.2K | −1.2K | −$1.2K |
| 2026-12-20 | 0 | 1.9K | −1.9K | −$1.9K |
| 2026-12-21 | 0 | 1.0K | −1.0K | −$1.0K |
| 2026-12-22 | 0 | 2.4K | −2.4K | −$2.3K |
| 2026-12-23 | 0 | 2.1K | −2.1K | −$2.0K |


---

## Marinade Finance (MNDE)

**Price:** $0.02    **Circulating:** 0 MNDE    **AF balance:** 0 MNDE    **Total staked:** 0 MNDE

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 MNDE | $0 | today @ $0.02 | 0.0000% |
| 7d | ⚠ 5/7d partial | 0 | 158.3K | 🟢 −158.3K MNDE | −$2.8K | per-day (100%) | 0.0000% |
| 30d | 28/30d | 0 | 920.5K | 🟢 −920.5K MNDE | −$16.4K | per-day (100%) | 0.0000% |
| 90d | 88/90d | 0 | 3.36M | 🟢 −3.36M MNDE | −$75.2K | per-day (100%) | 0.0000% |

Sign convention: positive = supply hitting market (net seller); negative = protocol absorbing more than it emits (net buyer). 🟢 = net buyer, 🔴 = net seller.

### Component coverage

| Component | Source | Verification | Note |
|---|---|---|---|
| unlocks | — | n/a | No editorial unlock schedule yet |
| buybacks | data/onchain/proxy/marinade/buybacks.json | proxy | DL daily holdersRevenue (50% protocol rev → MNDE buyback) |
| burns | — | n/a |  |
| treasury_accumulation | — | n/a |  |
| treasury_sells | — | n/a |  |
| net_staking_lockups | — | n/a |  |

### Recent daily series (last 14 days)

| Date | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) |
|---|---|---|---|---|
| 2026-12-10 | 0 | 29.9K | −29.9K | −$535.00 |
| 2026-12-11 | 0 | 31.6K | −31.6K | −$541.00 |
| 2026-12-12 | 0 | 31.8K | −31.8K | −$539.00 |
| 2026-12-13 | 0 | 31.4K | −31.4K | −$544.00 |
| 2026-12-14 | 0 | 31.4K | −31.4K | −$544.00 |
| 2026-12-15 | 0 | 31.6K | −31.6K | −$537.00 |
| 2026-12-16 | 0 | 31.4K | −31.4K | −$532.00 |
| 2026-12-17 | 0 | 33.3K | −33.3K | −$552.00 |
| 2026-12-18 | 0 | 32.8K | −32.8K | −$571.00 |
| 2026-12-19 | 0 | 33.6K | −33.6K | −$596.00 |
| 2026-12-20 | 0 | 31.5K | −31.5K | −$577.00 |
| 2026-12-21 | 0 | 30.8K | −30.8K | −$553.00 |
| 2026-12-22 | 0 | 32.4K | −32.4K | −$566.00 |
| 2026-12-23 | 0 | 30.0K | −30.0K | −$542.00 |


---

## ether.fi (ETHFI)

**Price:** $0.36    **Circulating:** 0 ETHFI    **AF balance:** 0 ETHFI    **Total staked:** 0 ETHFI

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 ETHFI | $0 | today @ $0.36 | 0.0000% |
| 7d | ⚠ 5/7d partial | 0 | 103.4K | 🟢 −103.4K ETHFI | −$38.5K | per-day (100%) | 0.0000% |
| 30d | 28/30d | 0 | 584.8K | 🟢 −584.8K ETHFI | −$223.9K | per-day (100%) | 0.0000% |
| 90d | 88/90d | 0 | 1.27M | 🟢 −1.27M ETHFI | −$646.5K | per-day (100%) | 0.0000% |

Sign convention: positive = supply hitting market (net seller); negative = protocol absorbing more than it emits (net buyer). 🟢 = net buyer, 🔴 = net seller.

### Component coverage

| Component | Source | Verification | Note |
|---|---|---|---|
| unlocks | — | n/a | No editorial unlock schedule yet — ETHFI mostly vested per CGS |
| buybacks | data/onchain/proxy/ether-fi/buybacks.json | proxy | Aggregated dailyRevenue across 3 DL sub-protocols × 10% accrual (DAO Proposal #8: 5% buyback+burn + 5% sETHFI distributions). Excludes $50M discretionary treasury buyback (Nov 2025). |
| burns | — | n/a | >85% of bought ETHFI is burned per notes |
| treasury_accumulation | — | n/a |  |
| treasury_sells | — | n/a |  |
| net_staking_lockups | — | n/a |  |

### Recent daily series (last 14 days)

| Date | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) |
|---|---|---|---|---|
| 2026-12-10 | 0 | 23.6K | −23.6K | −$8.4K |
| 2026-12-11 | 0 | 26.9K | −26.9K | −$9.2K |
| 2026-12-12 | 0 | 21.1K | −21.1K | −$7.4K |
| 2026-12-13 | 0 | 19.0K | −19.0K | −$6.5K |
| 2026-12-14 | 0 | 22.9K | −22.9K | −$8.0K |
| 2026-12-15 | 0 | 24.0K | −24.0K | −$7.9K |
| 2026-12-16 | 0 | 22.5K | −22.5K | −$7.7K |
| 2026-12-17 | 0 | 24.5K | −24.5K | −$8.7K |
| 2026-12-18 | 0 | 27.5K | −27.5K | −$10.1K |
| 2026-12-19 | 0 | 19.6K | −19.6K | −$7.5K |
| 2026-12-20 | 0 | 18.1K | −18.1K | −$7.0K |
| 2026-12-21 | 0 | 22.5K | −22.5K | −$8.6K |
| 2026-12-22 | 0 | 22.0K | −22.0K | −$7.8K |
| 2026-12-23 | 0 | 21.1K | −21.1K | −$7.6K |


---

## CoW Protocol (COW)

**Price:** $0.11    **Circulating:** 0 COW    **AF balance:** 0 COW    **Total staked:** 0 COW

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 COW | $0 | today @ $0.11 | 0.0000% |
| 7d | ⚠ 4/7d partial | 0 | 987.3K | 🟢 −987.3K COW | −$96.3K | per-day (100%) | 0.0000% |
| 30d | 27/30d | 0 | 21.52M | 🟢 −21.52M COW | −$1.93M | per-day (100%) | 0.0000% |
| 90d | 87/90d | 0 | 42.46M | 🟢 −42.46M COW | −$4.32M | per-day (100%) | 0.0000% |

Sign convention: positive = supply hitting market (net seller); negative = protocol absorbing more than it emits (net buyer). 🟢 = net buyer, 🔴 = net seller.

### Component coverage

| Component | Source | Verification | Note |
|---|---|---|---|
| unlocks | — | n/a | No editorial unlock schedule yet |
| buybacks | data/onchain/proxy/cowswap/buybacks.json | proxy | DL daily revenue × 0.8 (CIP-38 treasury-level buybacks; DL holdersRevenue null — fees fallback) |
| burns | — | n/a |  |
| treasury_accumulation | — | n/a |  |
| treasury_sells | — | n/a |  |
| net_staking_lockups | — | n/a |  |

### Recent daily series (last 14 days)

| Date | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) |
|---|---|---|---|---|
| 2026-12-09 | 0 | 619.6K | −619.6K | −$51.4K |
| 2026-12-10 | 0 | 259.6K | −259.6K | −$22.1K |
| 2026-12-11 | 0 | 217.2K | −217.2K | −$17.3K |
| 2026-12-12 | 0 | 126.0K | −126.0K | −$10.3K |
| 2026-12-13 | 0 | 347.8K | −347.8K | −$28.3K |
| 2026-12-14 | 0 | 314.2K | −314.2K | −$25.6K |
| 2026-12-15 | 0 | 527.6K | −527.6K | −$41.9K |
| 2026-12-16 | 0 | 545.5K | −545.5K | −$43.4K |
| 2026-12-17 | 0 | 446.4K | −446.4K | −$36.7K |
| 2026-12-18 | 0 | 385.6K | −385.6K | −$32.6K |
| 2026-12-19 | 0 | 250.6K | −250.6K | −$23.5K |
| 2026-12-20 | 0 | 224.8K | −224.8K | −$22.0K |
| 2026-12-21 | 0 | 215.8K | −215.8K | −$21.1K |
| 2026-12-22 | 0 | 296.1K | −296.1K | −$29.7K |


---
