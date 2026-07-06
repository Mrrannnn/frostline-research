> Machine-readable version; PDF of record available from the author.

# Private Credit's Cash-Flow Question: Evidence from the Public Filings of Twelve Listed BDCs (2026 Q2)

**William Wei** · Independent Researcher · Chicago · July 2026

---

## Abstract

This study measures the public disclosures of twelve listed U.S. Business Development Companies (BDCs) — the only continuously reporting window into private credit — as of the quarter ended March 31, 2026. Four indicator families are computed directly from filings: payment-in-kind (PIK) intensity, dual-basis non-accrual marks, price-to-net-asset-value (P/NAV) discounts, and a cash-basis distribution coverage ratio. Five results follow, each anchored to a disclosed figure. First, on a cash basis nine of twelve BDCs distribute more than their non-PIK investment income covers. Second, the gap between stated and cash-basis coverage is largest where reported coverage appears healthiest. Third, a sixteen-point recovery distribution built from one issuer's Schedule of Investments has a median of 40.3% with a left tail below 15%. Fourth, three non-traded vehicles breached their quarterly redemption limits, with pro-ration as low as 14.4% of tendered shares. Fifth, a composite stress score is inversely correlated with trailing three-month total return (Spearman −0.63 after trimming one outlier), indicating the market has already priced much, but not all, of what the filings show. Twelve falsifiable predictions, each testable against the quarter-ended-June-30 filings due in August, are stated.

---

## 1. Introduction

Private credit — non-bank lending to companies, typically unlisted and marked to a manager's quarterly fair-value estimate — has grown into a multi-trillion-dollar asset class whose interior is largely unobservable. Business Development Companies, regulated under the Investment Company Act of 1940, are the exception: they hold private-credit assets but file quarterly financial statements and full Schedules of Investments with the U.S. Securities and Exchange Commission [31][32]. This study treats the twelve largest listed BDCs as a keyhole and asks a single measurement question: **what do the filings show about the cash economics of these portfolios, and how much of it is already reflected in secondary-market prices?**

The exercise is observational. It reports what disclosed data show and where those data diverge from prices. It contains no investment advice, no trading signals, and no forecast of any security's future price. Every figure is traceable to a cited public filing or public source; the method and its limitations are set out in Section 2 before any result is presented.

---

## 2. Data and Methodology

The credibility of this study rests not on its conclusions but on its definitions. This section states the data sources, the four indicator definitions (each with its formula), the validation discipline applied, and the known limitations — all before the findings.

### 2.1 Data sources

| Source | Use | Basis |
|---|---|---|
| SEC EDGAR company facts (XBRL) [31] | Financial time series for all four indicators | Point-in-time; each observation carries its period-end, filing date, and form |
| SEC Forms 10-Q / 10-K, full text | Non-accrual detail (absent from XBRL), redemption disclosures, Schedule-of-Investments line items | HTML parsing plus full-text extraction; large-language-model-assisted for a subset (see 2.4) |
| SEC Schedule TO-I / TO-I/A tender-offer filings | Non-traded-vehicle redemption events | Each figure cited to a specific accession |
| Third-party pricing (dividend-adjusted closing prices) | Secondary-market price behaviour only | Total-return basis, verified to strip distributions |

**Key data constraint.** BDC income-statement flow items are reported in 10-Q filings on a year-to-date cumulative basis. Discrete-quarter values are recovered by differencing consecutive year-to-date figures; without this step, PIK intensity and coverage ratios are systematically overstated.

### 2.2 Indicator definitions

Four indicator families are computed. Each is defined here at first use.

**(i) PIK intensity.** The share of investment income received as payment-in-kind — interest a borrower pays by adding to principal rather than in cash. The primary measure isolates *interest* PIK (a borrower substituting principal for a cash coupon, a credit signal) from structural *dividend* PIK on equity-like positions (a business-model feature); combining the two mislabels normal equity holdings as distressed. Reported thresholds: below 8% / 8–12% / 12–15% / above 15%, with the slope of the series weighted above its level.

**(ii) Dual-basis non-accrual.** Non-accrual positions — loans on which the lender has stopped accruing interest — are read on two bases simultaneously: amortized cost and fair value. The divergence between the two (high cost, low fair value) measures impairment depth better than either alone. This item does not appear in XBRL and must be extracted from filing text.

**(iii) P/NAV discount (detrended).** The ratio of share price to the manager's self-reported net asset value. Because reported NAV lags roughly 93 days across all twelve names, and because the discount series is non-stationary, a **detrended z-score** is used: a linear fit to the history, extrapolated one quarter, with the residual standardized. The raw z-score is retained alongside as a second lens; divergence between the two distinguishes a steady re-rating from an abrupt reversal.

**(iv) Cash-basis distribution coverage ratio (CDCR).** Defined as

> **CDCR = (Net Investment Income − PIK income) / Distributions paid.**

A companion **stated coverage ratio (SCR = Net Investment Income / Distributions paid)** reproduces the headline (investor-relations) figure; the difference between the two is the portion of stated coverage attributable to non-cash PIK income. A supplementary **realized-gain-adjusted ratio**, (NII − PIK + net realized gains) / distributions on a trailing-twelve-month basis, distinguishes coverage temporarily supported by realized portfolio gains from a persistent cash shortfall. Reported thresholds: at or above 1.10 / 1.00–1.10 / 0.90–1.00 / below 1.00; a ratio below 1.00 for three or more consecutive quarters is flagged separately.

**Composite stress score.** The four indicators are aggregated into a single 0–100 score (higher = more stressed), re-normalized over the four families actually implemented (marked *provisional, four of eight*; four further families remain placeholders or are run separately). The realized-gain-adjusted ratio and the coverage slope are reported for context and do not enter the composite.

### 2.3 Validation discipline

- **External spot-checks.** Each run independently re-derives three names against source filings; all passed (3 of 3).
- **Reconciliation gate on Schedule-of-Investments extraction.** For borrower-level parsing, the sum of extracted fair values is required to match the XBRL aggregate (Investments Owned at Fair Value) within 2%. Realized deviations: −0.004% (618 line items / 206 borrowers), +0.005% (608 / 277), and +0.007% (203 / 88); zero rejects.
- **Coverage-ratio anchoring.** Single-quarter CDCR values were reconciled to independently computed benchmarks within 0.05%.
- **Trimmed statistics.** Cross-sectional correlations are recomputed with a single outlier removed, to prevent one point from dominating the estimate.

### 2.4 Extraction disclosure and limitations (stated up front)

**Large-language-model-assisted extraction.** For six of the twelve names, non-accrual figures were read from 10-Q full text with large-language-model assistance, raising coverage from five of twelve to eleven of twelve. All model-extracted values are verbatim, traceable to the source text, and were verified against XBRL or manual reads; **no model output enters any scoring logic**, and each such value is marked as a lower-confidence category. One name remains without an aggregate non-accrual disclosure and is left blank rather than interpolated.

**Known limitations, stated before the results, not in an appendix:**

- **Stale NAV.** Reported NAV lags roughly 93 days across all twelve names; price comparisons are against fundamentals up to a quarter old.
- **Non-traded blind spot.** The main arena for wealth-channel redemptions is non-traded vehicles, whereas this framework is built for listed BDCs; the coverage gap is structural.
- **Text-detection false positives.** Boilerplate pro-ration language twice produced false positives; quantitative signals (net flows, caps, fulfillment rates) are treated as primary and text as corroboration only.
- **Coverage-ratio scope.** Return-of-capital tax characterizations (Form 19a) are not parsed; a sub-1.0 CDCR is described only as "cash income did not cover the distribution," with no stronger characterization.
- **Insurance exposure is unobservable.** Precise AI-related credit exposure inside insurance balance sheets is not separately disclosed; this is a material unmeasured risk (Section 4.3).
- **Small samples.** Sector groupings contain three to five names; ordinal color scores are four-level; none of the correlations or event studies carries a significance test. All results are directional.

---

## 3. Findings

This section states the distributions shown by the disclosed data. It does not attribute causes.

### 3.1 Cash-basis distribution coverage: nine of twelve below 1.0

Ordered by cash-basis coverage (CDCR), nine of twelve names fall below 1.0; eight of those have been below 1.0 for three or more consecutive quarters. The stated ratio exceeds the cash-basis ratio in every case where PIK income is present, and the difference equals the share of coverage supplied by non-cash income.

**Table 1. Distribution coverage, twelve listed BDCs, quarter ended 2026-03-31.**

| BDC [ref] | CDCR (cash) | Stated | Gap | RGA-CR (TTM) | Consec. qtrs < 1 | Note |
|---|---|---|---|---|---|---|
| FSK [2] | 0.577 | 0.862 | 0.285 | 0.061 | 6 | annual-basis (lumpy payer) |
| NMFC [12] | 0.648 | 0.983 | 0.335 | 0.392 | 16 | longest sub-1.0 run |
| CGBD [11] | 0.667 | 0.893 | 0.226 | 0.299 | 3 | per-share distribution raised |
| OBDC [3] | 0.704 | 0.874 | 0.170 | 0.701 | 9 | stated also < 1 |
| ARCC [1] | 0.835 | 1.171 | 0.336 | 0.885 | 7 | stated ≥ 1, cash < 1 |
| GBDC [5] | 0.861 | 1.183 | 0.322 | 0.757 | 7 | stated ≥ 1, cash < 1 |
| HTGC [9] | 0.891 | 1.044 | 0.153 | 0.776 | 9 | stated ≥ 1, cash < 1 |
| MAIN [8] | 0.895 | 0.895 | 0.000 | 1.219 | 8 | no PIK adj.; RGA-CR ≥ 1 |
| PSEC [7] | 0.939 | 1.199 | 0.260 | −1.060 | 1 | stated ≥ 1, cash < 1 |
| TSLX [10] | 1.052 | 1.052 | 0.000 | 0.658 | 0 | — |
| BXSL [4] | 1.073 | 1.073 | 0.000 | n/a | 0 | — |
| MFIC [6] | 1.099 | 1.219 | 0.120 | 0.437 | 0 | — |

At the system level, sector distributions are supported in aggregate by non-cash income: four names report a stated ratio at or above 1.0 while their cash-basis ratio is below 1.0 (ARCC, GBDC, HTGC, PSEC), and two names raised their per-share distribution over the sample while their cash-basis ratio remained below 1.0 (CGBD, MAIN). *Figure 1 shows the stated-versus-cash gap for the twelve names.*

**Figure 1. Stated versus cash-basis distribution coverage, twelve listed BDCs (period ended 2026-03-31).**  *(figure rendered in the PDF of record.)*

### 3.2 Stated versus cash-basis coverage: the four largest gaps

Where the headline (stated) ratio is at or above 1.0 but the cash-basis ratio is below it, the difference measures reliance on non-cash income.

**Table 2. Names with stated coverage ≥ 1.0 and cash-basis coverage < 1.0.**

| BDC [ref] | Stated | CDCR (cash) | Gap | Cash shortfall vs. distribution |
|---|---|---|---|---|
| ARCC [1] | 1.171 | 0.835 | 0.336 | 16.5% |
| GBDC [5] | 1.183 | 0.861 | 0.322 | 13.9% |
| PSEC [7] | 1.199 | 0.939 | 0.260 | 6.1% |
| HTGC [9] | 1.044 | 0.891 | 0.153 | 10.9% |

### 3.3 Loss severity: a sixteen-point recovery distribution

From one issuer's Schedule of Investments [7], non-accrual and deeply-marked positions were measured by recovery rate (fair value / amortized cost), keeping realized, non-accrual, and deeply-unrealized categories separate. Sixteen positions have a clean denominator: **median recovery 40.3%**, minimum 1.4%, maximum 102.5% (a technical case), with a left tail below 15% comprising 18.8% of the points (three positions: 1.4%, 2.3%, 11.0%). The full sixteen-point distribution is in Table 3 and *Figure 2*.

A common characterization — "lend 100, recover 15" — is a tail, not a central tendency: the roughly 15% figure is the overall fair-value-to-cost mark on this issuer's aggregate non-accruals, whereas the deeply-impaired left tail sits between 1.4% and 11% and the majority of marked positions recover between 30% and 55%. This curve includes a substantial number of the issuer's control or affiliate investments and should be discounted before extrapolating to pure third-party lenders.

**Figure 2. Recovery-rate distribution, sixteen non-accrual / deeply-marked positions; median 40.3%.**  *(figure rendered in the PDF of record.)*

**Table 3. Recovery rates on non-accrual / deeply-marked positions, one issuer, ascending [7].**

| # | Borrower | Industry | Cost ($k) | Fair value ($k) | Recovery % | Category |
|---|---|---|---|---|---|---|
| 1 | K&N HoldCo | Auto Components | 25,802 | 374 | 1.4 | deeply unrealized |
| 2 | First Brands Group | Auto Components | 70,620 | 1,648 | 2.3 | non-accrual |
| 3 | Credit.com Holdings | Consumer Services | 102,627 | 11,326 | 11.0 | non-accrual |
| 4 | Rising Tide Holdings | Specialty Retail | 34,301 | 7,101 | 20.7 | deeply unrealized |
| 5 | Freedom Marine Solutions | Marine Transport | 47,967 | 11,543 | 24.1 | deeply unrealized |
| 6 | Medical Solutions Holdings | Health Care | 54,443 | 15,267 | 28.0 | deeply unrealized |
| 7 | Pacific World Corp | Personal Care | 356,319 | 114,455 | 32.1 | deeply unrealized |
| 8 | Barracuda Parent | IT Services | 19,675 | 7,300 | 37.1 | deeply unrealized |
| 9 | CP Energy Services | Energy Equip. & Svcs | 340,070 | 147,988 | 43.5 | deeply unrealized |
| 10 | STG Distribution | Air Freight & Logistics | 82,929 | 37,427 | 45.1 | non-accrual |
| 11 | Strategic Chemical Solutions | Commercial Svcs | 21,494 | 9,982 | 46.4 | non-accrual |
| 12 | Victor Technology | Distributors | 12,725 | 6,006 | 47.2 | deeply unrealized |
| 13 | Nationwide Loan Company | Consumer Finance | 60,676 | 31,104 | 51.3 | deeply unrealized |
| 14 | Aventiv Technologies | Telecom Svcs | 135,355 | 78,318 | 57.9 | non-accrual |
| 15 | Credit Central Loan | Consumer Finance | 123,744 | 79,982 | 64.6 | deeply unrealized |
| 16 | United Sporting | Distributors | 8,590 | 8,807 | 102.5 | non-accrual |

One borrower held by two of the twelve issuers carries materially different marks across holders — 0.235 versus 0.579, a 34.4-percentage-point difference — though the two may hold different priority tranches rather than the same instrument.

### 3.4 Non-traded-vehicle redemptions: three cases

Three non-traded BDCs breached their quarterly redemption windows in the most recent period; each is documented in a primary SEC filing.

**Table 4. Non-traded-vehicle redemption events, first-quarter 2026.**

| Vehicle (CIK) | Sponsor | Core figures | Primary filing [ref] |
|---|---|---|---|
| Technology Income Corp (1869453) | Blue Owl | 40.4% of shares tendered vs. 5% cap; 14.38% of tendered shares fulfilled; $9.82/share, ≈ $169M | Schedule TO-I/A, 2026-04-27 [13] |
| Apollo Debt Solutions BDC (1837532) | Apollo | 66.9M shares tendered vs. 30.3M accepted = 45.2% pro-ration; ≈ 2.2× cap; $23.90/share, ≈ $722M | Schedule TO-I/A, 2026-05-06 [14] |
| Capital Corporation II (1655887) | Blue Owl | quarterly repurchases discontinued in favor of a special return-of-capital; $2.50/share ≈ 30% of NAV one quarter; 50%+ of NAV planned for 2026 | Form 10-K, 2026-03-05 [15] |

A fourth vehicle (Oaktree Strategic Credit Fund, CIK 1872371) was reviewed and classified as a false positive: tenders of 6.82% against a 5% base cap were fully fulfilled using a 2-percentage-point overallotment with no cutback, though net outflows accelerated ($191M to $310M quarter on quarter) [16].

### 3.5 Sector composition: redemptions and non-accruals in different sectors

Grouping the twelve names by dominant portfolio sector and scoring each indicator on a four-level ordinal scale (10 / 45 / 72 / 95, higher = more stressed):

**Table 5. Group-mean ordinal stress by dominant sector.**

| Group | n | PIK | Non-accrual | Coverage | Members |
|---|---|---|---|---|---|
| Software-heavy | 5 | 36 | 36 | 85 | ARCC, BXSL, HTGC, CGBD, GBDC |
| Consumer-heavy | 3 | 28 | 62 | 62 | TSLX, GBDC, MFIC |
| Neither | 5 | 34 | 50 | 90 | OBDC, FSK, MAIN, PSEC, NMFC |

The mean non-accrual score is higher for the consumer-heavy group (62) than the software-heavy group (36): measured impairment is deeper on the consumer side, while the software group's non-accruals are comparatively clean. The largest redemption event in Section 3.4 fell on a software-focused vehicle — the sector where tender pressure concentrated does not coincide with the sector where measured impairment is deepest.

Across three issuers whose Schedules of Investments were parsed at borrower level, the non-accrual lists total 39 named borrowers (17 of 206, 16 of 277, and 6 of 88). Four positions are marked at zero fair value. On the two issuers with sector tags, over-concentration (share of non-accruals divided by portfolio share) is highest in Personal Care (20.6% of non-accruals, 3.5×) and Auto Components (8.4%, 4.1×). The third issuer's seventeen non-accrual borrowers span sixteen industry categories — a single-name pattern rather than a sector pattern, and therefore not pooled with the other two.

In several of these positions the sponsor's equity had been written off and control transferred to the lenders — a recurring structural context for the recovery distribution in Section 3.3, rather than a set of isolated events.

---

## 4. Pricing Cross-Section

### 4.1 Method

For each BDC, the composite stress score and its components are compared with the security's total-return price behaviour over the window July 1, 2024 to July 5, 2026. The question is measurement, not recommendation: *how much of what the indicators show is already in the price?*

- **Cross-section.** The Spearman rank correlation between the composite score and trailing three-month total return is **−0.40** across all twelve names. Removing a single outlier (one name with a high stress score and a positive three-month return) raises the trimmed correlation to **−0.63**. The interpretation is that higher measured stress is associated with lower trailing three-month return, and that one "coldest-yet-rising" point dilutes the estimate. *Figure 3.*
- **Trajectory.** The detrended P/NAV z-score correlates only +0.15 with one-month return: abrupt trend reversals (two names at −3.48 and −3.32 standard deviations) are not yet reflected in short-horizon prices.
- **Sector.** The average pairwise correlation of daily returns across the twelve names is 0.62 over the last ~63 days versus 0.71 over the prior ~252 — the group is not being sold as a single block; names are differentiating on their own fundamentals.

**Figure 3. Composite stress score versus trailing three-month total return (trimmed Spearman −0.63, excluding one outlier).**  *(figure rendered in the PDF of record.)*

| BDC | Composite score | 3-month return (%) |
|---|---|---|
| FSK | 78 | +7.3 |
| MAIN | 61 | +2.2 |
| CGBD | 56 | +3.6 |
| NMFC | 56 | -4.0 |
| OBDC | 54 | +3.4 |
| MFIC | 52 | -8.5 |
| GBDC | 50 | +6.6 |
| PSEC | 50 | -10.4 |
| HTGC | 43 | +13.0 |
| BXSL | 42 | +5.2 |
| ARCC | 40 | +8.3 |
| TSLX | 34 | -2.1 |

The twelve names are then grouped by the **direction of the gap between the markdown implied by price and the deterioration shown by the disclosed data**. Grouping uses the composite score; price uses three-month total return and the 52-week percentile.

### 4.2 Group 1 — price-implied markdown below disclosed deterioration (seven names)

Names whose indicators read stressed while price has not been penalized over three months. Data are stated without a qualitative conclusion on any individual security.

- **MAIN [8]:** composite 61; CDCR 0.895 with negligible PIK, so stated equals cash; three-month return +2.2%, 52-week percentile 20%; detrended z −3.32. Per-share distribution raised from 1.065 to 1.08 over the sample; price near 1.55× NAV; realized-gain-adjusted ratio 1.219 (the only name where trailing realized gains lift the ratio above 1.0).
- **CGBD [11]:** composite 56; CDCR 0.667, stated 0.893, coverage slope −0.115 per quarter (steepest decline of the twelve); three-month return +3.6%, 52-week percentile 37%.
- **ARCC [1]:** composite 40; CDCR 0.835, stated 1.171 (gap 0.336, the largest); three-month return +8.3%, 52-week percentile 42%.
- **GBDC [5]:** composite 50; CDCR 0.861, stated 1.183 (gap 0.322); three-month return +6.6%, 52-week percentile 64% (shallowest discount of the twelve); the only name with dual software and consumer concentration.
- **HTGC [9]:** composite 43; CDCR 0.891, stated 1.044; three-month return +13.0% (highest of the twelve), 52-week percentile 56%; trailing realized losses (−$40M) leave the realized-gain-adjusted ratio at 0.776.
- **OBDC [3]:** composite 54; CDCR 0.704 (stated 0.874, also < 1); three-month return +3.4%, 52-week percentile 20%. Here the movement appears at the platform level rather than in the BDC (Section 5.1).
- **BXSL [4]:** composite 42; CDCR 1.073 (cash coverage healthy); non-accruals rose from 0.6% to 4.7%; five-day post-earnings excess return +2.0%; three-month return +5.2%.

### 4.3 Group 2 — price and indicators aligned, at distressed valuations (three names)

- **FSK [2]:** composite 78 (highest); CDCR 0.577, realized-gain-adjusted 0.061, PIK 12.5%; year-to-date −23.8%, 52-week drawdown −44.7%, 52-week percentile 12%. The lone anomaly is a +7.3% three-month bounce — the outlier removed from the trimmed cross-section.
- **PSEC [7]:** composite 50; CDCR 0.939, realized-gain-adjusted −1.060 (trailing realized losses); three-month return −10.4%, five-day post-earnings excess −17.9% (the deepest), 52-week percentile 19%; detrended z −0.94 (a steady re-rating rather than an abrupt move); market-implied markdown ≈ −37%.
- **NMFC [12]:** composite 56; CDCR 0.648, below 1.0 for 16 consecutive quarters (the longest); three-month return −4.0%, year-to-date −16.5%, 52-week percentile 10% (lowest of the twelve); detrended z −2.66. Caveat: the only name with a blank non-accrual field.

### 4.4 Group 3 — price decline leads the indicators (two names)

Names where the price decline precedes, or exceeds, the deterioration shown by the indicators. Two competing readings are stated side by side; no single determination is made.

- **TSLX [10]:** composite 34 (low); CDCR 1.052 (cash coverage healthy); detrended z −3.48 (the most extreme trend reversal of the twelve); three-month return −2.1%, year-to-date −15.9%, 52-week percentile 16%. Either the price reflects something not yet in the indicators (consumer concentration 20.4%), or the decline exceeds what the indicators support.
- **MFIC [6]:** composite 52; non-accruals marked stressed (16 named borrowers, consumer concentration 23.3%), but cash coverage 1.10; three-month return −8.5% (among the weakest), five-day post-earnings −3.4%. Either the visible non-accrual stress is already priced, or the decline is large relative to a neutral composite.

### 4.5 Falsifiable predictions

Unlike sell-side commentary, each classification carries its own refutation switch, testable when the quarter-ended-June-30 10-Q filings arrive (expected early-to-mid August 2026). The complete list is in Section 6; each entry states the classification and the specific disclosure that would confirm or refute it.

---

## 5. Upstream and Transmission

### 5.1 General-partner-level price behaviour

Ten listed private-capital platforms (the general partners, or GPs, that manage these and other credit vehicles) all show negative three-month excess returns versus the S&P 500: −31.1%, −22.9%, −11.1%, −9.4%, −8.8%, −7.7%, −6.2%, −5.9%, −5.6%, −2.4%. Pairing a GP's twelve-month return with that of its listed BDC (normalized to a common start) yields the following.

**Table 6. GP-versus-BDC twelve-month total return, five pairs.**

| Pair | GP 12M | BDC 12M | Difference (GP − BDC) | Reading |
|---|---|---|---|---|
| Blue Owl / OBDC | −49.6% | −15.1% | −34.5 pp | GP fell far more |
| Ares / ARCC | −30.6% | −6.3% | −24.3 pp | GP fell more |
| Apollo / MFIC | −14.9% | −9.5% | −5.4 pp | roughly aligned |
| Blackstone / BXSL | −16.7% | −12.8% | −3.9 pp | roughly aligned |
| KKR / FSK | −28.7% | −40.9% | +12.2 pp | the only positive gap |

The largest gap (Blue Owl / OBDC, −34.5 pp) is consistent with the three redemption filings in Section 3.4 (two of which involve Blue Owl vehicles) and with the platform's own −49.6% twelve-month return: the pressure appears at the platform level rather than in the listed BDC. The one reversed pair (KKR / FSK, +12.2 pp) is the exception — the GP's price remains elevated while the BDC it manages carries the highest composite stress score of the twelve.

### 5.2 AI-infrastructure credit pipeline (factual statement)

A structure in which computing hardware collateralizes credit that is then placed with insurance and private-credit balance sheets has appeared in at least four large financings, stated here as fact with citations:

**Table 7. Selected AI-infrastructure financings, 2025–2026.**

| Structure | Size | Mechanism | Rating | Distribution |
|---|---|---|---|---|
| Broadcom "XPV" (Apollo/Blackstone), 2026-06 [22][23] | ≈ $35B initial (>20GW compute to 2028) | SPV purchases custom accelerators leased to a model developer; hardware vendor residual backstop | investment grade | Apollo-led private credit |
| CoreWeave facility, 2026-03 [24][25] | ≈ $8.5B | GPU-collateralized; a hyperscaler take-or-pay (≥ $19B) supports cash flow | first investment-grade GPU-backed (Moody's A3) | Blackstone credit/insurance anchor |
| Meta "Hyperion" JV (Blue Owl), 2025-10 [26][27] | ≈ $27B A+ debt | SPV; Blue Owl ≈ 80% / hyperscaler ≈ 20% | A+ | PIMCO ≈ $18B, BlackRock > $3B |
| xAI "Colossus 2," 2026-01 [28][29] | ≈ $18B hardware (within a $20B Series E) | GPU-collateralized SPV; chip-vendor strategic investment up to $2B | — | — |

Context: the Bank for International Settlements estimates AI-related private-credit stock above $200 billion, with a 2030 projection of $300–600 billion [21]. In the sector-concentration tables of the twelve listed BDCs, none breaks out an AI-infrastructure, data-center, or semiconductor bucket — AI exposure is embedded within a broader "Software & Services" category and cannot be isolated, while the explicit hardware-collateralized credit sits one layer up, on GP platforms and insurance vehicles. The precise AI-related exposure inside insurance balance sheets is not separately disclosed and is the central unmeasured risk here. A demand-side counterpoint appeared on July 2, 2026, when one platform that co-leads AI-infrastructure credit terminated its own ≈ 2,100-acre Virginia data-center project [30].

### 5.3 Supervisory developments

- A rating agency (April 2026) reported a record U.S. private-credit default rate of 6.0% [17]; a separate private-credit default index stood at 2.73% for the first quarter [18].
- Industry estimates put life-insurer private-credit growth above 20% in 2025, with private-equity-affiliated insurance exposure above 15%; a rating agency has flagged the associated concentration and liquidity risk [19].
- On May 7, 2026, the U.S. Treasury Secretary convened state insurance regulators on private credit and offshore reserve transparency [20].

---

## 6. Falsifiable Predictions

Each entry corresponds to one issuer's quarter-ended-June-30 10-Q (expected August 2026) and states the disclosure that would refute the classification. The wording is deliberately neutral: these are tests of the measurement framework, stated as expected disclosure figures, not statements about any security's future market behaviour.

**Table 8. Twelve falsifiable predictions.**

| # | BDC | Classification | Disclosure in August that would refute it |
|---|---|---|---|
| 1 | FSK [2] | Group 2 (priced) | PIK falls from 12.5% and CDCR recovers from 0.58 → reclassify as over-reflected |
| 2 | MFIC [6] | Group 3 (two-sided) | non-accrual list widens further → reclassify as fully priced |
| 3 | PSEC [7] | Group 2 (priced) | realized-gain-adjusted ratio returns above 0 and NAV is not marked down → weakened |
| 4 | CGBD [11] | Group 1 (under-reflected) | coverage slope turns positive and sector concentration does not transmit → refuted |
| 5 | BXSL [4] | Group 1 (under-reflected) | non-accruals fall back from 4.7% (one-off) → refuted |
| 6 | MAIN [8] | Group 1 (under-reflected) | NAV not marked down and affiliate positions not re-marked → refuted |
| 7 | OBDC [3] | Group 1 (platform-level) | CDCR improves from 0.70 and the affiliated vehicle does not gate again → weakened |
| 8 | NMFC [12] | Group 2 (priced) | detrended z reverses and the blank non-accrual field resolves clean → weakened |
| 9 | GBDC [5] | Group 1 (under-reflected) | dual sector concentration does not bleed first and the stated-cash gap does not widen → weakened |
| 10 | TSLX [10] | Group 3 (two-sided) | the −3.48 trend reversal is not confirmed by a NAV markdown → reclassify as oversold |
| 11 | HTGC [9] | Group 1 (under-reflected) | trailing realized losses do not deepen and coverage does not confirm below 1.0 → weakened |
| 12 | ARCC [1] | Group 1 (under-reflected) | structural PIK dividend continues to support coverage (CDCR stable at 0.83) → reclassify as steady-state |

The August filings constitute the first formal scorecard of whether the discount indicator leads price.

---

## 7. Conclusion

Measured against their own filings, the twelve listed BDCs present a consistent structural picture as of the quarter ended March 31, 2026. On a cash basis, a majority distribute more than their non-PIK income covers, and the gap is widest where the headline ratio looks healthiest. Measured impairment is deeper in consumer-facing portfolios than in the software portfolios where redemption pressure concentrated. A recovery distribution built from one issuer's disclosed marks has a median near 40% with a thin but real sub-15% tail. Three non-traded vehicles have already breached their redemption windows. And across the group, the market has priced much of what the indicators show — a trimmed rank correlation of −0.63 — but not the trajectory reversals, and not uniformly across names.

These are structural observations from public disclosures, offered for discussion. They contain no recommendation. Whether the discount indicators lead or lag price is itself a falsifiable question, and the August quarter-ended-June-30 filings will answer twelve specific versions of it.

---

## Disclosures

- This article is independent research for educational and discussion purposes only and does not constitute investment advice.
- As of the publication date, the author holds no positions in any securities mentioned.
- All data are derived from public SEC filings and cited public sources; methodology and limitations are described in Section 2.

---

## References

[1] Ares Capital Corporation. *Form 10-Q* (period ended 2026-03-31). Filed 2026-04-28. CIK 1287750, Accession No. 0001628280-26-027688. https://www.sec.gov/Archives/edgar/data/1287750/000162828026027688/

[2] FS KKR Capital Corp. *Form 10-Q* (period ended 2026-03-31). Filed 2026-05-11. CIK 1422183, Accession No. 0001628280-26-033118. https://www.sec.gov/Archives/edgar/data/1422183/000162828026033118/

[3] Blue Owl Capital Corporation. *Form 10-Q* (period ended 2026-03-31). Filed 2026-05-06. CIK 1655888, Accession No. 0001655888-26-000033. https://www.sec.gov/Archives/edgar/data/1655888/000165588826000033/

[4] Blackstone Secured Lending Fund. *Form 10-Q* (period ended 2026-03-31). Filed 2026-05-07. CIK 1736035, Accession No. 0001736035-26-000010. https://www.sec.gov/Archives/edgar/data/1736035/000173603526000010/

[5] Golub Capital BDC, Inc.. *Form 10-Q* (period ended 2026-03-31). Filed 2026-05-04. CIK 1476765, Accession No. 0001476765-26-000033. https://www.sec.gov/Archives/edgar/data/1476765/000147676526000033/

[6] MidCap Financial Investment Corporation. *Form 10-Q* (period ended 2026-03-31). Filed 2026-05-06. CIK 1278752, Accession No. 0001193125-26-208941. https://www.sec.gov/Archives/edgar/data/1278752/000119312526208941/

[7] Prospect Capital Corporation. *Form 10-Q* (period ended 2026-03-31). Filed 2026-05-07. CIK 1287032, Accession No. 0001287032-26-000164. https://www.sec.gov/Archives/edgar/data/1287032/000128703226000164/

[8] Main Street Capital Corporation. *Form 10-Q* (period ended 2026-03-31). Filed 2026-05-08. CIK 1396440, Accession No. 0001396440-26-000073. https://www.sec.gov/Archives/edgar/data/1396440/000139644026000073/

[9] Hercules Capital, Inc.. *Form 10-Q* (period ended 2026-03-31). Filed 2026-05-05. CIK 1280784, Accession No. 0001280784-26-000027. https://www.sec.gov/Archives/edgar/data/1280784/000128078426000027/

[10] Sixth Street Specialty Lending, Inc.. *Form 10-Q* (period ended 2026-03-31). Filed 2026-05-05. CIK 1508655, Accession No. 0001193125-26-206313. https://www.sec.gov/Archives/edgar/data/1508655/000119312526206313/

[11] Carlyle Secured Lending, Inc.. *Form 10-Q* (period ended 2026-03-31). Filed 2026-05-11. CIK 1544206, Accession No. 0001544206-26-000033. https://www.sec.gov/Archives/edgar/data/1544206/000154420626000033/

[12] New Mountain Finance Corporation. *Form 10-Q* (period ended 2026-03-31). Filed 2026-05-04. CIK 1496099, Accession No. 0001496099-26-000016. https://www.sec.gov/Archives/edgar/data/1496099/000149609926000016/

[13] Blue Owl Technology Income Corp.. *Schedule TO-I/A (Amendment No. 2)* (period ended —). Filed 2026-04-27. CIK 1869453, Accession No. 0001628280-26-027573. https://www.sec.gov/Archives/edgar/data/1869453/000162828026027573/

[14] Apollo Debt Solutions BDC. *Schedule TO-I/A* (period ended —). Filed 2026-05-06. CIK 1837532, Accession No. 0001193125-26-208953. https://www.sec.gov/Archives/edgar/data/1837532/000119312526208953/

[15] Blue Owl Capital Corp II. *Form 10-K* (period ended 2025-12-31). Filed 2026-03-05. CIK 1655887, Accession No. 0001655887-26-000010. https://www.sec.gov/Archives/edgar/data/1655887/000165588726000010/

[16] Oaktree Strategic Credit Fund. *Form 10-Q* (period ended 2026-03-31). Filed 2026-05-14. CIK 1872371, Accession No. 0001872371-26-000009. https://www.sec.gov/Archives/edgar/data/1872371/000187237126000009/

[17] Reuters (via TradingView). "Fitch Ratings' U.S. Private Credit Default Rate Hits a High of 6.0% in April 2026." May 2026. https://www.tradingview.com/news/reuters.com,2026:newsml_FWN41V0W8:0-fitch-ratings-u-s-private-credit-default-rate-hits-a-high-of-6-0-in-april-2026/

[18] Proskauer Rose LLP. "Private Credit Default Index Reveals a Rate of 2.73% for Q1 2026." 2026. https://www.proskauer.com/report/proskauers-private-credit-default-index-reveals-rate-of-273-for-q1-2026

[19] Moody's Ratings. "Private Credit Reshapes US Life Insurance Industry." 2026. https://www.moodys.com/web/en/us/insights/data-stories/private-credit-transforms-life-insurance-industry.html

[20] U.S. Department of the Treasury. "Treasury Hosts Convening with State Insurance Commissioners on Private Credit and the Insurance Sector." Press release SB0493, May 2026. https://home.treasury.gov/news/press-releases/sb0493

[21] Bank for International Settlements. "AI and private credit" (BIS Bulletin No. 120). June 2026. https://www.bis.org/publ/bisbull120.pdf

[22] Apollo Global Management. "Apollo Leads $35 Billion Capital Solution for Broadcom AI XPV Platform in Partnership with Blackstone and Leading Global Banks." June 9, 2026. https://www.apollo.com/insights-news/pressreleases/2026/06/apollo-leads-35-billion-capital-solution-for-broadcom-ai-xpv-platform-in-partnership-with-blackstone-and-leading-global-banks-3308896

[23] The Globe and Mail (The Motley Fool). "Apollo and Blackstone Just Closed a $35 Billion Private Credit Deal to Finance Compute Expansion." 2026. https://www.theglobeandmail.com/investing/markets/stocks/BX/pressreleases/2508047/

[24] CoreWeave, Inc. (Business Wire). "CoreWeave Closes Landmark $8.5 Billion Financing Facility, Achieving First Investment-Grade Rated GPU-backed Financing." March 30, 2026. https://www.businesswire.com/news/home/20260330529766/en/

[25] Moody's Ratings. "Moody's Ratings assigns A3 to CoreWeave GPU-backed financing." Ratings news 462400, 2026. https://ratings.moodys.com/ratings-news/462400

[26] DataCenterDynamics. "Meta forms $27bn joint venture with Blue Owl to fund gigawatt-scale AI data center campus in Louisiana." 2025. https://www.datacenterdynamics.com/en/news/meta-forms-27-billion-joint-venture-with-blue-owl-to-fund-gigawatt-scale-ai-data-center-campus-in-louisiana/

[27] Private Equity Insights. "PIMCO books $2bn gain on $27bn Meta data centre debt as AI financing boom accelerates." 2026. https://pe-insights.com/pimco-books-2bn-gain-on-27bn-meta-data-centre-debt-as-ai-financing-boom-accelerates/

[28] CNBC. "Elon Musk's xAI raises $20 billion from investors including Nvidia, Cisco, Fidelity." January 6, 2026. https://www.cnbc.com/2026/01/06/elon-musk-xai-raises-20-billion-from-nvidia-cisco-investors.html

[29] Introl. "xAI Colossus 2 Hits 2 GW: 555,000 GPUs, $18B, Largest AI Site." 2026. https://introl.com/blog/xai-colossus-2-gigawatt-expansion-555k-gpus-january-2026

[30] Bloomberg. "Blackstone's QTS Abandons Massive Data Center in Virginia." July 2, 2026. https://www.bloomberg.com/news/articles/2026-07-02/blackstone-s-qts-abandons-massive-data-center-in-virginia

[31] U.S. Securities and Exchange Commission. EDGAR and XBRL company-facts data. https://www.sec.gov/edgar ; https://data.sec.gov

[32] Investment Company Act of 1940, 15 U.S.C. § 80a; business development company provisions (§§ 2(a)(48), 54–65).
