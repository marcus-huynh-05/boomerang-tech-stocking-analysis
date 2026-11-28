# Boomerang Tech: Choosing the First Stock Segment for a National Online Launch

**Python · pandas · NumPy · Matplotlib · seaborn · Jupyter**

> **Academic context:** This is an individual assessment for **MIS140 Introduction to Machine Learning for Business** at **Deakin University** (Assessment 1, Trimester 2 2026, worth 30% of the unit). It received **83/100 (High Distinction)**.
> Boomerang Tech is the unit's case-study client. The dataset is a 3,500-row extract of national marketplace listings supplied for the assessment. I worked on it as I would for a real client engagement: frame the decision, check whether the data can be trusted, then give management one recommendation they can act on.

---

## Executive summary

Boomerang Tech buys, refurbishes and resells second-hand smartphones. It is moving from two Melbourne stores to a national online store. Its working capital is limited, so it cannot stock every device type at launch.

**Recommendation: launch with Apple Mid-range phones.**

| | Apple Mid-range | Apple Flagship |
|---|---|---|
| Listings (market availability) | **443 (13.9%)** | 474 (14.9%) |
| Median advertised price | **$590** | $1,152 |
| Units a $50k stock budget can buy* | **~85** | ~43 |

\*Illustrative only. It uses the median asking price as a proxy for unit cost.

Apple Mid-range has **93% of the market availability of Apple Flagship at 49% lower capital per unit**. For the same budget, Boomerang gets roughly **twice the inventory depth** while staying in the market's largest brand.

---

## 1. Business problem

I framed the problem with the Business Analysis Core Concept Model (BACCM) before touching the data.

| BACCM element | Boomerang Tech |
|---|---|
| **Need** | Decide which device segment to stock first, balancing availability, price and limited working capital |
| **Change** | Move from two physical stores to a national online store |
| **Stakeholders** | Management, who decide what to stock; customers, who buy refurbished phones |
| **Context** | The Australian second-hand phone market, where device specs and asking prices vary widely |
| **Solution** | Analyse national marketplace listings to find a defensible launch segment |
| **Value** | Put scarce capital into a segment backed by market evidence instead of stocking broadly |

**Decision question:** *Which device segment should Boomerang stock first for its national launch?*

---

## 2. Data quality: can management trust the numbers?

The raw extract had **3,500 listings × 11 variables** (brand, model tier, release year, storage, battery health, condition, colour, seller type, state, price).

Before cleaning, the data was not decision-grade. **The mean price was $17,624 against a median of $349**, because placeholder values distorted every price statistic.

| Issue | Rows | Action | Rationale |
|---|---|---|---|
| Missing `battery_health_pct` / `condition` | 241 | Dropped | Key quality attributes for a refurbished device; no reliable basis to impute them |
| Inconsistent brand casing (`apple` vs `Apple`) | All | Standardised | 14 brand labels collapsed to the 7 real brands; stops one brand being split in two |
| Impossible release years (1919–1923) | 4 | Dropped | Smartphones did not exist then; the true year can't be recovered |
| Battery health of 840–1,000% | 10 | **Corrected** (÷10) | A systematic extra-digit entry error. Correcting keeps the rows; dropping would lose them |
| Duplicate `listing_id` | 23 | Dropped | Prevents double-counting the same advert |
| Price = $0 | 45 | Dropped | Not a real asking price |
| Price = $9,999,999 | 6 | Dropped | A repeated sentinel value, not a real price |

**Result:**
- **3,181 reliable listings kept (90.9%)**; 319 removed (9.1%).
- **Mean price went from $17,624 to $486**, and the price standard deviation fell **~950×** (≈$414k to $435).
- 10 records were repaired rather than discarded.

**Caveat for management:** these are *asking* prices on listings. They describe supply, not completed sales or demand.

---

## 3. Findings

### 3.1 What a typical listing looks like
- **Median price $349**, mean $486. A long right tail of premium devices pulls the mean up, so the median is the better benchmark.
- The middle 50% of listings sit between **$139 and $699**.
- The typical device was **released in 2024** (median age ~2 years), has **92% battery health** and **128 GB** storage (1,385 listings), and is in **Good** condition (43.9%).
- **Apple is 29.6% of listings** and **Mid-range is the largest tier (43.3%)**. The market is concentrated in recent, mainstream devices.

### 3.2 The three factors that move price most

| Driver | Evidence (median price) | Spread | Stocking implication |
|---|---|---|---|
| **Model tier** | Budget $80 → Mid-range $320 → Flagship $790 | ~10× | Moving up a tier sharply increases the capital needed per unit |
| **Brand** | Nokia $50 · Samsung $399 · Apple $795 | ~16× | Phones with similar specs are not priced equally; brand carries value |
| **Storage** | 64 GB $140 → 128 GB $319 → 256 GB $627 → 512 GB $904 | ~6.5× | More storage raises resale value but locks up more capital |

Age (r = −0.38) and battery health (r = +0.33) show only moderate linear relationships. Condition barely moves the median (Fair $342 vs Excellent $375).

### 3.3 Which segment best balances availability and capital?
I built a **brand × tier matrix of 20 segments** and compared each segment's listing volume with its median price.

![Availability vs median price of leading segments](figures/segment_availability_vs_price.png)

- **Apple Flagship** has the most listings (474, 14.9%) but the highest median price ($1,152).
- **Apple Mid-range** has almost the same availability (443, 13.9%) at about half the price ($590). Its IQR is $468–$740, its median battery health is 92%, and it is mostly 2024 models.
- **Samsung Mid-range** is cheaper ($350) but has much thinner supply (255, 8.0%).

---

## 4. Recommendation and next steps

1. **Stock Apple Mid-range first.** It is the most capital-efficient way into the largest brand segment: **~49% lower median price than Apple Flagship while keeping 93% of its availability**. This matches Apple's strong position in the Australian device market (ACCC, 2023).
2. **Run a small pilot before scaling.** Listings measure supply, not demand. Track sell-through rate, days-to-sell, purchase cost and gross margin on a pilot batch.
3. **Scale on evidence.** If the pilot confirms the margins, expand Apple Mid-range depth, then test Samsung Mid-range as a lower-cost second segment.

---

## 5. Limitations
- Asking prices are not transaction prices. There is no demand, sell-through or margin data.
- Dropping missing values (6.9% of rows) could bias results if those values were not missing at random.
- This is one point-in-time snapshot, so seasonality and price trends aren't captured.
- The analysis is descriptive (EDA). A natural extension is a regression model to estimate each factor's independent effect on price.

---

## Repository structure
```
├── notebooks/
│   └── boomerang_analysis.ipynb   # Cleaning, EDA and segment analysis
├── report/
│   └── business_report.pdf        # Report written for non-technical management
├── figures/                       # Exported charts used in this README
└── README.md
```
*The dataset is coursework material supplied by Deakin University and is not redistributed here.*

## Skills demonstrated
- **Business framing:** BACCM, turning a business decision into analytical questions
- **Data cleaning:** detecting missing, impossible, duplicate and sentinel values, and justifying each treatment against the business question
- **EDA:** univariate distributions, bivariate price drivers, segment-level aggregation with pandas `groupby`
- **Communication:** a recommendation for non-technical retail managers, with caveats and next steps

## References
- ACCC. (2023). *Digital platform services inquiry – September 2023 interim report.* Australian Competition and Consumer Commission.
- 6Wresearch. (2026). *Australia refurbished and used mobile phones market overview.*
