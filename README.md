# From Clicks to Conversions: Behavioral Segmentation & Funnel Analysis on 20M+ E-commerce Events

Analyzed five months of e-commerce clickstream data to find where customers drop off, why, and what to do about it — broken down by customer type.

---

## The Problem

77% of users who add something to cart never complete the purchase. But not all of them drop off for the same reason. A user who browses 15 products and never carts anything has a different problem than someone who fills their cart and walks away. Treating them the same wastes marketing budget.

This project segments customers by behavior, identifies the specific drop-off pattern for each segment, and maps each one to a targeted re-engagement approach.

---

## Dataset

- **Source:** [eCommerce Events History in Cosmetics Shop — Kaggle](https://www.kaggle.com/datasets/mkechinov/ecommerce-events-history-in-cosmetics-shop)
- **Period:** October 2019 – February 2020
- **Raw events:** 20.7M rows → 19.2M after cleaning
- **Users analyzed:** 1,583,380
- **Event types:** view, cart, remove_from_cart, purchase

---

## Approach

**Cleaning** — removed nulls, duplicates, bots (500+ sessions in 5 months), and price outliers using a p1–p99 fence.

**Feature engineering** — aggregated each user into RFM features (recency, frequency, monetary), behavioral ratios (conversion rate, cart abandonment rate, view-to-cart rate), session duration, and price sensitivity (ratio of browsed price to purchased price). VIF analysis was run to remove multicollinear features before clustering.

**Funnel analysis** — corrected to three stages only: View → Cart → Purchase. `remove_from_cart` is a reversal event and was excluded from the funnel.

**Clustering** — used elbow method and silhouette scoring across k=2 to k=9 to select k=5. MiniBatchKMeans used for efficiency on 1.5M users. Cluster names assigned from centroid values, not assumed in advance.

---

## Funnel Results

| Stage | Count | Drop-off |
|---|---|---|
| View Product | 9,418,993 | — |
| Add to Cart | 5,544,661 | 41.1% |
| Purchase | 1,273,048 | **77.0%** |

Overall view-to-purchase conversion: **13.52%**

---

## The 5 Segments

| Segment | Users | Avg Spend | Cart→Purchase | Key Characteristic |
|---|---|---|---|---|
| Casual Browsers | 711,459 (44.9%) | $35.92 | 4.0% | Active but disengaged |
| Window Shoppers | 60,699 (3.8%) | $67.22 | 1.4% | Carts freely, price sensitive |
| High-Value Actives | 93,671 (5.9%) | $543.49 | 21.8% | Highest spenders, selective |
| Lapsed Inactives | 668,531 (42.2%) | $31.38 | 2.0% | One-visit churn |
| Convertors | 49,020 (3.1%) | $174.52 | 69.1% | Best buyers |

---

## Re-engagement Strategies

| Segment | Drop-off Reason | Strategy |
|---|---|---|
| Casual Browsers | Low view-to-cart (15.6%) — discovery friction | Personalised recommendations by browsed category |
| Window Shoppers | 98.5% cart drop-off — price friction (price ratio = 0.20) | Price drop alerts within 24hrs of cart event |
| High-Value Actives | 78.2% cart drop-off despite 42-min sessions — selective | Loyalty reward trigger on cart completion |
| Lapsed Inactives | 114-day avg recency — classic churn | Win-back sequence with returning customer discount |
| Convertors | Best segment — risk is frequency decay | Upsell / cross-sell + VIP early access |

---

## Projected Impact

Projections are based on segment size multiplied by a conservative campaign uplift rate, applied to the average order value ($4.77).

| Segment | Uplift Assumed | Additional Conversions | Projected Revenue |
|---|---|---|---|
| Casual Browsers | 5% | 35,572 | $169,558 |
| Window Shoppers | 8% | 4,855 | $23,142 |
| High-Value Actives | 9% | 8,430 | $40,182 |
| Lapsed Inactives | 3% | 20,055 | $95,594 |
| Convertors | 10% | 4,902 | $23,366 |
| **Total** | — | **73,814** | **$351,842** |

**Projected conversion lift: ~6.5%** over baseline (1,133,072 purchases)

---

## Tech Stack

Python, Pandas, NumPy, Scikit-learn, Statsmodels, Matplotlib, Seaborn, Plotly

---

## Limitations

- AOV is low ($4.77) because this is a budget cosmetics retailer — revenue projections are dataset-specific
- Window Shoppers and Convertors have more cart events than view events, a known data collection gap in this dataset where users can cart via search without triggering a view event — handled by using total events as denominator for these two segments
- Projected uplift rates are conservative estimates — no A/B test was run
