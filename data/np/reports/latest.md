# Net Pressure (TP) — Cohort Snapshot

**Generated:** 2026-12-11T10:14:01.661Z
**As-of:** 2026-12-11

Formula:

```
Net Pressure = (Unlocks + Treasury Sells) − (Buybacks + Burns + Treasury accumulation + Net staking lockups)
```

Coverage is per-protocol. Components without an on-chain source contribute zero and are flagged `verification: n/a` in the component table for that protocol.

Unlocks are **sell-probability weighted** (team 0.10, foundation/emissions 0.30-0.40, airdrop 0.20) so scheduled vesting that is mostly re-staked does not overstate market pressure. Gross (100% sell-through) net pressure is carried alongside as `net_pressure_usd_gross`. HM is unaffected — it uses gross 24mo unlocks for Adjusted MCap.

## Hyperliquid (HYPE)

**Price:** $59.11    **Circulating:** 617.40M HYPE    **AF balance:** 50.21M HYPE    **Total staked:** 435.40M HYPE (70.5% of circ)

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | 1/1d | 0 | 8.2K | 🟢 −8.2K HYPE | −$484.7K | today @ $59.11 | -0.0008% |
| 7d | 7/7d | 9.92M | 111.9K | 🔴 +753.9K HYPE | +$44.56M | today @ $59.11 | 0.0754% |
| 30d | 30/30d | 17.45M | 409.7K | 🔴 +2.38M HYPE | +$140.55M | today @ $59.11 | 0.2378% |
| 90d | 90/90d | 52.34M | 787.5K | 🔴 +1.46M HYPE | +$86.25M | today @ $59.11 | 0.1459% |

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
| 2026-11-28 | 0 | 3.5K | −29.9K | −$1.77M |
| 2026-11-29 | 7.53M | 4.6K | +2.97M | +$175.31M |
| 2026-11-30 | 0 | 27.7K | −27.7K | −$1.64M |
| 2026-12-01 | 0 | 37.2K | −37.2K | −$2.20M |
| 2026-12-02 | 0 | 10.0K | −106.5K | −$6.30M |
| 2026-12-03 | 0 | 9.4K | −80.5K | −$4.76M |
| 2026-12-04 | 0 | 10.4K | −10.4K | −$611.9K |
| 2026-12-05 | 0 | 19.7K | −19.7K | −$1.17M |
| 2026-12-06 | 9.92M | 4.2K | +951.8K | +$56.26M |
| 2026-12-07 | 0 | 762 | −762 | −$45.0K |
| 2026-12-08 | 0 | 13.6K | −13.6K | −$805.3K |
| 2026-12-09 | 0 | 36.7K | −126.9K | −$7.50M |
| 2026-12-10 | 0 | 28.7K | −28.7K | −$1.69M |
| 2026-12-11 | 0 | 8.2K | −8.2K | −$484.7K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-29 | 7.53M | $445.18M |
| 2027-01-06 | 9.92M | $586.17M |
| 2027-01-29 | 7.53M | $445.18M |
| 2027-02-06 | 9.92M | $586.17M |
| 2027-03-01 | 7.53M | $445.18M |
| 2027-03-06 | 9.92M | $586.17M |
| 2027-03-29 | 7.53M | $445.18M |
| 2027-04-06 | 9.92M | $586.17M |


---

## Aave (AAVE)

**Price:** $88.80    **Circulating:** 0 AAVE    **AF balance:** 0 AAVE    **Total staked:** 0 AAVE

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 AAVE | $0 | today @ $88.80 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | 🟢 −5.9K AAVE | −$528.1K | today @ $88.80 | 0.0000% |
| 30d | ⚠ 1/30d partial | 0 | 6.7K | 🟢 −46.2K AAVE | −$4.11M | today @ $88.80 | 0.0000% |
| 90d | ⚠ 1/90d partial | 0 | 6.7K | 🟢 −89.4K AAVE | −$7.94M | today @ $88.80 | 0.0000% |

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
| 2026-11-10 | 0 | 0 | 0 | $0 |
| 2026-11-13 | 0 | 0 | 0 | $0 |
| 2026-11-14 | 0 | 0 | −1.4K | −$127.6K |
| 2026-11-17 | 0 | 0 | −3.0K | −$262.4K |
| 2026-11-19 | 0 | 0 | 0 | $0 |
| 2026-11-21 | 0 | 0 | −20.7K | −$1.84M |
| 2026-11-25 | 0 | 0 | 0 | $0 |
| 2026-11-26 | 0 | 0 | 0 | $0 |
| 2026-11-27 | 0 | 0 | 0 | $0 |
| 2026-11-28 | 0 | 0 | −7.3K | −$651.4K |
| 2026-11-29 | 0 | 0 | −1.2K | −$102.2K |
| 2026-12-04 | 0 | 6.7K | −6.7K | −$592.5K |
| 2026-12-06 | 0 | 0 | −5.9K | −$528.1K |
| 2026-12-10 | 0 | 0 | 0 | $0 |


---

## Sky (SKY)

**Price:** $0.04    **Circulating:** 0 SKY    **AF balance:** 0 SKY    **Total staked:** 0 SKY

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 SKY | $0 | today @ $0.04 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | 🟢 −73.62M SKY | −$2.97M | today @ $0.04 | 0.0000% |
| 30d | ⚠ 0/30d partial | 0 | 0 | 🟢 −92.30M SKY | −$3.72M | today @ $0.04 | 0.0000% |
| 90d | ⚠ 0/90d partial | 0 | 0 | 🟢 −209.69M SKY | −$8.46M | today @ $0.04 | 0.0000% |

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
| 2026-11-07 | 0 | 0 | −1.07M | −$43.2K |
| 2026-11-10 | 0 | 0 | 0 | $0 |
| 2026-11-13 | 0 | 0 | −1.34M | −$54.2K |
| 2026-11-14 | 0 | 0 | −497.7K | −$20.1K |
| 2026-11-17 | 0 | 0 | −5.69M | −$229.4K |
| 2026-11-19 | 0 | 0 | −3.71M | −$149.7K |
| 2026-11-21 | 0 | 0 | 0 | $0 |
| 2026-11-25 | 0 | 0 | 0 | $0 |
| 2026-11-26 | 0 | 0 | −7.43M | −$299.8K |
| 2026-11-27 | 0 | 0 | 0 | $0 |
| 2026-11-28 | 0 | 0 | 0 | $0 |
| 2026-11-29 | 0 | 0 | 0 | $0 |
| 2026-12-06 | 0 | 0 | −73.62M | −$2.97M |
| 2026-12-10 | 0 | 0 | 0 | $0 |


---

## Lighter (LIT)

**Price:** $1.96    **Circulating:** 0 LIT    **AF balance:** 0 LIT    **Total staked:** 0 LIT

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 LIT | $0 | today @ $1.96 | 0.0000% |
| 7d | ⚠ 4/7d partial | 0 | 1.26M | 🟢 −1.26M LIT | −$2.57M | per-day (100%) | 0.0000% |
| 30d | 27/30d | 0 | 2.56M | 🟢 −2.56M LIT | −$6.04M | per-day (100%) | 0.0000% |
| 90d | 87/90d | 0 | 4.59M | 🟢 −4.59M LIT | −$13.09M | per-day (100%) | 0.0000% |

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
| 2026-11-25 | 0 | 39.5K | −39.5K | −$94.3K |
| 2026-11-26 | 0 | 40.6K | −40.6K | −$97.3K |
| 2026-11-27 | 0 | 39.9K | −39.9K | −$98.5K |
| 2026-11-28 | 0 | 28.4K | −28.4K | −$75.9K |
| 2026-11-29 | 0 | 27.1K | −27.1K | −$69.3K |
| 2026-11-30 | 0 | 37.2K | −37.2K | −$106.3K |
| 2026-12-01 | 0 | 44.2K | −44.2K | −$127.1K |
| 2026-12-02 | 0 | 34.6K | −34.6K | −$99.2K |
| 2026-12-03 | 0 | 95.4K | −95.4K | −$257.8K |
| 2026-12-04 | 0 | 254.1K | −254.1K | −$628.9K |
| 2026-12-05 | 0 | 338.2K | −338.2K | −$696.4K |
| 2026-12-06 | 0 | 307.4K | −307.4K | −$642.7K |
| 2026-12-07 | 0 | 429.9K | −429.9K | −$886.9K |
| 2026-12-08 | 0 | 181.8K | −181.8K | −$342.6K |


---

## Morpho (MORPHO)

**Price:** $1.27    **Circulating:** 0 MORPHO    **AF balance:** 0 MORPHO    **Total staked:** 0 MORPHO

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 202.7K | 0 | 🔴 +97.4K MORPHO | +$123.7K | today @ $1.27 | 0.0000% |
| 7d | ⚠ 0/7d partial | 1.42M | 0 | 🔴 +681.5K MORPHO | +$865.6K | today @ $1.27 | 0.0000% |
| 30d | ⚠ 0/30d partial | 7.08M | 0 | 🔴 +3.12M MORPHO | +$3.96M | today @ $1.27 | 0.0000% |
| 90d | ⚠ 0/90d partial | 19.24M | 0 | 🔴 +8.96M MORPHO | +$11.38M | today @ $1.27 | 0.0000% |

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
| 2026-11-28 | 202.7K | 0 | +97.4K | +$123.7K |
| 2026-11-29 | 202.7K | 0 | +97.4K | +$123.7K |
| 2026-11-30 | 202.7K | 0 | +97.4K | +$123.7K |
| 2026-12-01 | 202.7K | 0 | +97.4K | +$123.7K |
| 2026-12-02 | 202.7K | 0 | +97.4K | +$123.7K |
| 2026-12-03 | 202.7K | 0 | +97.4K | +$123.7K |
| 2026-12-04 | 202.7K | 0 | +97.4K | +$123.7K |
| 2026-12-05 | 202.7K | 0 | +97.4K | +$123.7K |
| 2026-12-06 | 202.7K | 0 | +97.4K | +$123.7K |
| 2026-12-07 | 202.7K | 0 | +97.4K | +$123.7K |
| 2026-12-08 | 202.7K | 0 | +97.4K | +$123.7K |
| 2026-12-09 | 202.7K | 0 | +97.4K | +$123.7K |
| 2026-12-10 | 202.7K | 0 | +97.4K | +$123.7K |
| 2026-12-11 | 202.7K | 0 | +97.4K | +$123.7K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-12 | 202.7K | $257.4K |
| 2026-12-13 | 202.7K | $257.4K |
| 2026-12-14 | 202.7K | $257.4K |
| 2026-12-15 | 202.7K | $257.4K |
| 2026-12-16 | 202.7K | $257.4K |
| 2026-12-17 | 202.7K | $257.4K |
| 2026-12-18 | 202.7K | $257.4K |
| 2026-12-19 | 202.7K | $257.4K |


---

## Pendle (PENDLE)

**Price:** $0.92    **Circulating:** 0 PENDLE    **AF balance:** 0 PENDLE    **Total staked:** 0 PENDLE

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 PENDLE | $0 | today @ $0.92 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | · 0 PENDLE | $0 | today @ $0.92 | 0.0000% |
| 30d | ⚠ 0/30d partial | 0 | 0 | · 0 PENDLE | $0 | today @ $0.92 | 0.0000% |
| 90d | ⚠ 0/90d partial | 0 | 0 | · 0 PENDLE | $0 | today @ $0.92 | 0.0000% |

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

**Price:** $0.15    **Circulating:** 0 JTO    **AF balance:** 0 JTO    **Total staked:** 0 JTO

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 JTO | $0 | today @ $0.15 | 0.0000% |
| 7d | ⚠ 0/7d partial | 1.25M | 0 | 🔴 +428.6K JTO | +$63.8K | today @ $0.15 | 0.0000% |
| 30d | ⚠ 0/30d partial | 15.66M | 0 | 🔴 +5.36M JTO | +$797.7K | today @ $0.15 | 0.0000% |
| 90d | ⚠ 0/90d partial | 53.23M | 0 | 🔴 +18.22M JTO | +$2.71M | today @ $0.15 | 0.0000% |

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
| 2026-11-23 | 626.2K | 0 | +214.3K | +$31.9K |
| 2026-11-24 | 626.2K | 0 | +214.3K | +$31.9K |
| 2026-11-25 | 626.2K | 0 | +214.3K | +$31.9K |
| 2026-11-26 | 626.2K | 0 | +214.3K | +$31.9K |
| 2026-11-27 | 626.2K | 0 | +214.3K | +$31.9K |
| 2026-11-28 | 626.2K | 0 | +214.3K | +$31.9K |
| 2026-11-29 | 626.2K | 0 | +214.3K | +$31.9K |
| 2026-11-30 | 626.2K | 0 | +214.3K | +$31.9K |
| 2026-12-01 | 626.2K | 0 | +214.3K | +$31.9K |
| 2026-12-02 | 626.2K | 0 | +214.3K | +$31.9K |
| 2026-12-03 | 626.2K | 0 | +214.3K | +$31.9K |
| 2026-12-04 | 626.2K | 0 | +214.3K | +$31.9K |
| 2026-12-05 | 626.2K | 0 | +214.3K | +$31.9K |
| 2026-12-06 | 626.2K | 0 | +214.3K | +$31.9K |


---

## Jupiter (JUP)

**Price:** $0.19    **Circulating:** 0 JUP    **AF balance:** 0 JUP    **Total staked:** 0 JUP

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 JUP | $0 | today @ $0.19 | 0.0000% |
| 7d | ⚠ 3/7d partial | 0 | 1.87M | 🟢 −1.87M JUP | −$371.6K | per-day (100%) | 0.0000% |
| 30d | 26/30d | 53.47M | 16.66M | 🟢 −1.10M JUP | −$380.9K | per-day (100%) | 0.0000% |
| 90d | 86/90d | 160.41M | 31.80M | 🔴 +14.86M JUP | +$4.92M | per-day (100%) | 0.0000% |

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
| 2026-11-24 | 0 | 211.9K | −211.9K | −$50.2K |
| 2026-11-25 | 0 | 275.5K | −275.5K | −$60.9K |
| 2026-11-26 | 0 | 180.5K | −180.5K | −$40.8K |
| 2026-11-27 | 53.47M | 202.0K | +15.35M | +$3.63M |
| 2026-11-28 | 0 | 161.1K | −161.1K | −$40.0K |
| 2026-11-29 | 0 | 204.8K | −204.8K | −$48.8K |
| 2026-11-30 | 0 | 211.5K | −211.5K | −$52.8K |
| 2026-12-01 | 0 | 201.7K | −201.7K | −$50.0K |
| 2026-12-02 | 0 | 409.2K | −409.2K | −$97.7K |
| 2026-12-03 | 0 | 1.06M | −1.06M | −$240.7K |
| 2026-12-04 | 0 | 888.8K | −888.8K | −$211.0K |
| 2026-12-05 | 0 | 751.7K | −751.7K | −$146.1K |
| 2026-12-06 | 0 | 598.0K | −598.0K | −$115.5K |
| 2026-12-07 | 0 | 521.0K | −521.0K | −$110.1K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-27 | 53.47M | $10.22M |
| 2027-01-27 | 53.47M | $10.22M |
| 2027-02-27 | 53.47M | $10.22M |
| 2027-03-27 | 53.47M | $10.22M |
| 2027-04-27 | 53.47M | $10.22M |
| 2027-05-27 | 53.47M | $10.22M |
| 2027-06-27 | 53.47M | $10.22M |
| 2027-07-27 | 53.47M | $10.22M |


---

## Fluid (FLUID)

**Price:** $1.00    **Circulating:** 0 FLUID    **AF balance:** 0 FLUID    **Total staked:** 0 FLUID

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 9.1K | 0 | 🔴 +2.7K FLUID | +$2.7K | today @ $1.00 | 0.0000% |
| 7d | ⚠ 0/7d partial | 563.9K | 0 | 🔴 +169.2K FLUID | +$169.7K | today @ $1.00 | 0.0000% |
| 30d | ⚠ 0/30d partial | 774.0K | 0 | 🔴 +232.2K FLUID | +$232.9K | today @ $1.00 | 0.0000% |
| 90d | ⚠ 0/90d partial | 2.32M | 0 | 🔴 +696.6K FLUID | +$698.7K | today @ $1.00 | 0.0000% |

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
| 2026-11-28 | 9.1K | 0 | +2.7K | +$2.7K |
| 2026-11-29 | 9.1K | 0 | +2.7K | +$2.7K |
| 2026-11-30 | 9.1K | 0 | +2.7K | +$2.7K |
| 2026-12-01 | 9.1K | 0 | +2.7K | +$2.7K |
| 2026-12-02 | 9.1K | 0 | +2.7K | +$2.7K |
| 2026-12-03 | 9.1K | 0 | +2.7K | +$2.7K |
| 2026-12-04 | 9.1K | 0 | +2.7K | +$2.7K |
| 2026-12-05 | 509.1K | 0 | +152.7K | +$153.2K |
| 2026-12-06 | 9.1K | 0 | +2.7K | +$2.7K |
| 2026-12-07 | 9.1K | 0 | +2.7K | +$2.7K |
| 2026-12-08 | 9.1K | 0 | +2.7K | +$2.7K |
| 2026-12-09 | 9.1K | 0 | +2.7K | +$2.7K |
| 2026-12-10 | 9.1K | 0 | +2.7K | +$2.7K |
| 2026-12-11 | 9.1K | 0 | +2.7K | +$2.7K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-12 | 9.1K | $9.2K |
| 2026-12-13 | 9.1K | $9.2K |
| 2026-12-14 | 9.1K | $9.2K |
| 2026-12-15 | 9.1K | $9.2K |
| 2026-12-16 | 9.1K | $9.2K |
| 2026-12-17 | 9.1K | $9.2K |
| 2026-12-18 | 9.1K | $9.2K |
| 2026-12-19 | 9.1K | $9.2K |


---

## Collector Crypt (CARDS)

**Price:** $0.13    **Circulating:** 0 CARDS    **AF balance:** 0 CARDS    **Total staked:** 0 CARDS

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 CARDS | $0 | today @ $0.13 | 0.0000% |
| 7d | ⚠ 1/7d partial | 0 | 11.1K | 🟢 −11.1K CARDS | −$1.4K | per-day (100%) | 0.0000% |
| 30d | ⚠ 11/30d partial | 44.67M | 820.0K | 🔴 +11.12M CARDS | +$1.40M | per-day (92%) | 0.0000% |
| 90d | ⚠ 62/90d partial | 134.02M | 39.05M | 🟢 −3.24M CARDS | −$428.7K | per-day (97%) | 0.0000% |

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
| 2026-11-10 | 0 | 12.5K | −12.5K | −$2.8K |
| 2026-11-11 | 0 | 16.3K | −16.3K | −$3.7K |
| 2026-11-12 | 0 | 27.0K | −27.0K | −$5.2K |
| 2026-11-13 | 0 | 23.1K | −23.1K | −$4.5K |
| 2026-11-14 | 0 | 8.0K | −8.0K | −$1.6K |
| 2026-11-15 | 0 | 11.8K | −11.8K | −$1.9K |
| 2026-11-19 | 0 | 60.2K | −60.2K | −$9.6K |
| 2026-11-20 | 0 | 47.8K | −47.8K | −$7.9K |
| 2026-11-21 | 0 | 16.7K | −16.7K | −$2.4K |
| 2026-11-22 | 0 | 17.1K | −17.1K | −$2.7K |
| 2026-11-23 | 0 | 488.7K | −488.7K | −$77.4K |
| 2026-12-01 | 44.67M | 0 | +11.94M | +$1.53M |
| 2026-12-04 | 0 | 108.5K | −108.5K | −$16.8K |
| 2026-12-09 | 0 | 11.1K | −11.1K | −$1.4K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2027-01-01 | 44.67M | $5.74M |
| 2027-02-01 | 44.67M | $5.74M |
| 2027-03-01 | 44.67M | $5.74M |
| 2027-04-01 | 44.67M | $5.74M |
| 2027-05-01 | 44.67M | $5.74M |
| 2027-06-01 | 44.67M | $5.74M |
| 2027-07-01 | 44.67M | $5.74M |
| 2027-08-01 | 44.67M | $5.74M |


---

## pump.fun (PUMP)

**Price:** $0.00    **Circulating:** 0 PUMP    **AF balance:** 0 PUMP    **Total staked:** 0 PUMP

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 359.91M | 0 | 🔴 +160.31M PUMP | +$378.3K | today @ $0.00 | 0.0000% |
| 7d | ⚠ 4/7d partial | 2.52B | 724.33M | 🔴 +397.83M PUMP | +$944.0K | per-day (57%) | 0.0000% |
| 30d | 27/30d | 20.80B | 5.10B | 🔴 +2.71B PUMP | +$9.55M | per-day (90%) | 0.0000% |
| 90d | 87/90d | 52.39B | 16.24B | 🔴 +4.18B PUMP | +$19.20M | per-day (97%) | 0.0000% |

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
| 2026-11-28 | 359.91M | 179.56M | −19.26M | −$50.0K |
| 2026-11-29 | 359.91M | 181.10M | −20.79M | −$52.8K |
| 2026-11-30 | 359.91M | 215.68M | −55.37M | −$147.8K |
| 2026-12-01 | 359.91M | 177.53M | −17.22M | −$48.3K |
| 2026-12-02 | 359.91M | 150.68M | +9.63M | +$27.8K |
| 2026-12-03 | 359.91M | 156.33M | +3.98M | +$11.2K |
| 2026-12-04 | 359.91M | 136.78M | +23.53M | +$61.1K |
| 2026-12-05 | 359.91M | 167.49M | −7.18M | −$15.8K |
| 2026-12-06 | 359.91M | 180.44M | −20.13M | −$44.3K |
| 2026-12-07 | 359.91M | 187.45M | −27.14M | −$64.2K |
| 2026-12-08 | 359.91M | 188.95M | −28.64M | −$66.6K |
| 2026-12-09 | 359.91M | 0 | +160.31M | +$378.3K |
| 2026-12-10 | 359.91M | 0 | +160.31M | +$378.3K |
| 2026-12-11 | 359.91M | 0 | +160.31M | +$378.3K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-12 | 10.36B | $24.45M |
| 2026-12-13 | 359.91M | $849.4K |
| 2026-12-14 | 359.91M | $849.4K |
| 2026-12-15 | 359.91M | $849.4K |
| 2026-12-16 | 359.91M | $849.4K |
| 2026-12-17 | 359.91M | $849.4K |
| 2026-12-18 | 359.91M | $849.4K |
| 2026-12-19 | 359.91M | $849.4K |


---

## LayerZero (ZRO)

**Price:** $0.63    **Circulating:** 0 ZRO    **AF balance:** 0 ZRO    **Total staked:** 0 ZRO

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 ZRO | $0 | today @ $0.63 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | · 0 ZRO | $0 | today @ $0.63 | 0.0000% |
| 30d | ⚠ 1/30d partial | 23.63M | 125.5K | 🔴 +11.34M ZRO | +$7.10M | per-day (50%) | 0.0000% |
| 90d | ⚠ 2/90d partial | 70.89M | 314.2K | 🔴 +34.07M ZRO | +$21.27M | per-day (40%) | 0.0000% |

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
| 2026-05-20 | 23.63M | 0 | +11.46M | +$7.24M |
| 2026-06-02 | 0 | 124.1K | −124.1K | −$141.2K |
| 2026-06-03 | 0 | 120.5K | −120.5K | −$154.0K |
| 2026-06-20 | 23.63M | 0 | +11.46M | +$7.24M |
| 2026-07-08 | 0 | 143.8K | −143.8K | −$134.5K |
| 2026-07-20 | 23.63M | 0 | +11.46M | +$7.24M |
| 2026-08-06 | 0 | 170.3K | −170.3K | −$131.6K |
| 2026-08-20 | 23.63M | 0 | +11.46M | +$7.24M |
| 2026-09-04 | 0 | 169.3K | −169.3K | −$191.1K |
| 2026-09-20 | 23.63M | 0 | +11.46M | +$7.24M |
| 2026-10-20 | 23.63M | 0 | +11.46M | +$7.24M |
| 2026-11-06 | 0 | 188.7K | −188.7K | −$300.3K |
| 2026-11-20 | 23.63M | 0 | +11.46M | +$7.24M |
| 2026-12-03 | 0 | 125.5K | −125.5K | −$133.7K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-20 | 23.63M | $14.91M |
| 2027-01-20 | 23.63M | $14.91M |
| 2027-02-20 | 23.63M | $14.91M |
| 2027-03-20 | 23.63M | $14.91M |
| 2027-04-20 | 23.63M | $14.91M |
| 2027-05-20 | 23.63M | $14.91M |
| 2027-06-20 | 23.63M | $14.91M |
| 2027-07-20 | 23.63M | $14.91M |


---

## Ethena (ENA)

**Price:** $0.10    **Circulating:** 0 ENA    **AF balance:** 0 ENA    **Total staked:** 0 ENA

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 10.75M | 0 | 🔴 +4.11M ENA | +$390.5K | today @ $0.10 | 0.0000% |
| 7d | ⚠ 0/7d partial | 75.22M | 0 | 🔴 +28.77M ENA | +$2.73M | today @ $0.10 | 0.0000% |
| 30d | ⚠ 0/30d partial | 322.39M | 0 | 🔴 +123.30M ENA | +$11.72M | today @ $0.10 | 0.0000% |
| 90d | ⚠ 0/90d partial | 967.16M | 0 | 🔴 +369.89M ENA | +$35.15M | today @ $0.10 | 0.0000% |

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
| 2026-11-28 | 10.75M | 0 | +4.11M | +$390.5K |
| 2026-11-29 | 10.75M | 0 | +4.11M | +$390.5K |
| 2026-11-30 | 10.75M | 0 | +4.11M | +$390.5K |
| 2026-12-01 | 10.75M | 0 | +4.11M | +$390.5K |
| 2026-12-02 | 10.75M | 0 | +4.11M | +$390.5K |
| 2026-12-03 | 10.75M | 0 | +4.11M | +$390.5K |
| 2026-12-04 | 10.75M | 0 | +4.11M | +$390.5K |
| 2026-12-05 | 10.75M | 0 | +4.11M | +$390.5K |
| 2026-12-06 | 10.75M | 0 | +4.11M | +$390.5K |
| 2026-12-07 | 10.75M | 0 | +4.11M | +$390.5K |
| 2026-12-08 | 10.75M | 0 | +4.11M | +$390.5K |
| 2026-12-09 | 10.75M | 0 | +4.11M | +$390.5K |
| 2026-12-10 | 10.75M | 0 | +4.11M | +$390.5K |
| 2026-12-11 | 10.75M | 0 | +4.11M | +$390.5K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-12 | 10.75M | $1.02M |
| 2026-12-13 | 10.75M | $1.02M |
| 2026-12-14 | 10.75M | $1.02M |
| 2026-12-15 | 10.75M | $1.02M |
| 2026-12-16 | 10.75M | $1.02M |
| 2026-12-17 | 10.75M | $1.02M |
| 2026-12-18 | 10.75M | $1.02M |
| 2026-12-19 | 10.75M | $1.02M |


---

## Aerodrome (AERO)

**Price:** $0.33    **Circulating:** 0 AERO    **AF balance:** 0 AERO    **Total staked:** 0 AERO

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 AERO | $0 | today @ $0.33 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | · 0 AERO | $0 | today @ $0.33 | 0.0000% |
| 30d | ⚠ 0/30d partial | 0 | 0 | · 0 AERO | $0 | today @ $0.33 | 0.0000% |
| 90d | ⚠ 0/90d partial | 0 | 0 | · 0 AERO | $0 | today @ $0.33 | 0.0000% |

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
| 7d | ⚠ 4/7d partial | 0 | 593.4K | 🟢 −593.4K DYDX | −$31.4K | per-day (100%) | 0.0000% |
| 30d | 27/30d | 0 | 2.66M | 🟢 −2.66M DYDX | −$187.1K | per-day (100%) | 0.0000% |
| 90d | 87/90d | 0 | 6.98M | 🟢 −6.98M DYDX | −$708.4K | per-day (100%) | 0.0000% |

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
| 2026-11-25 | 0 | 238.9K | −238.9K | −$16.7K |
| 2026-11-26 | 0 | 42.3K | −42.3K | −$2.9K |
| 2026-11-27 | 0 | 46.2K | −46.2K | −$3.2K |
| 2026-11-28 | 0 | 14.3K | −14.3K | −$1.0K |
| 2026-11-29 | 0 | 20.4K | −20.4K | −$1.4K |
| 2026-11-30 | 0 | 20.3K | −20.3K | −$1.4K |
| 2026-12-01 | 0 | 95.9K | −95.9K | −$6.9K |
| 2026-12-02 | 0 | 21.2K | −21.2K | −$1.5K |
| 2026-12-03 | 0 | 187.9K | −187.9K | −$13.3K |
| 2026-12-04 | 0 | 129.0K | −129.0K | −$8.9K |
| 2026-12-05 | 0 | 133.3K | −133.3K | −$7.2K |
| 2026-12-06 | 0 | 107.4K | −107.4K | −$5.6K |
| 2026-12-07 | 0 | 172.1K | −172.1K | −$9.2K |
| 2026-12-08 | 0 | 180.6K | −180.6K | −$9.5K |


---

## Meteora (MET)

**Price:** $0.17    **Circulating:** 0 MET    **AF balance:** 0 MET    **Total staked:** 0 MET

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 291.3K | 0 | 🔴 +110.1K MET | +$18.3K | today @ $0.17 | 0.0000% |
| 7d | ⚠ 0/7d partial | 2.04M | 0 | 🔴 +770.9K MET | +$127.8K | today @ $0.17 | 0.0000% |
| 30d | ⚠ 0/30d partial | 8.74M | 0 | 🔴 +3.30M MET | +$547.8K | today @ $0.17 | 0.0000% |
| 90d | ⚠ 0/90d partial | 26.21M | 0 | 🔴 +9.91M MET | +$1.64M | today @ $0.17 | 0.0000% |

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
| 2026-11-28 | 291.3K | 0 | +110.1K | +$18.3K |
| 2026-11-29 | 291.3K | 0 | +110.1K | +$18.3K |
| 2026-11-30 | 291.3K | 0 | +110.1K | +$18.3K |
| 2026-12-01 | 291.3K | 0 | +110.1K | +$18.3K |
| 2026-12-02 | 291.3K | 0 | +110.1K | +$18.3K |
| 2026-12-03 | 291.3K | 0 | +110.1K | +$18.3K |
| 2026-12-04 | 291.3K | 0 | +110.1K | +$18.3K |
| 2026-12-05 | 291.3K | 0 | +110.1K | +$18.3K |
| 2026-12-06 | 291.3K | 0 | +110.1K | +$18.3K |
| 2026-12-07 | 291.3K | 0 | +110.1K | +$18.3K |
| 2026-12-08 | 291.3K | 0 | +110.1K | +$18.3K |
| 2026-12-09 | 291.3K | 0 | +110.1K | +$18.3K |
| 2026-12-10 | 291.3K | 0 | +110.1K | +$18.3K |
| 2026-12-11 | 291.3K | 0 | +110.1K | +$18.3K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-12 | 291.3K | $48.3K |
| 2026-12-13 | 291.3K | $48.3K |
| 2026-12-14 | 291.3K | $48.3K |
| 2026-12-15 | 291.3K | $48.3K |
| 2026-12-16 | 291.3K | $48.3K |
| 2026-12-17 | 291.3K | $48.3K |
| 2026-12-18 | 291.3K | $48.3K |
| 2026-12-19 | 291.3K | $48.3K |


---

## Sanctum (CLOUD)

**Price:** $0.05    **Circulating:** 0 CLOUD    **AF balance:** 0 CLOUD    **Total staked:** 0 CLOUD

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 347.8K | 0 | 🔴 +118.1K CLOUD | +$5.7K | today @ $0.05 | 0.0000% |
| 7d | ⚠ 0/7d partial | 2.43M | 0 | 🔴 +826.5K CLOUD | +$39.9K | today @ $0.05 | 0.0000% |
| 30d | ⚠ 0/30d partial | 10.43M | 0 | 🔴 +3.54M CLOUD | +$171.0K | today @ $0.05 | 0.0000% |
| 90d | ⚠ 0/90d partial | 46.30M | 0 | 🔴 +15.13M CLOUD | +$730.3K | today @ $0.05 | 0.0000% |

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
| 2026-11-28 | 347.8K | 0 | +118.1K | +$5.7K |
| 2026-11-29 | 347.8K | 0 | +118.1K | +$5.7K |
| 2026-11-30 | 347.8K | 0 | +118.1K | +$5.7K |
| 2026-12-01 | 347.8K | 0 | +118.1K | +$5.7K |
| 2026-12-02 | 347.8K | 0 | +118.1K | +$5.7K |
| 2026-12-03 | 347.8K | 0 | +118.1K | +$5.7K |
| 2026-12-04 | 347.8K | 0 | +118.1K | +$5.7K |
| 2026-12-05 | 347.8K | 0 | +118.1K | +$5.7K |
| 2026-12-06 | 347.8K | 0 | +118.1K | +$5.7K |
| 2026-12-07 | 347.8K | 0 | +118.1K | +$5.7K |
| 2026-12-08 | 347.8K | 0 | +118.1K | +$5.7K |
| 2026-12-09 | 347.8K | 0 | +118.1K | +$5.7K |
| 2026-12-10 | 347.8K | 0 | +118.1K | +$5.7K |
| 2026-12-11 | 347.8K | 0 | +118.1K | +$5.7K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-12 | 347.8K | $16.8K |
| 2026-12-13 | 347.8K | $16.8K |
| 2026-12-14 | 347.8K | $16.8K |
| 2026-12-15 | 347.8K | $16.8K |
| 2026-12-16 | 347.8K | $16.8K |
| 2026-12-17 | 347.8K | $16.8K |
| 2026-12-18 | 347.8K | $16.8K |
| 2026-12-19 | 347.8K | $16.8K |


---

## Drift (DRIFT)

**Price:** $0.01    **Circulating:** 0 DRIFT    **AF balance:** 0 DRIFT    **Total staked:** 0 DRIFT

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 644.2K | 0 | 🔴 +302.8K DRIFT | +$2.1K | today @ $0.01 | 0.0000% |
| 7d | ⚠ 0/7d partial | 4.51M | 0 | 🔴 +2.12M DRIFT | +$14.8K | today @ $0.01 | 0.0000% |
| 30d | ⚠ 0/30d partial | 19.33M | 0 | 🔴 +9.08M DRIFT | +$63.5K | today @ $0.01 | 0.0000% |
| 90d | ⚠ 0/90d partial | 57.98M | 0 | 🔴 +27.25M DRIFT | +$190.6K | today @ $0.01 | 0.0000% |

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
| 2026-11-28 | 644.2K | 0 | +302.8K | +$2.1K |
| 2026-11-29 | 644.2K | 0 | +302.8K | +$2.1K |
| 2026-11-30 | 644.2K | 0 | +302.8K | +$2.1K |
| 2026-12-01 | 644.2K | 0 | +302.8K | +$2.1K |
| 2026-12-02 | 644.2K | 0 | +302.8K | +$2.1K |
| 2026-12-03 | 644.2K | 0 | +302.8K | +$2.1K |
| 2026-12-04 | 644.2K | 0 | +302.8K | +$2.1K |
| 2026-12-05 | 644.2K | 0 | +302.8K | +$2.1K |
| 2026-12-06 | 644.2K | 0 | +302.8K | +$2.1K |
| 2026-12-07 | 644.2K | 0 | +302.8K | +$2.1K |
| 2026-12-08 | 644.2K | 0 | +302.8K | +$2.1K |
| 2026-12-09 | 644.2K | 0 | +302.8K | +$2.1K |
| 2026-12-10 | 644.2K | 0 | +302.8K | +$2.1K |
| 2026-12-11 | 644.2K | 0 | +302.8K | +$2.1K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-12 | 644.2K | $4.5K |
| 2026-12-13 | 644.2K | $4.5K |
| 2026-12-14 | 644.2K | $4.5K |
| 2026-12-15 | 644.2K | $4.5K |
| 2026-12-16 | 644.2K | $4.5K |
| 2026-12-17 | 644.2K | $4.5K |
| 2026-12-18 | 644.2K | $4.5K |
| 2026-12-19 | 644.2K | $4.5K |


---

## Uniswap (UNI)

**Price:** $3.76    **Circulating:** 0 UNI    **AF balance:** 0 UNI    **Total staked:** 0 UNI

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 UNI | $0 | today @ $3.76 | 0.0000% |
| 7d | ⚠ 5/7d partial | 0 | 451.2K | 🟢 −451.2K UNI | −$1.71M | per-day (100%) | 0.0000% |
| 30d | 28/30d | 0 | 1.55M | 🟢 −1.55M UNI | −$7.18M | per-day (100%) | 0.0000% |
| 90d | 88/90d | 0 | 3.95M | 🟢 −3.95M UNI | −$25.45M | per-day (100%) | 0.0000% |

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
| 2026-11-26 | 0 | 21.8K | −21.8K | −$103.2K |
| 2026-11-27 | 0 | 37.3K | −37.3K | −$173.6K |
| 2026-11-28 | 0 | 19.3K | −19.3K | −$92.9K |
| 2026-11-29 | 0 | 20.0K | −20.0K | −$93.5K |
| 2026-11-30 | 0 | 45.8K | −45.8K | −$212.9K |
| 2026-12-01 | 0 | 36.4K | −36.4K | −$175.5K |
| 2026-12-02 | 0 | 34.3K | −34.3K | −$165.1K |
| 2026-12-03 | 0 | 138.9K | −138.9K | −$657.8K |
| 2026-12-04 | 0 | 102.0K | −102.0K | −$462.7K |
| 2026-12-05 | 0 | 233.5K | −233.5K | −$869.7K |
| 2026-12-06 | 0 | 65.3K | −65.3K | −$244.8K |
| 2026-12-07 | 0 | 61.8K | −61.8K | −$247.6K |
| 2026-12-08 | 0 | 35.9K | −35.9K | −$140.4K |
| 2026-12-09 | 0 | 54.7K | −54.7K | −$210.6K |


---

## Raydium (RAY)

**Price:** $1.16    **Circulating:** 0 RAY    **AF balance:** 0 RAY    **Total staked:** 0 RAY

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 RAY | $0 | today @ $1.16 | 0.0000% |
| 7d | ⚠ 5/7d partial | 0 | 123.7K | 🟢 −123.7K RAY | −$141.7K | per-day (100%) | 0.0000% |
| 30d | 28/30d | 0 | 661.1K | 🟢 −661.1K RAY | −$875.6K | per-day (100%) | 0.0000% |
| 90d | 88/90d | 0 | 3.42M | 🟢 −3.42M RAY | −$5.72M | per-day (100%) | 0.0000% |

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
| 2026-11-26 | 0 | 13.8K | −13.8K | −$18.3K |
| 2026-11-27 | 0 | 17.6K | −17.6K | −$22.8K |
| 2026-11-28 | 0 | 14.7K | −14.7K | −$19.2K |
| 2026-11-29 | 0 | 12.1K | −12.1K | −$15.5K |
| 2026-11-30 | 0 | 17.7K | −17.7K | −$22.7K |
| 2026-12-01 | 0 | 22.6K | −22.6K | −$30.4K |
| 2026-12-02 | 0 | 30.2K | −30.2K | −$40.0K |
| 2026-12-03 | 0 | 41.6K | −41.6K | −$54.6K |
| 2026-12-04 | 0 | 24.0K | −24.0K | −$31.4K |
| 2026-12-05 | 0 | 28.1K | −28.1K | −$30.1K |
| 2026-12-06 | 0 | 24.9K | −24.9K | −$26.5K |
| 2026-12-07 | 0 | 23.1K | −23.1K | −$28.5K |
| 2026-12-08 | 0 | 20.4K | −20.4K | −$24.3K |
| 2026-12-09 | 0 | 27.1K | −27.1K | −$32.4K |


---

## Euler (EUL)

**Price:** $0.71    **Circulating:** 0 EUL    **AF balance:** 0 EUL    **Total staked:** 0 EUL

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 EUL | $0 | today @ $0.71 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | · 0 EUL | $0 | today @ $0.71 | 0.0000% |
| 30d | ⚠ 1/30d partial | 0 | 0 | 🟢 −0 EUL | −$0.01 | per-day (100%) | 0.0000% |
| 90d | ⚠ 5/90d partial | 0 | 0 | 🟢 −0 EUL | −$0.34 | per-day (100%) | 0.0000% |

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
| 7d | ⚠ 3/7d partial | 0 | 9.9K | 🟢 −9.9K GNS | −$2.3K | per-day (100%) | 0.0000% |
| 30d | ⚠ 23/30d partial | 0 | 155.7K | 🟢 −155.7K GNS | −$45.3K | per-day (100%) | 0.0000% |
| 90d | 82/90d | 0 | 322.5K | 🟢 −322.5K GNS | −$117.3K | per-day (100%) | 0.0000% |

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
| 2026-11-24 | 0 | 8.3K | −8.3K | −$2.4K |
| 2026-11-25 | 0 | 29.9K | −29.9K | −$8.2K |
| 2026-11-26 | 0 | 3.5K | −3.5K | −$984.00 |
| 2026-11-27 | 0 | 9.7K | −9.7K | −$2.7K |
| 2026-11-28 | 0 | 7.4K | −7.4K | −$2.1K |
| 2026-11-29 | 0 | 9.8K | −9.8K | −$2.5K |
| 2026-11-30 | 0 | 6.4K | −6.4K | −$2.7K |
| 2026-12-01 | 0 | 5.7K | −5.7K | −$1.6K |
| 2026-12-02 | 0 | 1.2K | −1.2K | −$406.00 |
| 2026-12-03 | 0 | 4.9K | −4.9K | −$1.4K |
| 2026-12-04 | 0 | 9.6K | −9.6K | −$2.6K |
| 2026-12-05 | 0 | 8.2K | −8.2K | −$1.8K |
| 2026-12-06 | 0 | 1.8K | −1.8K | −$425.00 |
| 2026-12-07 | 0 | 1 | −1 | −$0.14 |


---

## Orca (ORCA)

**Price:** $1.01    **Circulating:** 0 ORCA    **AF balance:** 0 ORCA    **Total staked:** 0 ORCA

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 ORCA | $0 | today @ $1.01 | 0.0000% |
| 7d | ⚠ 5/7d partial | 0 | 10.8K | 🟢 −10.8K ORCA | −$11.3K | per-day (100%) | 0.0000% |
| 30d | 28/30d | 0 | 49.5K | 🟢 −49.5K ORCA | −$57.7K | per-day (100%) | 0.0000% |
| 90d | 88/90d | 0 | 441.4K | 🟢 −441.4K ORCA | −$720.6K | per-day (100%) | 0.0000% |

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
| 2026-11-26 | 0 | 1.1K | −1.1K | −$1.3K |
| 2026-11-27 | 0 | 1.3K | −1.3K | −$1.6K |
| 2026-11-28 | 0 | 616 | −616 | −$772.00 |
| 2026-11-29 | 0 | 592 | −592 | −$711.00 |
| 2026-11-30 | 0 | 1.1K | −1.1K | −$1.4K |
| 2026-12-01 | 0 | 1.2K | −1.2K | −$1.6K |
| 2026-12-02 | 0 | 1.4K | −1.4K | −$1.7K |
| 2026-12-03 | 0 | 4.0K | −4.0K | −$5.1K |
| 2026-12-04 | 0 | 4.0K | −4.0K | −$4.9K |
| 2026-12-05 | 0 | 3.6K | −3.6K | −$3.7K |
| 2026-12-06 | 0 | 1.9K | −1.9K | −$2.0K |
| 2026-12-07 | 0 | 1.9K | −1.9K | −$2.1K |
| 2026-12-08 | 0 | 1.6K | −1.6K | −$1.7K |
| 2026-12-09 | 0 | 1.7K | −1.7K | −$1.8K |


---

## Marinade Finance (MNDE)

**Price:** $0.02    **Circulating:** 0 MNDE    **AF balance:** 0 MNDE    **Total staked:** 0 MNDE

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 MNDE | $0 | today @ $0.02 | 0.0000% |
| 7d | ⚠ 5/7d partial | 0 | 1.01M | 🟢 −1.01M MNDE | −$16.9K | per-day (100%) | 0.0000% |
| 30d | 28/30d | 0 | 5.86M | 🟢 −5.86M MNDE | −$111.1K | per-day (100%) | 0.0000% |
| 90d | 88/90d | 0 | 23.49M | 🟢 −23.49M MNDE | −$524.7K | per-day (100%) | 0.0000% |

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
| 2026-11-26 | 0 | 215.5K | −215.5K | −$4.1K |
| 2026-11-27 | 0 | 211.5K | −211.5K | −$4.0K |
| 2026-11-28 | 0 | 205.8K | −205.8K | −$3.9K |
| 2026-11-29 | 0 | 213.1K | −213.1K | −$4.0K |
| 2026-11-30 | 0 | 214.9K | −214.9K | −$4.1K |
| 2026-12-01 | 0 | 215.7K | −215.7K | −$4.1K |
| 2026-12-02 | 0 | 206.7K | −206.7K | −$4.0K |
| 2026-12-03 | 0 | 206.5K | −206.5K | −$3.9K |
| 2026-12-04 | 0 | 173.8K | −173.8K | −$3.3K |
| 2026-12-05 | 0 | 195.8K | −195.8K | −$3.2K |
| 2026-12-06 | 0 | 212.8K | −212.8K | −$3.4K |
| 2026-12-07 | 0 | 193.7K | −193.7K | −$3.3K |
| 2026-12-08 | 0 | 200.2K | −200.2K | −$3.4K |
| 2026-12-09 | 0 | 206.0K | −206.0K | −$3.5K |


---

## ether.fi (ETHFI)

**Price:** $0.34    **Circulating:** 0 ETHFI    **AF balance:** 0 ETHFI    **Total staked:** 0 ETHFI

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 ETHFI | $0 | today @ $0.34 | 0.0000% |
| 7d | ⚠ 5/7d partial | 0 | 97.6K | 🟢 −97.6K ETHFI | −$36.0K | per-day (100%) | 0.0000% |
| 30d | 28/30d | 0 | 462.7K | 🟢 −462.7K ETHFI | −$209.3K | per-day (100%) | 0.0000% |
| 90d | 88/90d | 0 | 1.08M | 🟢 −1.08M ETHFI | −$620.9K | per-day (100%) | 0.0000% |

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
| 2026-11-26 | 0 | 17.2K | −17.2K | −$7.7K |
| 2026-11-27 | 0 | 19.9K | −19.9K | −$8.9K |
| 2026-11-28 | 0 | 16.1K | −16.1K | −$7.1K |
| 2026-11-29 | 0 | 14.3K | −14.3K | −$6.0K |
| 2026-11-30 | 0 | 21.3K | −21.3K | −$9.0K |
| 2026-12-01 | 0 | 23.1K | −23.1K | −$9.9K |
| 2026-12-02 | 0 | 22.0K | −22.0K | −$9.9K |
| 2026-12-03 | 0 | 16.8K | −16.8K | −$7.8K |
| 2026-12-04 | 0 | 19.1K | −19.1K | −$8.4K |
| 2026-12-05 | 0 | 21.1K | −21.1K | −$7.6K |
| 2026-12-06 | 0 | 16.1K | −16.1K | −$6.0K |
| 2026-12-07 | 0 | 20.2K | −20.2K | −$7.7K |
| 2026-12-08 | 0 | 20.7K | −20.7K | −$7.6K |
| 2026-12-09 | 0 | 19.5K | −19.5K | −$7.1K |


---

## CoW Protocol (COW)

**Price:** $0.08    **Circulating:** 0 COW    **AF balance:** 0 COW    **Total staked:** 0 COW

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 COW | $0 | today @ $0.08 | 0.0000% |
| 7d | ⚠ 4/7d partial | 0 | 6.92M | 🟢 −6.92M COW | −$561.5K | per-day (100%) | 0.0000% |
| 30d | 27/30d | 0 | 25.89M | 🟢 −25.89M COW | −$2.38M | per-day (100%) | 0.0000% |
| 90d | 87/90d | 0 | 41.39M | 🟢 −41.39M COW | −$4.44M | per-day (100%) | 0.0000% |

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
| 2026-11-25 | 0 | 375.2K | −375.2K | −$35.7K |
| 2026-11-26 | 0 | 503.6K | −503.6K | −$49.6K |
| 2026-11-27 | 0 | 537.4K | −537.4K | −$53.3K |
| 2026-11-28 | 0 | 181.6K | −181.6K | −$18.1K |
| 2026-11-29 | 0 | 185.4K | −185.4K | −$17.5K |
| 2026-11-30 | 0 | 754.9K | −754.9K | −$72.7K |
| 2026-12-01 | 0 | 275.0K | −275.0K | −$27.0K |
| 2026-12-02 | 0 | 116.8K | −116.8K | −$11.6K |
| 2026-12-03 | 0 | 3.42M | −3.42M | −$336.9K |
| 2026-12-04 | 0 | 3.92M | −3.92M | −$381.1K |
| 2026-12-05 | 0 | 4.64M | −4.64M | −$381.5K |
| 2026-12-06 | 0 | 1.46M | −1.46M | −$111.7K |
| 2026-12-07 | 0 | 467.9K | −467.9K | −$38.7K |
| 2026-12-08 | 0 | 349.6K | −349.6K | −$29.6K |


---
