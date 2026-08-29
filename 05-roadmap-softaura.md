# 6-Month Roadmap: softaura.ng

**Framing:** at this stage (pre-launch/early launch, single founder, no funding), the roadmap should optimize for *learning fast and cheaply* — not for building every feature a "real" e-commerce site eventually needs. Sequence is chosen so each phase only gets built once the phase before it has proven there's demand to build for.

---

## Phase 1 (Month 1): Get to a real first sale

**Goal:** prove the core loop — someone finds the site, trusts it enough to pay, and receives their order — works end-to-end with zero automation debt.

- Launch the current storefront (browse, cart, Paystack checkout) live on softaura.ng.
- Manually verify each Paystack payment and fulfill orders by hand — no need to automate anything yet at low volume.
- Get real product photography in place (replacing placeholder art), since photos are likely the single biggest lever on conversion for a fashion product.

**Explicitly not doing yet:** accounts/login, referral program, analytics dashboards, inventory system. All premature before there's any order volume to learn from.

## Phase 2 (Month 2): Instrument and stabilize

**Goal:** know *why* the funnel converts or doesn't, instead of guessing.

- Add lightweight analytics (per the metrics plan) — funnel and revenue metrics specifically, not vanity metrics.
- Fix whatever the data shows is the biggest leak (likely candidates: cart abandonment from shipping-cost surprise, or drop-off from a confusing checkout form).
- Start collecting reviews/testimonials from early buyers — needed for the trust-signal gap identified in the competitive teardown.

## Phase 3 (Months 3–4): Reduce manual fulfillment load

**Goal:** the founder's time is the real bottleneck once order volume grows past "a few a week."

- Automate payment verification (server-side Paystack webhook instead of manual checking).
- Add basic order status tracking so customers aren't messaging to ask "where's my order."
- Only build this once Phase 1–2 shows consistent enough order volume that manual handling is actually painful — building it earlier is solving a problem that doesn't exist yet.

## Phase 4 (Months 4–5): First growth lever

**Goal:** test one structured acquisition channel beyond organic/social, now that the site itself converts and fulfills reliably.

- Ship the referral rewards program (see PRD) — chosen over paid ads because it's low-cost and plays to a fashion product's natural word-of-mouth strength.
- Set a hard success bar before investing further (e.g., referral-driven orders need to hit a meaningful % of total orders within 6 weeks, or the program gets shelved rather than iterated on indefinitely).

## Phase 5 (Month 6): Decide what's next based on real evidence

**Goal:** avoid building a roadmap past this point speculatively.

- Review Phase 1–4 data: which products sell, what AOV actually is, whether repeat purchase is happening.
- Candidates for the next roadmap cycle (not committed yet, deliberately): customer accounts if repeat purchase is strong; new product lines if a specific design is consistently selling out; paid acquisition if organic/referral growth is plateauing.

---

## What this roadmap deliberately avoids

- **No "build everything" phase.** Every phase exists because the phase before it produced a specific, named reason to build it.
- **No speculative features** (wishlists, loyalty tiers, a mobile app) without evidence of demand — these are common asks that sound reasonable in the abstract but aren't prioritized here because nothing in Phases 1–4 currently points to them being the constraint.
