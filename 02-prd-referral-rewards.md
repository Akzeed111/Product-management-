# PRD: Referral Rewards for softaura.ng

**Status:** Draft · **Author:** [Your name] · **Product:** softaura.ng (earrings e-commerce)

---

## Problem statement

softaura.ng currently has no built-in way to turn a happy customer into a source of new customers. Word-of-mouth is likely already happening informally (customers sharing pieces on Instagram, telling friends), but there's no structured incentive or tracking for it, and no way to measure how much of it is happening.

For a small, single-founder brand with no ad budget, referral-driven growth is usually cheaper and higher-trust than paid acquisition — a recommendation from a friend converts better than an ad, especially for a fashion product bought partly on social proof.

## Goals

- Give existing customers a simple, low-friction reason to share softaura with friends.
- Make referred purchases trackable, so we know the channel is actually working before investing further in it.
- Keep the discount small enough that it doesn't erode margin on a product already priced at ₦4,000–5,000.

## Non-goals (explicitly out of scope for v1)

- No multi-tier referral chains (i.e., no "earn from your referral's referrals"). Adds complexity without clear payoff at this scale.
- No cash payouts — rewards are store credit or a discount code only, to avoid the fraud/payout complexity of real money changing hands.
- No influencer/affiliate program with custom terms per person — this is a flat, same-for-everyone mechanic.

## Proposed solution

Every customer gets a unique referral code (auto-generated at checkout, e.g. from their name + order ID) they can share. When a new customer uses that code at checkout:
- The new customer gets 10% off their first order.
- The referring customer gets a ₦500 credit toward their next order, applied automatically once the referred order is marked delivered (not at time of purchase, to reduce fraud from cancelled/returned orders).

## User stories

- *As a first-time visitor* who received a friend's code, I want to enter it at checkout and see the discount applied immediately, so I trust it actually worked.
- *As an existing customer*, I want to easily find and share my referral code (e.g., a copyable link) without digging through account settings I don't have (softaura has no account system today — see open questions).
- *As the store owner*, I want to see, at a glance, how many orders came from referrals and what they're worth, so I can decide whether to keep or expand the program.

## Success metrics

- **Primary:** number of orders placed with a valid referral code, per month.
- **Secondary:** referred-customer repeat purchase rate vs. non-referred (do referred customers stick around?).
- **Guardrail:** referral program cost (total discounts + credits issued) stays under a set % of revenue — if it's eating margin without driving proportional new orders, that's a signal to adjust the incentive size, not necessarily kill the program.

## Open questions

- softaura.ng currently has no customer accounts (checkout is guest-only) — do we need one to track "your" referral code and credit, or can this work off email + order history alone? This is the biggest scoping question and affects engineering cost significantly.
- Does the ₦500 credit expire? An expiring credit nudges a faster repeat purchase but risks feeling like a bait-and-switch if the expiry is too aggressive.
- How do we prevent someone from generating a code and using it on their own second order? (Likely fix: block a code from being applied to an order using the same email/phone that generated it.)

## Rough scope / phasing

- **v1 (manual-ish):** unique codes generated at order confirmation, applied via a simple coupon-code field at checkout, credit tracked and issued manually until volume justifies automation.
- **v2:** automatic credit issuance tied to delivery status, a simple "your referrals" view for customers.
- **v3 (only if v1/v2 shows strong signal):** shareable pre-filled links, social share buttons, lightweight leaderboard for top referrers.
