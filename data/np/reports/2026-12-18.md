# Net Pressure (TP) — Cohort Snapshot

**Generated:** 2026-12-18T20:35:38.169Z
**As-of:** 2026-12-18

Formula:

```
Net Pressure = (Unlocks + Treasury Sells) − (Buybacks + Burns + Treasury accumulation + Net staking lockups)
```

Coverage is per-protocol. Components without an on-chain source contribute zero and are flagged `verification: n/a` in the component table for that protocol.

Unlocks are **sell-probability weighted** (team 0.10, foundation/emissions 0.30-0.40, airdrop 0.20) so scheduled vesting that is mostly re-staked does not overstate market pressure. Gross (100% sell-through) net pressure is carried alongside as `net_pressure_usd_gross`. HM is unaffected — it uses gross 24mo unlocks for Adjusted MCap.

## Hyperliquid (HYPE)

**Price:** $65.53    **Circulating:** 617.40M HYPE    **AF balance:** 50.40M HYPE    **Total staked:** 435.20M HYPE (70.5% of circ)

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | 1/1d | 0 | 22.3K | 🟢 −127.0K HYPE | −$8.32M | today @ $65.53 | -0.0127% |
| 7d | 7/7d | 0 | 102.3K | 🟢 −661.8K HYPE | −$43.37M | today @ $65.53 | -0.0662% |
| 30d | 30/30d | 17.45M | 379.6K | 🔴 +2.33M HYPE | +$152.61M | today @ $65.53 | 0.2329% |
| 90d | 90/90d | 52.34M | 804.7K | 🔴 +1.78M HYPE | +$116.86M | today @ $65.53 | 0.1783% |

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
| 2026-12-05 | 0 | 19.7K | −19.7K | −$1.29M |
| 2026-12-06 | 9.92M | 4.2K | +951.8K | +$62.37M |
| 2026-12-07 | 0 | 762 | −762 | −$49.9K |
| 2026-12-08 | 0 | 13.6K | −13.6K | −$892.7K |
| 2026-12-09 | 0 | 4.5K | −94.7K | −$6.21M |
| 2026-12-10 | 0 | 13.7K | −13.7K | −$900.7K |
| 2026-12-11 | 0 | 10.9K | −10.9K | −$712.2K |
| 2026-12-12 | 0 | 11.6K | −11.6K | −$759.7K |
| 2026-12-13 | 0 | 13.4K | −96.6K | −$6.33M |
| 2026-12-14 | 0 | 6.8K | −6.8K | −$445.6K |
| 2026-12-15 | 0 | 6.4K | −378.0K | −$24.77M |
| 2026-12-16 | 0 | 9.9K | −9.9K | −$647.0K |
| 2026-12-17 | 0 | 32.0K | −32.0K | −$2.10M |
| 2026-12-18 | 0 | 22.3K | −127.0K | −$8.32M |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-29 | 7.53M | $493.53M |
| 2027-01-06 | 9.92M | $649.84M |
| 2027-01-29 | 7.53M | $493.53M |
| 2027-02-06 | 9.92M | $649.84M |
| 2027-03-01 | 7.53M | $493.53M |
| 2027-03-06 | 9.92M | $649.84M |
| 2027-03-29 | 7.53M | $493.53M |
| 2027-04-06 | 9.92M | $649.84M |


---

## Aave (AAVE)

**Price:** $94.74    **Circulating:** 0 AAVE    **AF balance:** 0 AAVE    **Total staked:** 0 AAVE

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 AAVE | $0 | today @ $94.74 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | 🟢 −270 AAVE | −$25.6K | today @ $94.74 | 0.0000% |
| 30d | ⚠ 1/30d partial | 0 | 6.7K | 🟢 −42.1K AAVE | −$3.99M | today @ $94.74 | 0.0000% |
| 90d | ⚠ 1/90d partial | 0 | 6.7K | 🟢 −89.7K AAVE | −$8.49M | today @ $94.74 | 0.0000% |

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
| 2026-11-14 | 0 | 0 | −1.4K | −$136.1K |
| 2026-11-17 | 0 | 0 | −3.0K | −$279.9K |
| 2026-11-19 | 0 | 0 | 0 | $0 |
| 2026-11-21 | 0 | 0 | −20.7K | −$1.96M |
| 2026-11-25 | 0 | 0 | 0 | $0 |
| 2026-11-26 | 0 | 0 | 0 | $0 |
| 2026-11-27 | 0 | 0 | 0 | $0 |
| 2026-11-28 | 0 | 0 | −7.3K | −$695.0K |
| 2026-11-29 | 0 | 0 | −1.2K | −$109.1K |
| 2026-12-04 | 0 | 6.7K | −6.7K | −$632.2K |
| 2026-12-06 | 0 | 0 | −5.9K | −$563.4K |
| 2026-12-10 | 0 | 0 | 0 | $0 |
| 2026-12-13 | 0 | 0 | 0 | $0 |
| 2026-12-16 | 0 | 0 | −270 | −$25.6K |


---

## Sky (SKY)

**Price:** $0.05    **Circulating:** 0 SKY    **AF balance:** 0 SKY    **Total staked:** 0 SKY

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 SKY | $0 | today @ $0.05 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | 🟢 −24.00M SKY | −$1.10M | today @ $0.05 | 0.0000% |
| 30d | ⚠ 0/30d partial | 0 | 0 | 🟢 −108.76M SKY | −$4.99M | today @ $0.05 | 0.0000% |
| 90d | ⚠ 0/90d partial | 0 | 0 | 🟢 −233.68M SKY | −$10.73M | today @ $0.05 | 0.0000% |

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
| 2026-11-13 | 0 | 0 | −1.34M | −$61.7K |
| 2026-11-14 | 0 | 0 | −497.7K | −$22.8K |
| 2026-11-17 | 0 | 0 | −5.69M | −$261.1K |
| 2026-11-19 | 0 | 0 | −3.71M | −$170.4K |
| 2026-11-21 | 0 | 0 | 0 | $0 |
| 2026-11-25 | 0 | 0 | 0 | $0 |
| 2026-11-26 | 0 | 0 | −7.43M | −$341.2K |
| 2026-11-27 | 0 | 0 | 0 | $0 |
| 2026-11-28 | 0 | 0 | 0 | $0 |
| 2026-11-29 | 0 | 0 | 0 | $0 |
| 2026-12-06 | 0 | 0 | −73.62M | −$3.38M |
| 2026-12-10 | 0 | 0 | 0 | $0 |
| 2026-12-13 | 0 | 0 | −10.71M | −$491.4K |
| 2026-12-16 | 0 | 0 | −13.29M | −$610.0K |


---

## Lighter (LIT)

**Price:** $2.49    **Circulating:** 0 LIT    **AF balance:** 0 LIT    **Total staked:** 0 LIT

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 LIT | $0 | today @ $2.49 | 0.0000% |
| 7d | ⚠ 4/7d partial | 0 | 141.2K | 🟢 −141.2K LIT | −$282.2K | per-day (100%) | 0.0000% |
| 30d | 27/30d | 0 | 2.54M | 🟢 −2.54M LIT | −$5.67M | per-day (100%) | 0.0000% |
| 90d | 87/90d | 0 | 4.74M | 🟢 −4.74M LIT | −$13.03M | per-day (100%) | 0.0000% |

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
| 2026-12-02 | 0 | 34.6K | −34.6K | −$99.2K |
| 2026-12-03 | 0 | 95.4K | −95.4K | −$257.8K |
| 2026-12-04 | 0 | 254.1K | −254.1K | −$628.9K |
| 2026-12-05 | 0 | 338.2K | −338.2K | −$696.4K |
| 2026-12-06 | 0 | 307.4K | −307.4K | −$642.7K |
| 2026-12-07 | 0 | 429.9K | −429.9K | −$886.9K |
| 2026-12-08 | 0 | 181.8K | −181.8K | −$342.6K |
| 2026-12-09 | 0 | 61.1K | −61.1K | −$113.2K |
| 2026-12-10 | 0 | 57.2K | −57.2K | −$113.2K |
| 2026-12-11 | 0 | 40.8K | −40.8K | −$79.9K |
| 2026-12-12 | 0 | 22.4K | −22.4K | −$41.9K |
| 2026-12-13 | 0 | 22.7K | −22.7K | −$45.0K |
| 2026-12-14 | 0 | 39.7K | −39.7K | −$82.8K |
| 2026-12-15 | 0 | 56.5K | −56.5K | −$112.5K |


---

## Morpho (MORPHO)

**Price:** $1.50    **Circulating:** 0 MORPHO    **AF balance:** 0 MORPHO    **Total staked:** 0 MORPHO

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 202.7K | 0 | 🔴 +97.4K MORPHO | +$146.0K | today @ $1.50 | 0.0000% |
| 7d | ⚠ 0/7d partial | 1.42M | 0 | 🔴 +681.5K MORPHO | +$1.02M | today @ $1.50 | 0.0000% |
| 30d | ⚠ 0/30d partial | 7.08M | 0 | 🔴 +3.12M MORPHO | +$4.68M | today @ $1.50 | 0.0000% |
| 90d | ⚠ 0/90d partial | 19.24M | 0 | 🔴 +8.96M MORPHO | +$13.44M | today @ $1.50 | 0.0000% |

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
| 2026-12-05 | 202.7K | 0 | +97.4K | +$146.0K |
| 2026-12-06 | 202.7K | 0 | +97.4K | +$146.0K |
| 2026-12-07 | 202.7K | 0 | +97.4K | +$146.0K |
| 2026-12-08 | 202.7K | 0 | +97.4K | +$146.0K |
| 2026-12-09 | 202.7K | 0 | +97.4K | +$146.0K |
| 2026-12-10 | 202.7K | 0 | +97.4K | +$146.0K |
| 2026-12-11 | 202.7K | 0 | +97.4K | +$146.0K |
| 2026-12-12 | 202.7K | 0 | +97.4K | +$146.0K |
| 2026-12-13 | 202.7K | 0 | +97.4K | +$146.0K |
| 2026-12-14 | 202.7K | 0 | +97.4K | +$146.0K |
| 2026-12-15 | 202.7K | 0 | +97.4K | +$146.0K |
| 2026-12-16 | 202.7K | 0 | +97.4K | +$146.0K |
| 2026-12-17 | 202.7K | 0 | +97.4K | +$146.0K |
| 2026-12-18 | 202.7K | 0 | +97.4K | +$146.0K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-19 | 202.7K | $304.0K |
| 2026-12-20 | 202.7K | $304.0K |
| 2026-12-21 | 202.7K | $304.0K |
| 2026-12-22 | 202.7K | $304.0K |
| 2026-12-23 | 202.7K | $304.0K |
| 2026-12-24 | 202.7K | $304.0K |
| 2026-12-25 | 202.7K | $304.0K |
| 2026-12-26 | 202.7K | $304.0K |


---

## Pendle (PENDLE)

**Price:** $0.89    **Circulating:** 0 PENDLE    **AF balance:** 0 PENDLE    **Total staked:** 0 PENDLE

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 PENDLE | $0 | today @ $0.89 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | · 0 PENDLE | $0 | today @ $0.89 | 0.0000% |
| 30d | ⚠ 0/30d partial | 0 | 0 | · 0 PENDLE | $0 | today @ $0.89 | 0.0000% |
| 90d | ⚠ 0/90d partial | 0 | 0 | · 0 PENDLE | $0 | today @ $0.89 | 0.0000% |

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
| 7d | ⚠ 0/7d partial | 0 | 0 | · 0 JTO | $0 | today @ $0.15 | 0.0000% |
| 30d | ⚠ 0/30d partial | 11.27M | 0 | 🔴 +3.86M JTO | +$594.4K | today @ $0.15 | 0.0000% |
| 90d | ⚠ 0/90d partial | 48.84M | 0 | 🔴 +16.72M JTO | +$2.58M | today @ $0.15 | 0.0000% |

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
| 2026-11-23 | 626.2K | 0 | +214.3K | +$33.0K |
| 2026-11-24 | 626.2K | 0 | +214.3K | +$33.0K |
| 2026-11-25 | 626.2K | 0 | +214.3K | +$33.0K |
| 2026-11-26 | 626.2K | 0 | +214.3K | +$33.0K |
| 2026-11-27 | 626.2K | 0 | +214.3K | +$33.0K |
| 2026-11-28 | 626.2K | 0 | +214.3K | +$33.0K |
| 2026-11-29 | 626.2K | 0 | +214.3K | +$33.0K |
| 2026-11-30 | 626.2K | 0 | +214.3K | +$33.0K |
| 2026-12-01 | 626.2K | 0 | +214.3K | +$33.0K |
| 2026-12-02 | 626.2K | 0 | +214.3K | +$33.0K |
| 2026-12-03 | 626.2K | 0 | +214.3K | +$33.0K |
| 2026-12-04 | 626.2K | 0 | +214.3K | +$33.0K |
| 2026-12-05 | 626.2K | 0 | +214.3K | +$33.0K |
| 2026-12-06 | 626.2K | 0 | +214.3K | +$33.0K |


---

## Jupiter (JUP)

**Price:** $0.20    **Circulating:** 0 JUP    **AF balance:** 0 JUP    **Total staked:** 0 JUP

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 JUP | $0 | today @ $0.20 | 0.0000% |
| 7d | ⚠ 1/7d partial | 0 | 227.9K | 🟢 −227.9K JUP | −$44.5K | per-day (100%) | 0.0000% |
| 30d | 24/30d | 53.47M | 9.56M | 🔴 +5.99M JUP | +$1.56M | per-day (100%) | 0.0000% |
| 90d | 84/90d | 160.41M | 31.00M | 🔴 +15.66M JUP | +$5.19M | per-day (100%) | 0.0000% |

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
| 2026-11-29 | 0 | 204.8K | −204.8K | −$48.8K |
| 2026-11-30 | 0 | 211.5K | −211.5K | −$52.8K |
| 2026-12-01 | 0 | 201.7K | −201.7K | −$50.0K |
| 2026-12-02 | 0 | 409.2K | −409.2K | −$97.7K |
| 2026-12-03 | 0 | 1.06M | −1.06M | −$240.7K |
| 2026-12-04 | 0 | 888.8K | −888.8K | −$211.0K |
| 2026-12-05 | 0 | 751.7K | −751.7K | −$146.1K |
| 2026-12-06 | 0 | 598.0K | −598.0K | −$115.5K |
| 2026-12-07 | 0 | 521.0K | −521.0K | −$110.1K |
| 2026-12-08 | 0 | 513.3K | −513.3K | −$102.6K |
| 2026-12-09 | 0 | 467.4K | −467.4K | −$92.7K |
| 2026-12-10 | 0 | 232.1K | −232.1K | −$47.4K |
| 2026-12-11 | 0 | 255.8K | −255.8K | −$49.7K |
| 2026-12-12 | 0 | 227.9K | −227.9K | −$44.5K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-27 | 53.47M | $10.68M |
| 2027-01-27 | 53.47M | $10.68M |
| 2027-02-27 | 53.47M | $10.68M |
| 2027-03-27 | 53.47M | $10.68M |
| 2027-04-27 | 53.47M | $10.68M |
| 2027-05-27 | 53.47M | $10.68M |
| 2027-06-27 | 53.47M | $10.68M |
| 2027-07-27 | 53.47M | $10.68M |


---

## Fluid (FLUID)

**Price:** $1.22    **Circulating:** 0 FLUID    **AF balance:** 0 FLUID    **Total staked:** 0 FLUID

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 9.1K | 0 | 🔴 +2.7K FLUID | +$3.3K | today @ $1.22 | 0.0000% |
| 7d | ⚠ 0/7d partial | 63.9K | 0 | 🔴 +19.2K FLUID | +$23.4K | today @ $1.22 | 0.0000% |
| 30d | ⚠ 0/30d partial | 774.0K | 0 | 🔴 +232.2K FLUID | +$283.3K | today @ $1.22 | 0.0000% |
| 90d | ⚠ 0/90d partial | 2.32M | 0 | 🔴 +696.6K FLUID | +$849.8K | today @ $1.22 | 0.0000% |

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
| 2026-12-05 | 509.1K | 0 | +152.7K | +$186.3K |
| 2026-12-06 | 9.1K | 0 | +2.7K | +$3.3K |
| 2026-12-07 | 9.1K | 0 | +2.7K | +$3.3K |
| 2026-12-08 | 9.1K | 0 | +2.7K | +$3.3K |
| 2026-12-09 | 9.1K | 0 | +2.7K | +$3.3K |
| 2026-12-10 | 9.1K | 0 | +2.7K | +$3.3K |
| 2026-12-11 | 9.1K | 0 | +2.7K | +$3.3K |
| 2026-12-12 | 9.1K | 0 | +2.7K | +$3.3K |
| 2026-12-13 | 9.1K | 0 | +2.7K | +$3.3K |
| 2026-12-14 | 9.1K | 0 | +2.7K | +$3.3K |
| 2026-12-15 | 9.1K | 0 | +2.7K | +$3.3K |
| 2026-12-16 | 9.1K | 0 | +2.7K | +$3.3K |
| 2026-12-17 | 9.1K | 0 | +2.7K | +$3.3K |
| 2026-12-18 | 9.1K | 0 | +2.7K | +$3.3K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-19 | 9.1K | $11.1K |
| 2026-12-20 | 9.1K | $11.1K |
| 2026-12-21 | 9.1K | $11.1K |
| 2026-12-22 | 9.1K | $11.1K |
| 2026-12-23 | 9.1K | $11.1K |
| 2026-12-24 | 9.1K | $11.1K |
| 2026-12-25 | 9.1K | $11.1K |
| 2026-12-26 | 9.1K | $11.1K |


---

## Collector Crypt (CARDS)

**Price:** $0.14    **Circulating:** 0 CARDS    **AF balance:** 0 CARDS    **Total staked:** 0 CARDS

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 CARDS | $0 | today @ $0.14 | 0.0000% |
| 7d | ⚠ 4/7d partial | 0 | 65.1K | 🟢 −65.1K CARDS | −$8.9K | per-day (100%) | 0.0000% |
| 30d | ⚠ 13/30d partial | 44.67M | 844.2K | 🔴 +11.09M CARDS | +$1.58M | per-day (93%) | 0.0000% |
| 90d | ⚠ 61/90d partial | 134.02M | 22.26M | 🔴 +13.55M CARDS | +$2.24M | per-day (97%) | 0.0000% |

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
| 2026-11-19 | 0 | 60.2K | −60.2K | −$9.6K |
| 2026-11-20 | 0 | 47.8K | −47.8K | −$7.9K |
| 2026-11-21 | 0 | 16.7K | −16.7K | −$2.4K |
| 2026-11-22 | 0 | 17.1K | −17.1K | −$2.7K |
| 2026-11-23 | 0 | 488.7K | −488.7K | −$77.4K |
| 2026-12-01 | 44.67M | 0 | +11.94M | +$1.71M |
| 2026-12-04 | 0 | 108.5K | −108.5K | −$16.8K |
| 2026-12-09 | 0 | 11.1K | −11.1K | −$1.4K |
| 2026-12-10 | 0 | 17.7K | −17.7K | −$2.4K |
| 2026-12-11 | 0 | 11.3K | −11.3K | −$1.5K |
| 2026-12-12 | 0 | 8.0K | −8.0K | −$1.0K |
| 2026-12-13 | 0 | 8.9K | −8.9K | −$1.2K |
| 2026-12-14 | 0 | 33.8K | −33.8K | −$4.7K |
| 2026-12-15 | 0 | 14.4K | −14.4K | −$2.0K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2027-01-01 | 44.67M | $6.41M |
| 2027-02-01 | 44.67M | $6.41M |
| 2027-03-01 | 44.67M | $6.41M |
| 2027-04-01 | 44.67M | $6.41M |
| 2027-05-01 | 44.67M | $6.41M |
| 2027-06-01 | 44.67M | $6.41M |
| 2027-07-01 | 44.67M | $6.41M |
| 2027-08-01 | 44.67M | $6.41M |


---

## pump.fun (PUMP)

**Price:** $0.00    **Circulating:** 0 PUMP    **AF balance:** 0 PUMP    **Total staked:** 0 PUMP

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 359.91M | 0 | 🔴 +160.31M PUMP | +$440.1K | today @ $0.00 | 0.0000% |
| 7d | ⚠ 4/7d partial | 12.52B | 760.75M | 🔴 +3.36B PUMP | +$8.09M | per-day (57%) | 0.0000% |
| 30d | 27/30d | 20.80B | 5.12B | 🔴 +2.69B PUMP | +$6.41M | per-day (90%) | 0.0000% |
| 90d | 87/90d | 62.39B | 16.22B | 🔴 +7.21B PUMP | +$26.80M | per-day (97%) | 0.0000% |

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
| 2026-12-05 | 359.91M | 167.49M | −7.18M | −$15.8K |
| 2026-12-06 | 359.91M | 180.44M | −20.13M | −$44.3K |
| 2026-12-07 | 359.91M | 187.45M | −27.14M | −$64.2K |
| 2026-12-08 | 359.91M | 188.95M | −28.64M | −$66.6K |
| 2026-12-09 | 359.91M | 192.58M | −32.27M | −$76.6K |
| 2026-12-10 | 359.91M | 189.41M | −29.10M | −$72.9K |
| 2026-12-11 | 359.91M | 188.60M | −28.29M | −$67.4K |
| 2026-12-12 | 10.36B | 203.42M | +2.96B | +$6.95M |
| 2026-12-13 | 359.91M | 189.05M | −28.74M | −$67.8K |
| 2026-12-14 | 359.91M | 176.82M | −16.51M | −$40.0K |
| 2026-12-15 | 359.91M | 191.46M | −31.15M | −$72.1K |
| 2026-12-16 | 359.91M | 0 | +160.31M | +$440.1K |
| 2026-12-17 | 359.91M | 0 | +160.31M | +$440.1K |
| 2026-12-18 | 359.91M | 0 | +160.31M | +$440.1K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-19 | 359.91M | $988.0K |
| 2026-12-20 | 359.91M | $988.0K |
| 2026-12-21 | 359.91M | $988.0K |
| 2026-12-22 | 359.91M | $988.0K |
| 2026-12-23 | 359.91M | $988.0K |
| 2026-12-24 | 359.91M | $988.0K |
| 2026-12-25 | 359.91M | $988.0K |
| 2026-12-26 | 359.91M | $988.0K |


---

## LayerZero (ZRO)

**Price:** $0.68    **Circulating:** 0 ZRO    **AF balance:** 0 ZRO    **Total staked:** 0 ZRO

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 ZRO | $0 | today @ $0.68 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | · 0 ZRO | $0 | today @ $0.68 | 0.0000% |
| 30d | ⚠ 1/30d partial | 23.63M | 125.5K | 🔴 +11.34M ZRO | +$7.64M | per-day (50%) | 0.0000% |
| 90d | ⚠ 2/90d partial | 70.89M | 314.2K | 🔴 +34.07M ZRO | +$22.87M | per-day (40%) | 0.0000% |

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
| 2026-05-20 | 23.63M | 0 | +11.46M | +$7.77M |
| 2026-06-02 | 0 | 124.1K | −124.1K | −$141.2K |
| 2026-06-03 | 0 | 120.5K | −120.5K | −$154.0K |
| 2026-06-20 | 23.63M | 0 | +11.46M | +$7.77M |
| 2026-07-08 | 0 | 143.8K | −143.8K | −$134.5K |
| 2026-07-20 | 23.63M | 0 | +11.46M | +$7.77M |
| 2026-08-06 | 0 | 170.3K | −170.3K | −$131.6K |
| 2026-08-20 | 23.63M | 0 | +11.46M | +$7.77M |
| 2026-09-04 | 0 | 169.3K | −169.3K | −$191.1K |
| 2026-09-20 | 23.63M | 0 | +11.46M | +$7.77M |
| 2026-10-20 | 23.63M | 0 | +11.46M | +$7.77M |
| 2026-11-06 | 0 | 188.7K | −188.7K | −$300.3K |
| 2026-11-20 | 23.63M | 0 | +11.46M | +$7.77M |
| 2026-12-03 | 0 | 125.5K | −125.5K | −$133.7K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-20 | 23.63M | $16.02M |
| 2027-01-20 | 23.63M | $16.02M |
| 2027-02-20 | 23.63M | $16.02M |
| 2027-03-20 | 23.63M | $16.02M |
| 2027-04-20 | 23.63M | $16.02M |
| 2027-05-20 | 23.63M | $16.02M |
| 2027-06-20 | 23.63M | $16.02M |
| 2027-07-20 | 23.63M | $16.02M |


---

## Ethena (ENA)

**Price:** $0.12    **Circulating:** 0 ENA    **AF balance:** 0 ENA    **Total staked:** 0 ENA

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 10.75M | 0 | 🔴 +4.11M ENA | +$485.3K | today @ $0.12 | 0.0000% |
| 7d | ⚠ 0/7d partial | 75.22M | 0 | 🔴 +28.77M ENA | +$3.40M | today @ $0.12 | 0.0000% |
| 30d | ⚠ 0/30d partial | 322.39M | 0 | 🔴 +123.30M ENA | +$14.56M | today @ $0.12 | 0.0000% |
| 90d | ⚠ 0/90d partial | 967.16M | 0 | 🔴 +369.89M ENA | +$43.68M | today @ $0.12 | 0.0000% |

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
| 2026-12-05 | 10.75M | 0 | +4.11M | +$485.3K |
| 2026-12-06 | 10.75M | 0 | +4.11M | +$485.3K |
| 2026-12-07 | 10.75M | 0 | +4.11M | +$485.3K |
| 2026-12-08 | 10.75M | 0 | +4.11M | +$485.3K |
| 2026-12-09 | 10.75M | 0 | +4.11M | +$485.3K |
| 2026-12-10 | 10.75M | 0 | +4.11M | +$485.3K |
| 2026-12-11 | 10.75M | 0 | +4.11M | +$485.3K |
| 2026-12-12 | 10.75M | 0 | +4.11M | +$485.3K |
| 2026-12-13 | 10.75M | 0 | +4.11M | +$485.3K |
| 2026-12-14 | 10.75M | 0 | +4.11M | +$485.3K |
| 2026-12-15 | 10.75M | 0 | +4.11M | +$485.3K |
| 2026-12-16 | 10.75M | 0 | +4.11M | +$485.3K |
| 2026-12-17 | 10.75M | 0 | +4.11M | +$485.3K |
| 2026-12-18 | 10.75M | 0 | +4.11M | +$485.3K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-19 | 10.75M | $1.27M |
| 2026-12-20 | 10.75M | $1.27M |
| 2026-12-21 | 10.75M | $1.27M |
| 2026-12-22 | 10.75M | $1.27M |
| 2026-12-23 | 10.75M | $1.27M |
| 2026-12-24 | 10.75M | $1.27M |
| 2026-12-25 | 10.75M | $1.27M |
| 2026-12-26 | 10.75M | $1.27M |


---

## Aerodrome (AERO)

**Price:** $0.36    **Circulating:** 0 AERO    **AF balance:** 0 AERO    **Total staked:** 0 AERO

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 AERO | $0 | today @ $0.36 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | · 0 AERO | $0 | today @ $0.36 | 0.0000% |
| 30d | ⚠ 0/30d partial | 0 | 0 | · 0 AERO | $0 | today @ $0.36 | 0.0000% |
| 90d | ⚠ 0/90d partial | 0 | 0 | · 0 AERO | $0 | today @ $0.36 | 0.0000% |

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

**Price:** $0.06    **Circulating:** 0 DYDX    **AF balance:** 0 DYDX    **Total staked:** 0 DYDX

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 DYDX | $0 | today @ $0.06 | 0.0000% |
| 7d | ⚠ 4/7d partial | 0 | 273.5K | 🟢 −273.5K DYDX | −$14.6K | per-day (100%) | 0.0000% |
| 30d | 27/30d | 0 | 2.82M | 🟢 −2.82M DYDX | −$173.6K | per-day (100%) | 0.0000% |
| 90d | 87/90d | 0 | 7.36M | 🟢 −7.36M DYDX | −$699.5K | per-day (100%) | 0.0000% |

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
| 2026-12-02 | 0 | 21.2K | −21.2K | −$1.5K |
| 2026-12-03 | 0 | 187.9K | −187.9K | −$13.3K |
| 2026-12-04 | 0 | 129.0K | −129.0K | −$8.9K |
| 2026-12-05 | 0 | 133.3K | −133.3K | −$7.2K |
| 2026-12-06 | 0 | 107.4K | −107.4K | −$5.6K |
| 2026-12-07 | 0 | 172.1K | −172.1K | −$9.2K |
| 2026-12-08 | 0 | 180.6K | −180.6K | −$9.5K |
| 2026-12-09 | 0 | 230.7K | −230.7K | −$12.3K |
| 2026-12-10 | 0 | 154.0K | −154.0K | −$8.3K |
| 2026-12-11 | 0 | 201.5K | −201.5K | −$10.5K |
| 2026-12-12 | 0 | 61.0K | −61.0K | −$3.3K |
| 2026-12-13 | 0 | 8.3K | −8.3K | −$445.00 |
| 2026-12-14 | 0 | 85.0K | −85.0K | −$4.6K |
| 2026-12-15 | 0 | 119.1K | −119.1K | −$6.3K |


---

## Meteora (MET)

**Price:** $0.17    **Circulating:** 0 MET    **AF balance:** 0 MET    **Total staked:** 0 MET

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 291.3K | 0 | 🔴 +110.1K MET | +$18.4K | today @ $0.17 | 0.0000% |
| 7d | ⚠ 0/7d partial | 2.04M | 0 | 🔴 +770.9K MET | +$129.0K | today @ $0.17 | 0.0000% |
| 30d | ⚠ 0/30d partial | 8.74M | 0 | 🔴 +3.30M MET | +$552.8K | today @ $0.17 | 0.0000% |
| 90d | ⚠ 0/90d partial | 26.21M | 0 | 🔴 +9.91M MET | +$1.66M | today @ $0.17 | 0.0000% |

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
| 2026-12-05 | 291.3K | 0 | +110.1K | +$18.4K |
| 2026-12-06 | 291.3K | 0 | +110.1K | +$18.4K |
| 2026-12-07 | 291.3K | 0 | +110.1K | +$18.4K |
| 2026-12-08 | 291.3K | 0 | +110.1K | +$18.4K |
| 2026-12-09 | 291.3K | 0 | +110.1K | +$18.4K |
| 2026-12-10 | 291.3K | 0 | +110.1K | +$18.4K |
| 2026-12-11 | 291.3K | 0 | +110.1K | +$18.4K |
| 2026-12-12 | 291.3K | 0 | +110.1K | +$18.4K |
| 2026-12-13 | 291.3K | 0 | +110.1K | +$18.4K |
| 2026-12-14 | 291.3K | 0 | +110.1K | +$18.4K |
| 2026-12-15 | 291.3K | 0 | +110.1K | +$18.4K |
| 2026-12-16 | 291.3K | 0 | +110.1K | +$18.4K |
| 2026-12-17 | 291.3K | 0 | +110.1K | +$18.4K |
| 2026-12-18 | 291.3K | 0 | +110.1K | +$18.4K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-19 | 291.3K | $48.7K |
| 2026-12-20 | 291.3K | $48.7K |
| 2026-12-21 | 291.3K | $48.7K |
| 2026-12-22 | 291.3K | $48.7K |
| 2026-12-23 | 291.3K | $48.7K |
| 2026-12-24 | 291.3K | $48.7K |
| 2026-12-25 | 291.3K | $48.7K |
| 2026-12-26 | 291.3K | $48.7K |


---

## Sanctum (CLOUD)

**Price:** $0.05    **Circulating:** 0 CLOUD    **AF balance:** 0 CLOUD    **Total staked:** 0 CLOUD

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 347.8K | 0 | 🔴 +118.1K CLOUD | +$5.6K | today @ $0.05 | 0.0000% |
| 7d | ⚠ 0/7d partial | 2.43M | 0 | 🔴 +826.5K CLOUD | +$39.2K | today @ $0.05 | 0.0000% |
| 30d | ⚠ 0/30d partial | 10.43M | 0 | 🔴 +3.54M CLOUD | +$167.8K | today @ $0.05 | 0.0000% |
| 90d | ⚠ 0/90d partial | 46.30M | 0 | 🔴 +15.13M CLOUD | +$716.7K | today @ $0.05 | 0.0000% |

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
| 2026-12-05 | 347.8K | 0 | +118.1K | +$5.6K |
| 2026-12-06 | 347.8K | 0 | +118.1K | +$5.6K |
| 2026-12-07 | 347.8K | 0 | +118.1K | +$5.6K |
| 2026-12-08 | 347.8K | 0 | +118.1K | +$5.6K |
| 2026-12-09 | 347.8K | 0 | +118.1K | +$5.6K |
| 2026-12-10 | 347.8K | 0 | +118.1K | +$5.6K |
| 2026-12-11 | 347.8K | 0 | +118.1K | +$5.6K |
| 2026-12-12 | 347.8K | 0 | +118.1K | +$5.6K |
| 2026-12-13 | 347.8K | 0 | +118.1K | +$5.6K |
| 2026-12-14 | 347.8K | 0 | +118.1K | +$5.6K |
| 2026-12-15 | 347.8K | 0 | +118.1K | +$5.6K |
| 2026-12-16 | 347.8K | 0 | +118.1K | +$5.6K |
| 2026-12-17 | 347.8K | 0 | +118.1K | +$5.6K |
| 2026-12-18 | 347.8K | 0 | +118.1K | +$5.6K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-19 | 347.8K | $16.5K |
| 2026-12-20 | 347.8K | $16.5K |
| 2026-12-21 | 347.8K | $16.5K |
| 2026-12-22 | 347.8K | $16.5K |
| 2026-12-23 | 347.8K | $16.5K |
| 2026-12-24 | 347.8K | $16.5K |
| 2026-12-25 | 347.8K | $16.5K |
| 2026-12-26 | 347.8K | $16.5K |


---

## Drift (DRIFT)

**Price:** $0.01    **Circulating:** 0 DRIFT    **AF balance:** 0 DRIFT    **Total staked:** 0 DRIFT

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 644.2K | 0 | 🔴 +302.8K DRIFT | +$1.9K | today @ $0.01 | 0.0000% |
| 7d | ⚠ 0/7d partial | 4.51M | 0 | 🔴 +2.12M DRIFT | +$13.5K | today @ $0.01 | 0.0000% |
| 30d | ⚠ 0/30d partial | 19.33M | 0 | 🔴 +9.08M DRIFT | +$57.7K | today @ $0.01 | 0.0000% |
| 90d | ⚠ 0/90d partial | 57.98M | 0 | 🔴 +27.25M DRIFT | +$173.2K | today @ $0.01 | 0.0000% |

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
| 2026-12-05 | 644.2K | 0 | +302.8K | +$1.9K |
| 2026-12-06 | 644.2K | 0 | +302.8K | +$1.9K |
| 2026-12-07 | 644.2K | 0 | +302.8K | +$1.9K |
| 2026-12-08 | 644.2K | 0 | +302.8K | +$1.9K |
| 2026-12-09 | 644.2K | 0 | +302.8K | +$1.9K |
| 2026-12-10 | 644.2K | 0 | +302.8K | +$1.9K |
| 2026-12-11 | 644.2K | 0 | +302.8K | +$1.9K |
| 2026-12-12 | 644.2K | 0 | +302.8K | +$1.9K |
| 2026-12-13 | 644.2K | 0 | +302.8K | +$1.9K |
| 2026-12-14 | 644.2K | 0 | +302.8K | +$1.9K |
| 2026-12-15 | 644.2K | 0 | +302.8K | +$1.9K |
| 2026-12-16 | 644.2K | 0 | +302.8K | +$1.9K |
| 2026-12-17 | 644.2K | 0 | +302.8K | +$1.9K |
| 2026-12-18 | 644.2K | 0 | +302.8K | +$1.9K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-19 | 644.2K | $4.1K |
| 2026-12-20 | 644.2K | $4.1K |
| 2026-12-21 | 644.2K | $4.1K |
| 2026-12-22 | 644.2K | $4.1K |
| 2026-12-23 | 644.2K | $4.1K |
| 2026-12-24 | 644.2K | $4.1K |
| 2026-12-25 | 644.2K | $4.1K |
| 2026-12-26 | 644.2K | $4.1K |


---

## Uniswap (UNI)

**Price:** $4.27    **Circulating:** 0 UNI    **AF balance:** 0 UNI    **Total staked:** 0 UNI

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 UNI | $0 | today @ $4.27 | 0.0000% |
| 7d | ⚠ 4/7d partial | 0 | 122.6K | 🟢 −122.6K UNI | −$471.1K | per-day (100%) | 0.0000% |
| 30d | 27/30d | 0 | 1.45M | 🟢 −1.45M UNI | −$6.24M | per-day (100%) | 0.0000% |
| 90d | 87/90d | 0 | 3.70M | 🟢 −3.70M UNI | −$23.18M | per-day (100%) | 0.0000% |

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
| 2026-12-02 | 0 | 34.3K | −34.3K | −$165.1K |
| 2026-12-03 | 0 | 138.9K | −138.9K | −$657.8K |
| 2026-12-04 | 0 | 102.0K | −102.0K | −$462.7K |
| 2026-12-05 | 0 | 233.5K | −233.5K | −$869.7K |
| 2026-12-06 | 0 | 65.3K | −65.3K | −$244.8K |
| 2026-12-07 | 0 | 61.8K | −61.8K | −$247.6K |
| 2026-12-08 | 0 | 35.9K | −35.9K | −$140.4K |
| 2026-12-09 | 0 | 56.7K | −56.7K | −$218.4K |
| 2026-12-10 | 0 | 39.2K | −39.2K | −$154.3K |
| 2026-12-11 | 0 | 36.1K | −36.1K | −$134.8K |
| 2026-12-12 | 0 | 22.1K | −22.1K | −$83.6K |
| 2026-12-13 | 0 | 16.8K | −16.8K | −$63.8K |
| 2026-12-14 | 0 | 39.3K | −39.3K | −$155.6K |
| 2026-12-15 | 0 | 44.3K | −44.3K | −$168.2K |


---

## Raydium (RAY)

**Price:** $1.28    **Circulating:** 0 RAY    **AF balance:** 0 RAY    **Total staked:** 0 RAY

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 RAY | $0 | today @ $1.28 | 0.0000% |
| 7d | ⚠ 5/7d partial | 0 | 88.2K | 🟢 −88.2K RAY | −$96.2K | per-day (100%) | 0.0000% |
| 30d | 28/30d | 0 | 632.1K | 🟢 −632.1K RAY | −$786.6K | per-day (100%) | 0.0000% |
| 90d | 88/90d | 0 | 2.78M | 🟢 −2.78M RAY | −$4.76M | per-day (100%) | 0.0000% |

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
| 2026-12-03 | 0 | 41.6K | −41.6K | −$54.6K |
| 2026-12-04 | 0 | 24.0K | −24.0K | −$31.4K |
| 2026-12-05 | 0 | 28.1K | −28.1K | −$30.1K |
| 2026-12-06 | 0 | 24.9K | −24.9K | −$26.5K |
| 2026-12-07 | 0 | 23.1K | −23.1K | −$28.5K |
| 2026-12-08 | 0 | 20.4K | −20.4K | −$24.3K |
| 2026-12-09 | 0 | 27.9K | −27.9K | −$33.3K |
| 2026-12-10 | 0 | 19.9K | −19.9K | −$24.1K |
| 2026-12-11 | 0 | 19.2K | −19.2K | −$22.1K |
| 2026-12-12 | 0 | 13.3K | −13.3K | −$15.2K |
| 2026-12-13 | 0 | 13.6K | −13.6K | −$15.0K |
| 2026-12-14 | 0 | 16.9K | −16.9K | −$18.8K |
| 2026-12-15 | 0 | 23.6K | −23.6K | −$25.0K |
| 2026-12-16 | 0 | 20.8K | −20.8K | −$22.3K |


---

## Euler (EUL)

**Price:** $0.72    **Circulating:** 0 EUL    **AF balance:** 0 EUL    **Total staked:** 0 EUL

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 EUL | $0 | today @ $0.72 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | · 0 EUL | $0 | today @ $0.72 | 0.0000% |
| 30d | ⚠ 0/30d partial | 0 | 0 | · 0 EUL | $0 | today @ $0.72 | 0.0000% |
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

**Price:** $0.17    **Circulating:** 0 GNS    **AF balance:** 0 GNS    **Total staked:** 0 GNS

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 GNS | $0 | today @ $0.17 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | · 0 GNS | $0 | today @ $0.17 | 0.0000% |
| 30d | ⚠ 19/30d partial | 0 | 136.8K | 🟢 −136.8K GNS | −$39.1K | per-day (100%) | 0.0000% |
| 90d | 75/90d | 0 | 300.1K | 🟢 −300.1K GNS | −$107.8K | per-day (100%) | 0.0000% |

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

**Price:** $1.00    **Circulating:** 0 ORCA    **AF balance:** 0 ORCA    **Total staked:** 0 ORCA

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 ORCA | $0 | today @ $1.00 | 0.0000% |
| 7d | ⚠ 5/7d partial | 0 | 5.7K | 🟢 −5.7K ORCA | −$5.6K | per-day (100%) | 0.0000% |
| 30d | 28/30d | 0 | 46.5K | 🟢 −46.5K ORCA | −$52.2K | per-day (100%) | 0.0000% |
| 90d | 88/90d | 0 | 376.6K | 🟢 −376.6K ORCA | −$628.1K | per-day (100%) | 0.0000% |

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
| 2026-12-03 | 0 | 4.0K | −4.0K | −$5.1K |
| 2026-12-04 | 0 | 4.0K | −4.0K | −$4.9K |
| 2026-12-05 | 0 | 3.6K | −3.6K | −$3.7K |
| 2026-12-06 | 0 | 1.9K | −1.9K | −$2.0K |
| 2026-12-07 | 0 | 1.9K | −1.9K | −$2.1K |
| 2026-12-08 | 0 | 1.6K | −1.6K | −$1.7K |
| 2026-12-09 | 0 | 1.8K | −1.8K | −$1.9K |
| 2026-12-10 | 0 | 1.6K | −1.6K | −$1.7K |
| 2026-12-11 | 0 | 1.3K | −1.3K | −$1.3K |
| 2026-12-12 | 0 | 832 | −832 | −$862.00 |
| 2026-12-13 | 0 | 804 | −804 | −$816.00 |
| 2026-12-14 | 0 | 1.4K | −1.4K | −$1.4K |
| 2026-12-15 | 0 | 1.3K | −1.3K | −$1.3K |
| 2026-12-16 | 0 | 1.3K | −1.3K | −$1.3K |


---

## Marinade Finance (MNDE)

**Price:** $0.02    **Circulating:** 0 MNDE    **AF balance:** 0 MNDE    **Total staked:** 0 MNDE

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 MNDE | $0 | today @ $0.02 | 0.0000% |
| 7d | ⚠ 5/7d partial | 0 | 476.4K | 🟢 −476.4K MNDE | −$8.2K | per-day (100%) | 0.0000% |
| 30d | 28/30d | 0 | 5.19M | 🟢 −5.19M MNDE | −$94.9K | per-day (100%) | 0.0000% |
| 90d | 88/90d | 0 | 21.85M | 🟢 −21.85M MNDE | −$492.7K | per-day (100%) | 0.0000% |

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
| 2026-12-03 | 0 | 206.5K | −206.5K | −$3.9K |
| 2026-12-04 | 0 | 173.8K | −173.8K | −$3.3K |
| 2026-12-05 | 0 | 195.8K | −195.8K | −$3.2K |
| 2026-12-06 | 0 | 212.8K | −212.8K | −$3.4K |
| 2026-12-07 | 0 | 193.7K | −193.7K | −$3.3K |
| 2026-12-08 | 0 | 200.2K | −200.2K | −$3.4K |
| 2026-12-09 | 0 | 207.9K | −207.9K | −$3.5K |
| 2026-12-10 | 0 | 181.1K | −181.1K | −$3.2K |
| 2026-12-11 | 0 | 190.4K | −190.4K | −$3.3K |
| 2026-12-12 | 0 | 192.0K | −192.0K | −$3.3K |
| 2026-12-13 | 0 | 190.0K | −190.0K | −$3.3K |
| 2026-12-14 | 0 | 31.4K | −31.4K | −$544.00 |
| 2026-12-15 | 0 | 31.6K | −31.6K | −$537.00 |
| 2026-12-16 | 0 | 31.5K | −31.5K | −$538.00 |


---

## ether.fi (ETHFI)

**Price:** $0.38    **Circulating:** 0 ETHFI    **AF balance:** 0 ETHFI    **Total staked:** 0 ETHFI

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 ETHFI | $0 | today @ $0.38 | 0.0000% |
| 7d | ⚠ 4/7d partial | 0 | 87.1K | 🟢 −87.1K ETHFI | −$29.9K | per-day (100%) | 0.0000% |
| 30d | 27/30d | 0 | 510.1K | 🟢 −510.1K ETHFI | −$208.2K | per-day (100%) | 0.0000% |
| 90d | 87/90d | 0 | 1.15M | 🟢 −1.15M ETHFI | −$624.4K | per-day (100%) | 0.0000% |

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
| 2026-12-02 | 0 | 22.0K | −22.0K | −$9.9K |
| 2026-12-03 | 0 | 16.8K | −16.8K | −$7.8K |
| 2026-12-04 | 0 | 19.1K | −19.1K | −$8.4K |
| 2026-12-05 | 0 | 21.1K | −21.1K | −$7.6K |
| 2026-12-06 | 0 | 16.1K | −16.1K | −$6.0K |
| 2026-12-07 | 0 | 20.2K | −20.2K | −$7.7K |
| 2026-12-08 | 0 | 20.7K | −20.7K | −$7.6K |
| 2026-12-09 | 0 | 21.7K | −21.7K | −$7.9K |
| 2026-12-10 | 0 | 23.6K | −23.6K | −$8.4K |
| 2026-12-11 | 0 | 26.9K | −26.9K | −$9.2K |
| 2026-12-12 | 0 | 21.1K | −21.1K | −$7.4K |
| 2026-12-13 | 0 | 19.0K | −19.0K | −$6.5K |
| 2026-12-14 | 0 | 22.9K | −22.9K | −$8.0K |
| 2026-12-15 | 0 | 24.0K | −24.0K | −$7.9K |


---

## CoW Protocol (COW)

**Price:** $0.09    **Circulating:** 0 COW    **AF balance:** 0 COW    **Total staked:** 0 COW

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 COW | $0 | today @ $0.09 | 0.0000% |
| 7d | ⚠ 3/7d partial | 0 | 786.5K | 🟢 −786.5K COW | −$64.1K | per-day (100%) | 0.0000% |
| 30d | 26/30d | 0 | 22.90M | 🟢 −22.90M COW | −$2.07M | per-day (100%) | 0.0000% |
| 90d | 86/90d | 0 | 41.40M | 🟢 −41.40M COW | −$4.35M | per-day (100%) | 0.0000% |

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
| 2026-12-01 | 0 | 275.0K | −275.0K | −$27.0K |
| 2026-12-02 | 0 | 116.8K | −116.8K | −$11.6K |
| 2026-12-03 | 0 | 3.56M | −3.56M | −$351.3K |
| 2026-12-04 | 0 | 3.93M | −3.93M | −$382.2K |
| 2026-12-05 | 0 | 4.45M | −4.45M | −$365.9K |
| 2026-12-06 | 0 | 1.41M | −1.41M | −$107.9K |
| 2026-12-07 | 0 | 469.0K | −469.0K | −$38.8K |
| 2026-12-08 | 0 | 347.2K | −347.2K | −$29.4K |
| 2026-12-09 | 0 | 619.5K | −619.5K | −$51.4K |
| 2026-12-10 | 0 | 254.4K | −254.4K | −$21.7K |
| 2026-12-11 | 0 | 217.9K | −217.9K | −$17.4K |
| 2026-12-12 | 0 | 127.8K | −127.8K | −$10.4K |
| 2026-12-13 | 0 | 350.3K | −350.3K | −$28.5K |
| 2026-12-14 | 0 | 308.4K | −308.4K | −$25.2K |


---
