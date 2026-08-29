# Metrics Plan: softaura.ng

**Purpose:** define what to track on the softaura.ng storefront and what decision each metric should actually inform. A metric that doesn't change a decision isn't worth the dashboard space.

---

## Funnel metrics

| Metric | What it tells us | Decision it informs |
|---|---|---|
| Site visitors (by source) | Where traffic is actually coming from | Where to spend limited marketing time/money — e.g., if Instagram drives 80% of traffic, double down there before trying a new channel |
| Product page views per visitor | Whether people are browsing or bouncing immediately | Low browsing depth → hero/landing experience isn't earning a second look; may need to fix messaging or first-impression design before touching anything else |
| Add-to-cart rate | % of visitors who add at least one item | Low rate with decent browsing → pricing, product photos, or product descriptions aren't converting interest into intent |
| Cart abandonment rate | % who add to cart but don't complete checkout | High abandonment → checkout friction (too many form fields, unclear shipping cost, distrust of payment) — usually the highest-leverage fix on the whole funnel |
| Checkout completion rate | % who start checkout and finish it | Distinguishes "people don't want to buy" from "people wanted to buy but something broke/annoyed them" |

## Revenue metrics

| Metric | What it tells us | Decision it informs |
|---|---|---|
| Average order value (AOV) | How much a typical order is worth | Whether bundling ("pair with...") or a free-shipping threshold above current AOV could lift revenue per order |
| Repeat purchase rate | % of customers who buy more than once | Low repeat rate → treat this as a one-time-gift product, not a habit product; changes what kind of marketing and loyalty investment makes sense |
| Revenue by product | Which of the 8 designs actually sell | Which designs to restock first, which to retire or discount, which to expand into new colorways |

## Operational metrics

| Metric | What it tells us | Decision it informs |
|---|---|---|
| Time from order to delivery | Real fulfillment speed | Whether delivery promises on the site match reality — mismatch here quietly kills repeat purchases and reviews |
| Payment failure rate | % of Paystack attempts that fail vs. succeed | High failure rate → possible integration bug or too narrow a set of accepted payment methods |

## What I'd deliberately *not* track yet

- **Time-on-page / scroll depth heatmaps** — interesting but low-decision-value at this stage; useful later once there's a specific page underperforming and worth diagnosing in detail.
- **Cohort-by-acquisition-channel LTV** — the store doesn't have enough order volume yet for cohort analysis to be statistically meaningful. Worth revisiting once monthly orders are consistently in the hundreds.

## Instrumentation plan (lightweight, matches the store's current size)

- **Plausible or Google Analytics** for visitor/funnel-level metrics — Plausible is lighter-weight and more privacy-respecting for a small store, GA is free and has a bigger ecosystem of guides.
- **Paystack dashboard** already provides payment success/failure data natively — no extra instrumentation needed there.
- **A simple order log (spreadsheet is fine at this scale)** for product-level and delivery-time tracking until order volume justifies a proper admin dashboard.

The core discipline: add a new metric only when there's a specific decision it would change. Otherwise it's just noise competing for attention with the handful of numbers that actually matter at this stage.
