# Net Pressure (TP) — Cohort Snapshot

**Generated:** 2026-12-05T07:38:14.480Z
**As-of:** 2026-12-05

Formula:

```
Net Pressure = (Unlocks + Treasury Sells) − (Buybacks + Burns + Treasury accumulation + Net staking lockups)
```

Coverage is per-protocol. Components without an on-chain source contribute zero and are flagged `verification: n/a` in the component table for that protocol.

Unlocks are **sell-probability weighted** (team 0.10, foundation/emissions 0.30-0.40, airdrop 0.20) so scheduled vesting that is mostly re-staked does not overstate market pressure. Gross (100% sell-through) net pressure is carried alongside as `net_pressure_usd_gross`. HM is unaffected — it uses gross 24mo unlocks for Adjusted MCap.

## Hyperliquid (HYPE)

**Price:** $60.10    **Circulating:** 607.49M HYPE    **AF balance:** 49.99M HYPE    **Total staked:** 436.24M HYPE (71.8% of circ)

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | 1/1d | 0 | 24.7K | 🟢 −24.7K HYPE | −$1.49M | today @ $60.10 | -0.0025% |
| 7d | 7/7d | 7.53M | 166.0K | 🔴 +2.64M HYPE | +$158.47M | today @ $60.10 | 0.2637% |
| 30d | 30/30d | 17.45M | 395.9K | 🔴 +2.45M HYPE | +$146.95M | today @ $60.10 | 0.2445% |
| 90d | 90/90d | 42.43M | 782.0K | 🟢 −2.58M HYPE | −$155.18M | today @ $60.10 | -0.2582% |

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
| 2026-11-22 | 0 | 10.6K | −148.2K | −$8.91M |
| 2026-11-23 | 0 | 361 | −361 | −$21.7K |
| 2026-11-24 | 0 | 15.3K | −15.3K | −$917.1K |
| 2026-11-25 | 0 | 11.6K | −56.5K | −$3.39M |
| 2026-11-26 | 0 | 8.0K | −19.4K | −$1.17M |
| 2026-11-27 | 0 | 19.2K | −19.2K | −$1.15M |
| 2026-11-28 | 0 | 3.5K | −29.9K | −$1.79M |
| 2026-11-29 | 7.53M | 4.6K | +2.97M | +$178.24M |
| 2026-11-30 | 0 | 27.7K | −27.7K | −$1.67M |
| 2026-12-01 | 0 | 37.2K | −37.2K | −$2.24M |
| 2026-12-02 | 0 | 10.0K | −106.5K | −$6.40M |
| 2026-12-03 | 0 | 9.4K | −80.5K | −$4.84M |
| 2026-12-04 | 0 | 52.3K | −52.3K | −$3.14M |
| 2026-12-05 | 0 | 24.7K | −24.7K | −$1.49M |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-06 | 9.92M | $595.99M |
| 2026-12-29 | 7.53M | $452.63M |
| 2027-01-06 | 9.92M | $595.99M |
| 2027-01-29 | 7.53M | $452.63M |
| 2027-02-06 | 9.92M | $595.99M |
| 2027-03-01 | 7.53M | $452.63M |
| 2027-03-06 | 9.92M | $595.99M |
| 2027-03-29 | 7.53M | $452.63M |


---

## Aave (AAVE)

**Price:** $77.84    **Circulating:** 0 AAVE    **AF balance:** 0 AAVE    **Total staked:** 0 AAVE

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 AAVE | $0 | today @ $77.84 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | 🟢 −1.2K AAVE | −$89.6K | today @ $77.84 | 0.0000% |
| 30d | ⚠ 0/30d partial | 0 | 0 | 🟢 −33.9K AAVE | −$2.64M | today @ $77.84 | 0.0000% |
| 90d | ⚠ 0/90d partial | 0 | 0 | 🟢 −76.8K AAVE | −$5.98M | today @ $77.84 | 0.0000% |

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
| 2026-11-05 | 0 | 0 | −794 | −$61.8K |
| 2026-11-06 | 0 | 0 | 0 | $0 |
| 2026-11-07 | 0 | 0 | −337 | −$26.2K |
| 2026-11-10 | 0 | 0 | 0 | $0 |
| 2026-11-13 | 0 | 0 | 0 | $0 |
| 2026-11-14 | 0 | 0 | −1.4K | −$111.8K |
| 2026-11-17 | 0 | 0 | −3.0K | −$230.0K |
| 2026-11-19 | 0 | 0 | 0 | $0 |
| 2026-11-21 | 0 | 0 | −20.7K | −$1.61M |
| 2026-11-25 | 0 | 0 | 0 | $0 |
| 2026-11-26 | 0 | 0 | 0 | $0 |
| 2026-11-27 | 0 | 0 | 0 | $0 |
| 2026-11-28 | 0 | 0 | −7.3K | −$571.0K |
| 2026-11-29 | 0 | 0 | −1.2K | −$89.6K |


---

## Sky (SKY)

**Price:** $0.04    **Circulating:** 0 SKY    **AF balance:** 0 SKY    **Total staked:** 0 SKY

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 SKY | $0 | today @ $0.04 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | · 0 SKY | $0 | today @ $0.04 | 0.0000% |
| 30d | ⚠ 0/30d partial | 0 | 0 | 🟢 −26.31M SKY | −$1.12M | today @ $0.04 | 0.0000% |
| 90d | ⚠ 0/90d partial | 0 | 0 | 🟢 −136.07M SKY | −$5.81M | today @ $0.04 | 0.0000% |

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
| 2026-11-05 | 0 | 0 | −4.81M | −$205.3K |
| 2026-11-06 | 0 | 0 | −6.56M | −$280.2K |
| 2026-11-07 | 0 | 0 | −1.07M | −$45.7K |
| 2026-11-10 | 0 | 0 | 0 | $0 |
| 2026-11-13 | 0 | 0 | −1.34M | −$57.4K |
| 2026-11-14 | 0 | 0 | −497.7K | −$21.2K |
| 2026-11-17 | 0 | 0 | −5.69M | −$242.9K |
| 2026-11-19 | 0 | 0 | −3.71M | −$158.5K |
| 2026-11-21 | 0 | 0 | 0 | $0 |
| 2026-11-25 | 0 | 0 | 0 | $0 |
| 2026-11-26 | 0 | 0 | −7.43M | −$317.4K |
| 2026-11-27 | 0 | 0 | 0 | $0 |
| 2026-11-28 | 0 | 0 | 0 | $0 |
| 2026-11-29 | 0 | 0 | 0 | $0 |


---

## Lighter (LIT)

**Price:** $2.12    **Circulating:** 0 LIT    **AF balance:** 0 LIT    **Total staked:** 0 LIT

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 LIT | $0 | today @ $2.12 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | · 0 LIT | $0 | today @ $2.12 | 0.0000% |
| 30d | ⚠ 22/30d partial | 0 | 991.4K | 🟢 −991.4K LIT | −$2.80M | per-day (100%) | 0.0000% |
| 90d | 82/90d | 0 | 2.91M | 🟢 −2.91M LIT | −$9.61M | per-day (100%) | 0.0000% |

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
| 2026-11-14 | 0 | 46.8K | −46.8K | −$152.0K |
| 2026-11-15 | 0 | 56.4K | −56.4K | −$162.4K |
| 2026-11-16 | 0 | 55.6K | −55.6K | −$157.4K |
| 2026-11-17 | 0 | 37.3K | −37.3K | −$110.8K |
| 2026-11-18 | 0 | 36.1K | −36.1K | −$104.3K |
| 2026-11-19 | 0 | 48.9K | −48.9K | −$133.1K |
| 2026-11-20 | 0 | 61.1K | −61.1K | −$168.5K |
| 2026-11-21 | 0 | 80.1K | −80.1K | −$188.6K |
| 2026-11-22 | 0 | 33.2K | −33.2K | −$77.4K |
| 2026-11-23 | 0 | 81.2K | −81.2K | −$194.5K |
| 2026-11-24 | 0 | 41.4K | −41.4K | −$100.4K |
| 2026-11-25 | 0 | 39.5K | −39.5K | −$94.3K |
| 2026-11-26 | 0 | 40.6K | −40.6K | −$97.3K |
| 2026-11-27 | 0 | 39.9K | −39.9K | −$98.5K |


---

## Morpho (MORPHO)

**Price:** $1.39    **Circulating:** 0 MORPHO    **AF balance:** 0 MORPHO    **Total staked:** 0 MORPHO

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 202.7K | 0 | 🔴 +97.4K MORPHO | +$135.3K | today @ $1.39 | 0.0000% |
| 7d | ⚠ 0/7d partial | 1.42M | 0 | 🔴 +681.5K MORPHO | +$947.3K | today @ $1.39 | 0.0000% |
| 30d | ⚠ 0/30d partial | 7.08M | 0 | 🔴 +3.12M MORPHO | +$4.34M | today @ $1.39 | 0.0000% |
| 90d | ⚠ 0/90d partial | 19.24M | 0 | 🔴 +8.96M MORPHO | +$12.46M | today @ $1.39 | 0.0000% |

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
| 2026-11-22 | 202.7K | 0 | +97.4K | +$135.3K |
| 2026-11-23 | 202.7K | 0 | +97.4K | +$135.3K |
| 2026-11-24 | 202.7K | 0 | +97.4K | +$135.3K |
| 2026-11-25 | 202.7K | 0 | +97.4K | +$135.3K |
| 2026-11-26 | 202.7K | 0 | +97.4K | +$135.3K |
| 2026-11-27 | 202.7K | 0 | +97.4K | +$135.3K |
| 2026-11-28 | 202.7K | 0 | +97.4K | +$135.3K |
| 2026-11-29 | 202.7K | 0 | +97.4K | +$135.3K |
| 2026-11-30 | 202.7K | 0 | +97.4K | +$135.3K |
| 2026-12-01 | 202.7K | 0 | +97.4K | +$135.3K |
| 2026-12-02 | 202.7K | 0 | +97.4K | +$135.3K |
| 2026-12-03 | 202.7K | 0 | +97.4K | +$135.3K |
| 2026-12-04 | 202.7K | 0 | +97.4K | +$135.3K |
| 2026-12-05 | 202.7K | 0 | +97.4K | +$135.3K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-06 | 202.7K | $281.7K |
| 2026-12-07 | 202.7K | $281.7K |
| 2026-12-08 | 202.7K | $281.7K |
| 2026-12-09 | 202.7K | $281.7K |
| 2026-12-10 | 202.7K | $281.7K |
| 2026-12-11 | 202.7K | $281.7K |
| 2026-12-12 | 202.7K | $281.7K |
| 2026-12-13 | 202.7K | $281.7K |


---

## Pendle (PENDLE)

**Price:** $0.97    **Circulating:** 0 PENDLE    **AF balance:** 0 PENDLE    **Total staked:** 0 PENDLE

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 PENDLE | $0 | today @ $0.97 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | · 0 PENDLE | $0 | today @ $0.97 | 0.0000% |
| 30d | ⚠ 0/30d partial | 0 | 0 | · 0 PENDLE | $0 | today @ $0.97 | 0.0000% |
| 90d | ⚠ 0/90d partial | 0 | 0 | · 0 PENDLE | $0 | today @ $0.97 | 0.0000% |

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

**Price:** $0.16    **Circulating:** 0 JTO    **AF balance:** 0 JTO    **Total staked:** 0 JTO

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 626.2K | 0 | 🔴 +214.3K JTO | +$34.5K | today @ $0.16 | 0.0000% |
| 7d | ⚠ 0/7d partial | 4.38M | 0 | 🔴 +1.50M JTO | +$241.3K | today @ $0.16 | 0.0000% |
| 30d | ⚠ 0/30d partial | 18.79M | 0 | 🔴 +6.43M JTO | +$1.03M | today @ $0.16 | 0.0000% |
| 90d | ⚠ 0/90d partial | 56.36M | 0 | 🔴 +19.29M JTO | +$3.10M | today @ $0.16 | 0.0000% |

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
| 2026-11-22 | 626.2K | 0 | +214.3K | +$34.5K |
| 2026-11-23 | 626.2K | 0 | +214.3K | +$34.5K |
| 2026-11-24 | 626.2K | 0 | +214.3K | +$34.5K |
| 2026-11-25 | 626.2K | 0 | +214.3K | +$34.5K |
| 2026-11-26 | 626.2K | 0 | +214.3K | +$34.5K |
| 2026-11-27 | 626.2K | 0 | +214.3K | +$34.5K |
| 2026-11-28 | 626.2K | 0 | +214.3K | +$34.5K |
| 2026-11-29 | 626.2K | 0 | +214.3K | +$34.5K |
| 2026-11-30 | 626.2K | 0 | +214.3K | +$34.5K |
| 2026-12-01 | 626.2K | 0 | +214.3K | +$34.5K |
| 2026-12-02 | 626.2K | 0 | +214.3K | +$34.5K |
| 2026-12-03 | 626.2K | 0 | +214.3K | +$34.5K |
| 2026-12-04 | 626.2K | 0 | +214.3K | +$34.5K |
| 2026-12-05 | 626.2K | 0 | +214.3K | +$34.5K |

### Next 1 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-06 | 626.2K | $100.7K |


---

## Jupiter (JUP)

**Price:** $0.19    **Circulating:** 0 JUP    **AF balance:** 0 JUP    **Total staked:** 0 JUP

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 JUP | $0 | today @ $0.19 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | · 0 JUP | $0 | today @ $0.19 | 0.0000% |
| 30d | ⚠ 21/30d partial | 53.47M | 14.88M | 🔴 +674.8K JUP | −$773.7K | per-day (95%) | 0.0000% |
| 90d | 81/90d | 160.41M | 28.35M | 🔴 +18.31M JUP | +$4.97M | per-day (99%) | 0.0000% |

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
| 2026-11-14 | 0 | 753.4K | −753.4K | −$199.6K |
| 2026-11-15 | 0 | 873.8K | −873.8K | −$216.8K |
| 2026-11-16 | 0 | 1.43M | −1.43M | −$381.1K |
| 2026-11-17 | 0 | 265.7K | −265.7K | −$64.0K |
| 2026-11-18 | 0 | 239.0K | −239.0K | −$62.7K |
| 2026-11-19 | 0 | 218.1K | −218.1K | −$57.2K |
| 2026-11-20 | 0 | 508.6K | −508.6K | −$127.1K |
| 2026-11-21 | 0 | 613.3K | −613.3K | −$139.5K |
| 2026-11-22 | 0 | 298.9K | −298.9K | −$65.1K |
| 2026-11-23 | 0 | 355.5K | −355.5K | −$79.8K |
| 2026-11-24 | 0 | 211.9K | −211.9K | −$50.2K |
| 2026-11-25 | 0 | 2.0K | −2.0K | −$452.00 |
| 2026-11-26 | 0 | 1.0K | −1.0K | −$237.00 |
| 2026-11-27 | 53.47M | 0 | +15.55M | +$3.00M |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-27 | 53.47M | $10.31M |
| 2027-01-27 | 53.47M | $10.31M |
| 2027-02-27 | 53.47M | $10.31M |
| 2027-03-27 | 53.47M | $10.31M |
| 2027-04-27 | 53.47M | $10.31M |
| 2027-05-27 | 53.47M | $10.31M |
| 2027-06-27 | 53.47M | $10.31M |
| 2027-07-27 | 53.47M | $10.31M |


---

## Fluid (FLUID)

**Price:** $1.14    **Circulating:** 0 FLUID    **AF balance:** 0 FLUID    **Total staked:** 0 FLUID

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 509.1K | 0 | 🔴 +152.7K FLUID | +$174.1K | today @ $1.14 | 0.0000% |
| 7d | ⚠ 0/7d partial | 563.9K | 0 | 🔴 +169.2K FLUID | +$192.9K | today @ $1.14 | 0.0000% |
| 30d | ⚠ 0/30d partial | 774.0K | 0 | 🔴 +232.2K FLUID | +$264.7K | today @ $1.14 | 0.0000% |
| 90d | ⚠ 0/90d partial | 2.32M | 0 | 🔴 +696.6K FLUID | +$794.1K | today @ $1.14 | 0.0000% |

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
| 2026-11-22 | 9.1K | 0 | +2.7K | +$3.1K |
| 2026-11-23 | 9.1K | 0 | +2.7K | +$3.1K |
| 2026-11-24 | 9.1K | 0 | +2.7K | +$3.1K |
| 2026-11-25 | 9.1K | 0 | +2.7K | +$3.1K |
| 2026-11-26 | 9.1K | 0 | +2.7K | +$3.1K |
| 2026-11-27 | 9.1K | 0 | +2.7K | +$3.1K |
| 2026-11-28 | 9.1K | 0 | +2.7K | +$3.1K |
| 2026-11-29 | 9.1K | 0 | +2.7K | +$3.1K |
| 2026-11-30 | 9.1K | 0 | +2.7K | +$3.1K |
| 2026-12-01 | 9.1K | 0 | +2.7K | +$3.1K |
| 2026-12-02 | 9.1K | 0 | +2.7K | +$3.1K |
| 2026-12-03 | 9.1K | 0 | +2.7K | +$3.1K |
| 2026-12-04 | 9.1K | 0 | +2.7K | +$3.1K |
| 2026-12-05 | 509.1K | 0 | +152.7K | +$174.1K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-06 | 9.1K | $10.4K |
| 2026-12-07 | 9.1K | $10.4K |
| 2026-12-08 | 9.1K | $10.4K |
| 2026-12-09 | 9.1K | $10.4K |
| 2026-12-10 | 9.1K | $10.4K |
| 2026-12-11 | 9.1K | $10.4K |
| 2026-12-12 | 9.1K | $10.4K |
| 2026-12-13 | 9.1K | $10.4K |


---

## Collector Crypt (CARDS)

**Price:** $0.13    **Circulating:** 0 CARDS    **AF balance:** 0 CARDS    **Total staked:** 0 CARDS

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 CARDS | $0 | today @ $0.13 | 0.0000% |
| 7d | ⚠ 0/7d partial | 44.67M | 0 | 🔴 +11.94M CARDS | +$1.57M | today @ $0.13 | 0.0000% |
| 30d | ⚠ 15/30d partial | 44.67M | 817.2K | 🔴 +11.12M CARDS | +$1.43M | per-day (94%) | 0.0000% |
| 90d | ⚠ 66/90d partial | 134.02M | 54.37M | 🟢 −18.56M CARDS | −$2.31M | per-day (97%) | 0.0000% |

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
| 2026-11-08 | 0 | 16.3K | −16.3K | −$3.8K |
| 2026-11-09 | 0 | 32.5K | −32.5K | −$6.9K |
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
| 2026-12-01 | 44.67M | 0 | +11.94M | +$1.57M |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2027-01-01 | 44.67M | $5.86M |
| 2027-02-01 | 44.67M | $5.86M |
| 2027-03-01 | 44.67M | $5.86M |
| 2027-04-01 | 44.67M | $5.86M |
| 2027-05-01 | 44.67M | $5.86M |
| 2027-06-01 | 44.67M | $5.86M |
| 2027-07-01 | 44.67M | $5.86M |
| 2027-08-01 | 44.67M | $5.86M |


---

## pump.fun (PUMP)

**Price:** $0.00    **Circulating:** 0 PUMP    **AF balance:** 0 PUMP    **Total staked:** 0 PUMP

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 359.91M | 0 | 🔴 +160.31M PUMP | +$370.1K | today @ $0.00 | 0.0000% |
| 7d | ⚠ 0/7d partial | 2.52B | 0 | 🔴 +1.12B PUMP | +$2.59M | today @ $0.00 | 0.0000% |
| 30d | ⚠ 22/30d partial | 20.80B | 4.02B | 🔴 +3.79B PUMP | +$12.20M | per-day (73%) | 0.0000% |
| 90d | 82/90d | 62.39B | 15.31B | 🔴 +8.12B PUMP | +$32.07M | per-day (91%) | 0.0000% |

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
| 2026-11-22 | 359.91M | 181.07M | −20.77M | −$48.8K |
| 2026-11-23 | 359.91M | 226.55M | −66.24M | −$172.2K |
| 2026-11-24 | 359.91M | 224.33M | −64.02M | −$162.0K |
| 2026-11-25 | 359.91M | 239.35M | −79.04M | −$193.0K |
| 2026-11-26 | 359.91M | 209.27M | −48.97M | −$126.0K |
| 2026-11-27 | 359.91M | 191.45M | −31.14M | −$80.3K |
| 2026-11-28 | 359.91M | 0 | +160.31M | +$370.1K |
| 2026-11-29 | 359.91M | 0 | +160.31M | +$370.1K |
| 2026-11-30 | 359.91M | 0 | +160.31M | +$370.1K |
| 2026-12-01 | 359.91M | 0 | +160.31M | +$370.1K |
| 2026-12-02 | 359.91M | 0 | +160.31M | +$370.1K |
| 2026-12-03 | 359.91M | 0 | +160.31M | +$370.1K |
| 2026-12-04 | 359.91M | 0 | +160.31M | +$370.1K |
| 2026-12-05 | 359.91M | 0 | +160.31M | +$370.1K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-06 | 359.91M | $831.0K |
| 2026-12-07 | 359.91M | $831.0K |
| 2026-12-08 | 359.91M | $831.0K |
| 2026-12-09 | 359.91M | $831.0K |
| 2026-12-10 | 359.91M | $831.0K |
| 2026-12-11 | 359.91M | $831.0K |
| 2026-12-12 | 10.36B | $23.92M |
| 2026-12-13 | 359.91M | $831.0K |


---

## LayerZero (ZRO)

**Price:** $0.72    **Circulating:** 0 ZRO    **AF balance:** 0 ZRO    **Total staked:** 0 ZRO

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 ZRO | $0 | today @ $0.72 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | · 0 ZRO | $0 | today @ $0.72 | 0.0000% |
| 30d | ⚠ 1/30d partial | 23.63M | 188.7K | 🔴 +11.27M ZRO | +$7.98M | per-day (50%) | 0.0000% |
| 90d | ⚠ 1/90d partial | 70.89M | 188.7K | 🔴 +34.20M ZRO | +$24.54M | per-day (25%) | 0.0000% |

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
| 2026-05-04 | 0 | 151.0K | −151.0K | −$206.6K |
| 2026-05-20 | 23.63M | 0 | +11.46M | +$8.28M |
| 2026-06-02 | 0 | 124.1K | −124.1K | −$141.2K |
| 2026-06-03 | 0 | 120.5K | −120.5K | −$154.0K |
| 2026-06-20 | 23.63M | 0 | +11.46M | +$8.28M |
| 2026-07-08 | 0 | 143.8K | −143.8K | −$134.5K |
| 2026-07-20 | 23.63M | 0 | +11.46M | +$8.28M |
| 2026-08-06 | 0 | 170.3K | −170.3K | −$131.6K |
| 2026-08-20 | 23.63M | 0 | +11.46M | +$8.28M |
| 2026-09-04 | 0 | 169.3K | −169.3K | −$191.1K |
| 2026-09-20 | 23.63M | 0 | +11.46M | +$8.28M |
| 2026-10-20 | 23.63M | 0 | +11.46M | +$8.28M |
| 2026-11-06 | 0 | 188.7K | −188.7K | −$300.3K |
| 2026-11-20 | 23.63M | 0 | +11.46M | +$8.28M |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-20 | 23.63M | $17.07M |
| 2027-01-20 | 23.63M | $17.07M |
| 2027-02-20 | 23.63M | $17.07M |
| 2027-03-20 | 23.63M | $17.07M |
| 2027-04-20 | 23.63M | $17.07M |
| 2027-05-20 | 23.63M | $17.07M |
| 2027-06-20 | 23.63M | $17.07M |
| 2027-07-20 | 23.63M | $17.07M |


---

## Ethena (ENA)

**Price:** $0.09    **Circulating:** 0 ENA    **AF balance:** 0 ENA    **Total staked:** 0 ENA

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 10.75M | 0 | 🔴 +4.11M ENA | +$367.0K | today @ $0.09 | 0.0000% |
| 7d | ⚠ 0/7d partial | 75.22M | 0 | 🔴 +28.77M ENA | +$2.57M | today @ $0.09 | 0.0000% |
| 30d | ⚠ 0/30d partial | 322.39M | 0 | 🔴 +123.30M ENA | +$11.01M | today @ $0.09 | 0.0000% |
| 90d | ⚠ 0/90d partial | 967.16M | 0 | 🔴 +369.89M ENA | +$33.03M | today @ $0.09 | 0.0000% |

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
| 2026-11-22 | 10.75M | 0 | +4.11M | +$367.0K |
| 2026-11-23 | 10.75M | 0 | +4.11M | +$367.0K |
| 2026-11-24 | 10.75M | 0 | +4.11M | +$367.0K |
| 2026-11-25 | 10.75M | 0 | +4.11M | +$367.0K |
| 2026-11-26 | 10.75M | 0 | +4.11M | +$367.0K |
| 2026-11-27 | 10.75M | 0 | +4.11M | +$367.0K |
| 2026-11-28 | 10.75M | 0 | +4.11M | +$367.0K |
| 2026-11-29 | 10.75M | 0 | +4.11M | +$367.0K |
| 2026-11-30 | 10.75M | 0 | +4.11M | +$367.0K |
| 2026-12-01 | 10.75M | 0 | +4.11M | +$367.0K |
| 2026-12-02 | 10.75M | 0 | +4.11M | +$367.0K |
| 2026-12-03 | 10.75M | 0 | +4.11M | +$367.0K |
| 2026-12-04 | 10.75M | 0 | +4.11M | +$367.0K |
| 2026-12-05 | 10.75M | 0 | +4.11M | +$367.0K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-06 | 10.75M | $959.6K |
| 2026-12-07 | 10.75M | $959.6K |
| 2026-12-08 | 10.75M | $959.6K |
| 2026-12-09 | 10.75M | $959.6K |
| 2026-12-10 | 10.75M | $959.6K |
| 2026-12-11 | 10.75M | $959.6K |
| 2026-12-12 | 10.75M | $959.6K |
| 2026-12-13 | 10.75M | $959.6K |


---

## Aerodrome (AERO)

**Price:** $0.31    **Circulating:** 0 AERO    **AF balance:** 0 AERO    **Total staked:** 0 AERO

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 AERO | $0 | today @ $0.31 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | · 0 AERO | $0 | today @ $0.31 | 0.0000% |
| 30d | ⚠ 0/30d partial | 0 | 0 | · 0 AERO | $0 | today @ $0.31 | 0.0000% |
| 90d | ⚠ 0/90d partial | 0 | 0 | · 0 AERO | $0 | today @ $0.31 | 0.0000% |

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
| 7d | ⚠ 0/7d partial | 0 | 0 | · 0 DYDX | $0 | today @ $0.05 | 0.0000% |
| 30d | ⚠ 22/30d partial | 0 | 1.96M | 🟢 −1.96M DYDX | −$156.7K | per-day (100%) | 0.0000% |
| 90d | 82/90d | 0 | 6.22M | 🟢 −6.22M DYDX | −$681.1K | per-day (100%) | 0.0000% |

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
| 2026-11-14 | 0 | 79.5K | −79.5K | −$7.1K |
| 2026-11-15 | 0 | 160.8K | −160.8K | −$12.4K |
| 2026-11-16 | 0 | 93.9K | −93.9K | −$7.5K |
| 2026-11-17 | 0 | 86.1K | −86.1K | −$6.9K |
| 2026-11-18 | 0 | 71.1K | −71.1K | −$5.9K |
| 2026-11-19 | 0 | 22.7K | −22.7K | −$1.8K |
| 2026-11-20 | 0 | 48.4K | −48.4K | −$3.7K |
| 2026-11-21 | 0 | 75.6K | −75.6K | −$5.4K |
| 2026-11-22 | 0 | 74.4K | −74.4K | −$5.1K |
| 2026-11-23 | 0 | 113.8K | −113.8K | −$7.9K |
| 2026-11-24 | 0 | 210.8K | −210.8K | −$15.1K |
| 2026-11-25 | 0 | 238.9K | −238.9K | −$16.7K |
| 2026-11-26 | 0 | 42.3K | −42.3K | −$2.9K |
| 2026-11-27 | 0 | 46.2K | −46.2K | −$3.2K |


---

## Meteora (MET)

**Price:** $0.14    **Circulating:** 0 MET    **AF balance:** 0 MET    **Total staked:** 0 MET

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 291.3K | 0 | 🔴 +110.1K MET | +$15.1K | today @ $0.14 | 0.0000% |
| 7d | ⚠ 0/7d partial | 2.04M | 0 | 🔴 +770.9K MET | +$106.0K | today @ $0.14 | 0.0000% |
| 30d | ⚠ 0/30d partial | 8.74M | 0 | 🔴 +3.30M MET | +$454.3K | today @ $0.14 | 0.0000% |
| 90d | ⚠ 0/90d partial | 26.21M | 0 | 🔴 +9.91M MET | +$1.36M | today @ $0.14 | 0.0000% |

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
| 2026-11-22 | 291.3K | 0 | +110.1K | +$15.1K |
| 2026-11-23 | 291.3K | 0 | +110.1K | +$15.1K |
| 2026-11-24 | 291.3K | 0 | +110.1K | +$15.1K |
| 2026-11-25 | 291.3K | 0 | +110.1K | +$15.1K |
| 2026-11-26 | 291.3K | 0 | +110.1K | +$15.1K |
| 2026-11-27 | 291.3K | 0 | +110.1K | +$15.1K |
| 2026-11-28 | 291.3K | 0 | +110.1K | +$15.1K |
| 2026-11-29 | 291.3K | 0 | +110.1K | +$15.1K |
| 2026-11-30 | 291.3K | 0 | +110.1K | +$15.1K |
| 2026-12-01 | 291.3K | 0 | +110.1K | +$15.1K |
| 2026-12-02 | 291.3K | 0 | +110.1K | +$15.1K |
| 2026-12-03 | 291.3K | 0 | +110.1K | +$15.1K |
| 2026-12-04 | 291.3K | 0 | +110.1K | +$15.1K |
| 2026-12-05 | 291.3K | 0 | +110.1K | +$15.1K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-06 | 291.3K | $40.0K |
| 2026-12-07 | 291.3K | $40.0K |
| 2026-12-08 | 291.3K | $40.0K |
| 2026-12-09 | 291.3K | $40.0K |
| 2026-12-10 | 291.3K | $40.0K |
| 2026-12-11 | 291.3K | $40.0K |
| 2026-12-12 | 291.3K | $40.0K |
| 2026-12-13 | 291.3K | $40.0K |


---

## Sanctum (CLOUD)

**Price:** $0.05    **Circulating:** 0 CLOUD    **AF balance:** 0 CLOUD    **Total staked:** 0 CLOUD

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 347.8K | 0 | 🔴 +118.1K CLOUD | +$5.9K | today @ $0.05 | 0.0000% |
| 7d | ⚠ 0/7d partial | 2.43M | 0 | 🔴 +826.5K CLOUD | +$41.0K | today @ $0.05 | 0.0000% |
| 30d | ⚠ 0/30d partial | 10.43M | 0 | 🔴 +3.54M CLOUD | +$175.6K | today @ $0.05 | 0.0000% |
| 90d | ⚠ 0/90d partial | 46.30M | 0 | 🔴 +15.13M CLOUD | +$749.8K | today @ $0.05 | 0.0000% |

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
| 2026-11-22 | 347.8K | 0 | +118.1K | +$5.9K |
| 2026-11-23 | 347.8K | 0 | +118.1K | +$5.9K |
| 2026-11-24 | 347.8K | 0 | +118.1K | +$5.9K |
| 2026-11-25 | 347.8K | 0 | +118.1K | +$5.9K |
| 2026-11-26 | 347.8K | 0 | +118.1K | +$5.9K |
| 2026-11-27 | 347.8K | 0 | +118.1K | +$5.9K |
| 2026-11-28 | 347.8K | 0 | +118.1K | +$5.9K |
| 2026-11-29 | 347.8K | 0 | +118.1K | +$5.9K |
| 2026-11-30 | 347.8K | 0 | +118.1K | +$5.9K |
| 2026-12-01 | 347.8K | 0 | +118.1K | +$5.9K |
| 2026-12-02 | 347.8K | 0 | +118.1K | +$5.9K |
| 2026-12-03 | 347.8K | 0 | +118.1K | +$5.9K |
| 2026-12-04 | 347.8K | 0 | +118.1K | +$5.9K |
| 2026-12-05 | 347.8K | 0 | +118.1K | +$5.9K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-06 | 347.8K | $17.2K |
| 2026-12-07 | 347.8K | $17.2K |
| 2026-12-08 | 347.8K | $17.2K |
| 2026-12-09 | 347.8K | $17.2K |
| 2026-12-10 | 347.8K | $17.2K |
| 2026-12-11 | 347.8K | $17.2K |
| 2026-12-12 | 347.8K | $17.2K |
| 2026-12-13 | 347.8K | $17.2K |


---

## Drift (DRIFT)

**Price:** $0.01    **Circulating:** 0 DRIFT    **AF balance:** 0 DRIFT    **Total staked:** 0 DRIFT

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 644.2K | 0 | 🔴 +302.8K DRIFT | +$2.1K | today @ $0.01 | 0.0000% |
| 7d | ⚠ 0/7d partial | 4.51M | 0 | 🔴 +2.12M DRIFT | +$14.9K | today @ $0.01 | 0.0000% |
| 30d | ⚠ 0/30d partial | 19.33M | 0 | 🔴 +9.08M DRIFT | +$64.0K | today @ $0.01 | 0.0000% |
| 90d | ⚠ 0/90d partial | 57.98M | 0 | 🔴 +27.25M DRIFT | +$192.1K | today @ $0.01 | 0.0000% |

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
| 2026-11-22 | 644.2K | 0 | +302.8K | +$2.1K |
| 2026-11-23 | 644.2K | 0 | +302.8K | +$2.1K |
| 2026-11-24 | 644.2K | 0 | +302.8K | +$2.1K |
| 2026-11-25 | 644.2K | 0 | +302.8K | +$2.1K |
| 2026-11-26 | 644.2K | 0 | +302.8K | +$2.1K |
| 2026-11-27 | 644.2K | 0 | +302.8K | +$2.1K |
| 2026-11-28 | 644.2K | 0 | +302.8K | +$2.1K |
| 2026-11-29 | 644.2K | 0 | +302.8K | +$2.1K |
| 2026-11-30 | 644.2K | 0 | +302.8K | +$2.1K |
| 2026-12-01 | 644.2K | 0 | +302.8K | +$2.1K |
| 2026-12-02 | 644.2K | 0 | +302.8K | +$2.1K |
| 2026-12-03 | 644.2K | 0 | +302.8K | +$2.1K |
| 2026-12-04 | 644.2K | 0 | +302.8K | +$2.1K |
| 2026-12-05 | 644.2K | 0 | +302.8K | +$2.1K |

### Next 8 projected unlocks

| Date | Unlocks (tokens) | Unlocks @ today's price |
|---|---|---|
| 2026-12-06 | 644.2K | $4.5K |
| 2026-12-07 | 644.2K | $4.5K |
| 2026-12-08 | 644.2K | $4.5K |
| 2026-12-09 | 644.2K | $4.5K |
| 2026-12-10 | 644.2K | $4.5K |
| 2026-12-11 | 644.2K | $4.5K |
| 2026-12-12 | 644.2K | $4.5K |
| 2026-12-13 | 644.2K | $4.5K |


---

## Uniswap (UNI)

**Price:** $3.85    **Circulating:** 0 UNI    **AF balance:** 0 UNI    **Total staked:** 0 UNI

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 UNI | $0 | today @ $3.85 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | · 0 UNI | $0 | today @ $3.85 | 0.0000% |
| 30d | ⚠ 23/30d partial | 0 | 890.4K | 🟢 −890.4K UNI | −$4.83M | per-day (100%) | 0.0000% |
| 90d | 83/90d | 0 | 3.67M | 🟢 −3.67M UNI | −$25.54M | per-day (100%) | 0.0000% |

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
| 2026-11-15 | 0 | 47.3K | −47.3K | −$231.1K |
| 2026-11-16 | 0 | 33.7K | −33.7K | −$174.5K |
| 2026-11-17 | 0 | 41.0K | −41.0K | −$211.6K |
| 2026-11-18 | 0 | 35.2K | −35.2K | −$187.0K |
| 2026-11-19 | 0 | 46.7K | −46.7K | −$242.0K |
| 2026-11-20 | 0 | 65.2K | −65.2K | −$321.4K |
| 2026-11-21 | 0 | 57.5K | −57.5K | −$257.0K |
| 2026-11-22 | 0 | 25.6K | −25.6K | −$121.4K |
| 2026-11-23 | 0 | 58.8K | −58.8K | −$275.5K |
| 2026-11-24 | 0 | 33.4K | −33.4K | −$161.7K |
| 2026-11-25 | 0 | 52.3K | −52.3K | −$246.6K |
| 2026-11-26 | 0 | 21.8K | −21.8K | −$103.2K |
| 2026-11-27 | 0 | 37.3K | −37.3K | −$173.6K |
| 2026-11-28 | 0 | 19.3K | −19.3K | −$92.9K |


---

## Raydium (RAY)

**Price:** $1.10    **Circulating:** 0 RAY    **AF balance:** 0 RAY    **Total staked:** 0 RAY

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 RAY | $0 | today @ $1.10 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | · 0 RAY | $0 | today @ $1.10 | 0.0000% |
| 30d | ⚠ 23/30d partial | 0 | 548.9K | 🟢 −548.9K RAY | −$813.7K | per-day (100%) | 0.0000% |
| 90d | 83/90d | 0 | 4.11M | 🟢 −4.11M RAY | −$6.67M | per-day (100%) | 0.0000% |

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
| 2026-11-15 | 0 | 19.4K | −19.4K | −$26.1K |
| 2026-11-16 | 0 | 24.7K | −24.7K | −$35.4K |
| 2026-11-17 | 0 | 23.0K | −23.0K | −$32.1K |
| 2026-11-18 | 0 | 27.0K | −27.0K | −$39.4K |
| 2026-11-19 | 0 | 26.6K | −26.6K | −$37.2K |
| 2026-11-20 | 0 | 32.1K | −32.1K | −$44.6K |
| 2026-11-21 | 0 | 24.3K | −24.3K | −$31.3K |
| 2026-11-22 | 0 | 17.5K | −17.5K | −$23.4K |
| 2026-11-23 | 0 | 36.5K | −36.5K | −$48.1K |
| 2026-11-24 | 0 | 19.4K | −19.4K | −$25.5K |
| 2026-11-25 | 0 | 29.6K | −29.6K | −$36.5K |
| 2026-11-26 | 0 | 13.8K | −13.8K | −$18.3K |
| 2026-11-27 | 0 | 17.6K | −17.6K | −$22.8K |
| 2026-11-28 | 0 | 13.3K | −13.3K | −$17.3K |


---

## Euler (EUL)

**Price:** $0.82    **Circulating:** 0 EUL    **AF balance:** 0 EUL    **Total staked:** 0 EUL

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 EUL | $0 | today @ $0.82 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | · 0 EUL | $0 | today @ $0.82 | 0.0000% |
| 30d | ⚠ 1/30d partial | 0 | 0 | 🟢 −0 EUL | −$0.01 | per-day (100%) | 0.0000% |
| 90d | ⚠ 6/90d partial | 0 | 0 | 🟢 −0 EUL | −$0.35 | per-day (100%) | 0.0000% |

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

**Price:** $0.22    **Circulating:** 0 GNS    **AF balance:** 0 GNS    **Total staked:** 0 GNS

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 GNS | $0 | today @ $0.22 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | · 0 GNS | $0 | today @ $0.22 | 0.0000% |
| 30d | ⚠ 18/30d partial | 0 | 109.2K | 🟢 −109.2K GNS | −$33.1K | per-day (100%) | 0.0000% |
| 90d | 78/90d | 0 | 282.6K | 🟢 −282.6K GNS | −$109.0K | per-day (100%) | 0.0000% |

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
| 2026-11-10 | 0 | 2.9K | −2.9K | −$1.2K |
| 2026-11-15 | 0 | 1.6K | −1.6K | −$525.00 |
| 2026-11-16 | 0 | 9.3K | −9.3K | −$3.1K |
| 2026-11-17 | 0 | 4.9K | −4.9K | −$1.6K |
| 2026-11-18 | 0 | 3.1K | −3.1K | −$996.00 |
| 2026-11-19 | 0 | 7.2K | −7.2K | −$2.3K |
| 2026-11-20 | 0 | 6.9K | −6.9K | −$2.2K |
| 2026-11-21 | 0 | 5.7K | −5.7K | −$1.7K |
| 2026-11-22 | 0 | 4.3K | −4.3K | −$1.3K |
| 2026-11-23 | 0 | 6.3K | −6.3K | −$1.9K |
| 2026-11-24 | 0 | 8.3K | −8.3K | −$2.4K |
| 2026-11-25 | 0 | 29.9K | −29.9K | −$8.2K |
| 2026-11-26 | 0 | 3.5K | −3.5K | −$984.00 |
| 2026-11-27 | 0 | 9.7K | −9.7K | −$2.7K |


---

## Orca (ORCA)

**Price:** $1.06    **Circulating:** 0 ORCA    **AF balance:** 0 ORCA    **Total staked:** 0 ORCA

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 ORCA | $0 | today @ $1.06 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | · 0 ORCA | $0 | today @ $1.06 | 0.0000% |
| 30d | ⚠ 23/30d partial | 0 | 35.6K | 🟢 −35.6K ORCA | −$43.4K | per-day (100%) | 0.0000% |
| 90d | 83/90d | 0 | 510.1K | 🟢 −510.1K ORCA | −$826.7K | per-day (100%) | 0.0000% |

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
| 2026-11-15 | 0 | 1.7K | −1.7K | −$1.9K |
| 2026-11-16 | 0 | 1.5K | −1.5K | −$1.8K |
| 2026-11-17 | 0 | 1.7K | −1.7K | −$1.9K |
| 2026-11-18 | 0 | 1.3K | −1.3K | −$1.5K |
| 2026-11-19 | 0 | 2.4K | −2.4K | −$2.7K |
| 2026-11-20 | 0 | 2.0K | −2.0K | −$2.2K |
| 2026-11-21 | 0 | 1.5K | −1.5K | −$1.6K |
| 2026-11-22 | 0 | 899 | −899 | −$1.1K |
| 2026-11-23 | 0 | 1.9K | −1.9K | −$2.3K |
| 2026-11-24 | 0 | 1.2K | −1.2K | −$1.4K |
| 2026-11-25 | 0 | 1.6K | −1.6K | −$1.8K |
| 2026-11-26 | 0 | 1.1K | −1.1K | −$1.3K |
| 2026-11-27 | 0 | 1.3K | −1.3K | −$1.6K |
| 2026-11-28 | 0 | 616 | −616 | −$772.00 |


---

## Marinade Finance (MNDE)

**Price:** $0.02    **Circulating:** 0 MNDE    **AF balance:** 0 MNDE    **Total staked:** 0 MNDE

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 MNDE | $0 | today @ $0.02 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | · 0 MNDE | $0 | today @ $0.02 | 0.0000% |
| 30d | ⚠ 23/30d partial | 0 | 5.12M | 🟢 −5.12M MNDE | −$104.4K | per-day (100%) | 0.0000% |
| 90d | 83/90d | 0 | 23.14M | 🟢 −23.14M MNDE | −$521.4K | per-day (100%) | 0.0000% |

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
| 2026-11-15 | 0 | 219.1K | −219.1K | −$4.3K |
| 2026-11-16 | 0 | 207.1K | −207.1K | −$4.1K |
| 2026-11-17 | 0 | 216.9K | −216.9K | −$4.3K |
| 2026-11-18 | 0 | 208.0K | −208.0K | −$4.1K |
| 2026-11-19 | 0 | 209.5K | −209.5K | −$4.1K |
| 2026-11-20 | 0 | 198.5K | −198.5K | −$3.9K |
| 2026-11-21 | 0 | 213.0K | −213.0K | −$4.0K |
| 2026-11-22 | 0 | 213.1K | −213.1K | −$4.0K |
| 2026-11-23 | 0 | 217.2K | −217.2K | −$4.1K |
| 2026-11-24 | 0 | 205.2K | −205.2K | −$4.0K |
| 2026-11-25 | 0 | 215.0K | −215.0K | −$4.0K |
| 2026-11-26 | 0 | 215.5K | −215.5K | −$4.1K |
| 2026-11-27 | 0 | 211.5K | −211.5K | −$4.0K |
| 2026-11-28 | 0 | 205.8K | −205.8K | −$3.9K |


---

## ether.fi (ETHFI)

**Price:** $0.38    **Circulating:** 0 ETHFI    **AF balance:** 0 ETHFI    **Total staked:** 0 ETHFI

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 ETHFI | $0 | today @ $0.38 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | · 0 ETHFI | $0 | today @ $0.38 | 0.0000% |
| 30d | ⚠ 23/30d partial | 0 | 316.8K | 🟢 −316.8K ETHFI | −$163.1K | per-day (100%) | 0.0000% |
| 90d | 83/90d | 0 | 900.4K | 🟢 −900.4K ETHFI | −$553.5K | per-day (100%) | 0.0000% |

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
| 2026-11-15 | 0 | 11.2K | −11.2K | −$5.5K |
| 2026-11-16 | 0 | 13.8K | −13.8K | −$6.8K |
| 2026-11-17 | 0 | 16.9K | −16.9K | −$7.9K |
| 2026-11-18 | 0 | 14.5K | −14.5K | −$7.0K |
| 2026-11-19 | 0 | 13.0K | −13.0K | −$6.3K |
| 2026-11-20 | 0 | 14.6K | −14.6K | −$7.1K |
| 2026-11-21 | 0 | 14.2K | −14.2K | −$6.3K |
| 2026-11-22 | 0 | 11.2K | −11.2K | −$5.3K |
| 2026-11-23 | 0 | 18.4K | −18.4K | −$9.2K |
| 2026-11-24 | 0 | 14.5K | −14.5K | −$7.1K |
| 2026-11-25 | 0 | 15.7K | −15.7K | −$7.3K |
| 2026-11-26 | 0 | 17.0K | −17.0K | −$7.6K |
| 2026-11-27 | 0 | 19.6K | −19.6K | −$8.7K |
| 2026-11-28 | 0 | 15.0K | −15.0K | −$6.6K |


---

## CoW Protocol (COW)

**Price:** $0.08    **Circulating:** 0 COW    **AF balance:** 0 COW    **Total staked:** 0 COW

### Net Pressure roll-ups

| Window | Buyback coverage | Unlocks (source) | Buybacks (sink) | Net Pressure (tokens) | Net Pressure (USD) | USD method | % of supply |
|---|---|---|---|---|---|---|---|
| 24h | ⚠ 0/1d partial | 0 | 0 | · 0 COW | $0 | today @ $0.08 | 0.0000% |
| 7d | ⚠ 0/7d partial | 0 | 0 | · 0 COW | $0 | today @ $0.08 | 0.0000% |
| 30d | ⚠ 22/30d partial | 0 | 12.35M | 🟢 −12.35M COW | −$1.19M | per-day (100%) | 0.0000% |
| 90d | 82/90d | 0 | 27.19M | 🟢 −27.19M COW | −$3.22M | per-day (100%) | 0.0000% |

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
| 2026-11-14 | 0 | 1.35M | −1.35M | −$134.0K |
| 2026-11-15 | 0 | 792.3K | −792.3K | −$70.3K |
| 2026-11-16 | 0 | 417.5K | −417.5K | −$38.7K |
| 2026-11-17 | 0 | 352.2K | −352.2K | −$32.3K |
| 2026-11-18 | 0 | 231.4K | −231.4K | −$22.1K |
| 2026-11-19 | 0 | 367.5K | −367.5K | −$34.0K |
| 2026-11-20 | 0 | 1.55M | −1.55M | −$143.1K |
| 2026-11-21 | 0 | 843.9K | −843.9K | −$72.9K |
| 2026-11-22 | 0 | 267.4K | −267.4K | −$23.7K |
| 2026-11-23 | 0 | 691.4K | −691.4K | −$61.8K |
| 2026-11-24 | 0 | 194.9K | −194.9K | −$18.3K |
| 2026-11-25 | 0 | 375.2K | −375.2K | −$35.7K |
| 2026-11-26 | 0 | 517.0K | −517.0K | −$50.9K |
| 2026-11-27 | 0 | 535.5K | −535.5K | −$53.2K |


---
