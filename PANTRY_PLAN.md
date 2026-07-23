# Pantry — Product Plan & Competitive Analysis

*Working name: **Pantry** (TBD)*

A pantry/recipe app with a twist: alongside the usual "find recipes from what
you have," users can **create, sell, and buy custom ingredients** (e.g.
"Grandma's Special Sauce"), and a subscription unlocks the wider library of
community-made ingredients.

> Note: this repo already has a separate `PLAN.md` for a different concept (a
> grocery price-savings app). This document is only about the Pantry idea.

---

## 1. The idea in one sentence

**"Track what's in your pantry, find recipes you can actually make right now, and
tap into a marketplace of one-of-a-kind ingredients that home cooks create and
sell to each other."**

There are two products bolted together here, and it's worth being honest about
that up front:

- **Product A — Pantry + recipe discovery.** Well-understood, *heavily* served
  by existing apps (see §3). This is table stakes, not a moat.
- **Product B — the creator ingredient marketplace.** Genuinely novel. Nobody
  is doing "users invent an ingredient and others pay to use it." This is your
  differentiator and your hardest problem. **The whole app should be judged on
  whether Product B works.**

---

## 2. The single most important decision (read this first)

Your "custom ingredient" feature is ambiguous, and which way you resolve it
changes *everything* — the tech, the legal exposure, the economics, the app
store rules. There are three possible meanings of "pay for an ingredient":

| Interpretation | What's actually sold | Fulfilment | Difficulty |
|---|---|---|---|
| **1. Digital recipe/formula** | The *instructions* to make "Grandma's Sauce" yourself | Nothing ships; it's content | 🟢 Easiest — pure digital goods |
| **2. Physical product** | An actual jar of sauce, mailed to the buyer | Shipping, food-safety law, perishables | 🔴 Hardest — you're now a food marketplace |
| **3. Unlockable "ingredient object"** | A named ingredient other users can *reference* in their own recipes (with its nutrition/tags), unlocked for use | Nothing ships; it's a data object + attribution | 🟡 Medium — novel, mostly a software problem |

**My recommendation: build interpretation #1 or #3 first, never #2 at launch.**
Physical food shipping between strangers means food-safety liability, cottage-food
laws that differ by US state, perishable logistics, refunds for spoiled goods,
and Apple/Google taking 30% *or* forcing you off IAP entirely for physical
goods. That's a company, not a feature. Interpretations #1 and #3 are digital
goods you can ship in an MVP and reason about legally.

The rest of this plan assumes **#3 (unlockable ingredient objects), with #1
(sellable recipes) as a close cousin.** If you actually mean #2, we should talk —
it's viable but it's a completely different (and much bigger) build.

---

## 3. Competitive landscape — who already does this, and what they do

### Pantry inventory + "cook from what you have"

This space is **crowded and mature.** Don't try to out-feature them here; match
the baseline and win on the marketplace.

- **SuperCook** — the gold standard for ingredient-based search. You tick off
  what you have; it matches recipes in real time from a huge aggregated
  database (**11M+ recipes from 18,000 sites, 20 languages**). Added **AI fridge
  scanning** in its 2026 update. Weakness: it's a *search tool*, not a real
  pantry tracker — the "pantry" is a session-scoped filter, not persistent
  inventory. Food-waste reduction is its pitch.
  ([Play Store](https://play.google.com/store/apps/details?id=com.supercook.app&hl=en_US))
- **Cooklist** — automatic pantry inventory, ingredient/barcode scanning, and
  meal planning based on what you own. Closest to your Product A.
  ([App Store](https://apps.apple.com/us/app/cooklist-pantry-meals-recipes/id1352600944))
- **KitchenPal** — pantry manager that auto-suggests recipes matching your
  inventory, from millions of recipes; explicitly pitched around **reducing food
  waste**. ([Site](https://kitchenpalapp.com/en/))
- **Recipy** — 2026 "best overall" in several roundups: camera pantry capture,
  **receipt scanning**, expiry alerts, recipe matching, cross-platform (web/iOS/
  Android). ([Roundup](https://recipyapp.com/blog/best-pantry-tracking-apps-2026))
- **Pantry Pic** — leans on **photo/ingredient detection** so you skip typing.
  ([Blog](https://pantrypic.com/best-apps-recipes-from-ingredients-2026))
- **Samsung Food (formerly Whisk)** — the 800-lb gorilla on the *social* side:
  recipe saving from social media, AI meal planning, nutrition analysis, smart-
  appliance integration, and inherited **social tools from Whisk** (likes/
  dislikes, notes & reviews, keyword tags). If you build a social recipe feed,
  this is who you're compared to. ([Site](https://samsungfood.com/))

**Takeaway for your "filter recipes by how much of the ingredients you have"
feature:** this is *exactly* SuperCook/Cooklist's core loop. It's a solved,
commoditized feature. Ship a competent version, but know it won't differentiate
you. Your one possible edge here: recipes can require **community-made
ingredients**, which no competitor's database can contain.

### Selling recipes / monetizing food content

Your marketplace has partial precedent — but not for *ingredients*.

- **Two-sided recipe marketplaces** already let creators publish recipes as
  free, paid, or private. Common commission model: **platform keeps ~20%** of
  creator sales (plus ~3% card fees); free to join, creators keep content
  ownership. ([madeleinekitchen](https://www.madeleinekitchen.com/platforms-best-for-selling-or-publishing-recipes/),
  [Sellfy guide](https://sellfy.com/blog/sell-recipes-online-now/))
- **Shoppable recipes / ingredient sponsorships** — creators monetize via
  affiliate ingredient links, brand campaigns, and commissions when users buy
  the ingredients in a recipe. ([Recipe Kit](https://recipekit.com/blogs/our-blog/shoppable-recipes-turning-your-recipes-into-revenue-streams),
  [SideChef](https://www.sidechef.com/business/recipe-platform/recipe-platform-ecommerce-strategy))
- **Pre-measured "Eco-Pack" ingredient sales** — some platforms let creators
  sell the *physical* ingredients featured in a recipe, with the chef taking a
  commission per order. This is the closest thing to your idea — and notice it's
  interpretation #2 (physical), which is why it's rare and operationally heavy.
  ([AppMySite](https://blog.appmysite.com/how-a-mobile-app-for-food-recipes-can-help-creators-and-food-businesses-make-more-money/))
- **Artisan food marketplaces** (e.g. tasteMAKERS) sell small-batch jams,
  sauces, honey, ferments from vetted vendors — but these are curated seller
  marketplaces with real fulfilment, not open UGC. ([tasteMAKERS](https://www.watchtastemakers.com/marketplace-by-vendor))
- **"Grandma's Recipes" apps** already exist for *saving and sharing* family
  recipes (import from photos/web, build recipe books) — but they're free/social,
  with **no marketplace and no selling.** ([grandmasrecipes.app](https://grandmasrecipes.app/))

**Takeaway:** People sell *recipes*. People sell *physical artisan food*. Nobody
sells a **reusable, named "ingredient" as a digital object** that other users
can drop into their own recipes and that you can gate behind a subscription.
That gap is your whole reason to exist. Everything else is a commodity.

---

## 4. Where Pantry actually differentiates

Rank of how defensible each feature is:

1. 🟢 **Creator ingredient marketplace (unlockable ingredient objects).** Novel.
   No direct competitor. This is the company.
2. 🟢 **Ingredient objects as first-class, composable data** — a community
   ingredient carries its own nutrition/tags/allergens and can be nested inside
   other recipes and *other* community ingredients. That composability is a real
   technical/product idea, not just a store.
3. 🟡 **Subscription library of community ingredients** — a Spotify-for-
   ingredients tier. Novel packaging, but only valuable once there's a critical
   mass of good ingredients (cold-start problem — see §7).
4. 🔴 **Pantry tracking + recipe-by-ingredient search** — commodity. Match
   SuperCook/Cooklist, don't try to beat them.
5. 🔴 **Social recipe feed / discovery** — commodity, and Samsung Food owns it.
   Defer.

---

## 5. Feature plan (MoSCoW)

### MUST have (MVP — the marketplace thesis, testable end to end)

| Feature | Why |
|---|---|
| Pantry inventory (add/remove, quick-add, categories) | The base object. Keep it dead simple; barcode/photo scan is a fast-follow. |
| Recipe browse + "what can I make now?" match | Table stakes. Show recipes ranked by **% of ingredients you already have.** |
| **Create a custom ingredient** | Name, description, photo, category, nutrition (optional), allergen/dietary tags, price (or free). |
| **Use a community ingredient in a recipe** | The composability payoff — reference someone's ingredient as a line item. |
| **Buy/unlock a paid ingredient** (digital) | One-time purchase unlocks the ingredient object for the buyer's own use. |
| Creator payouts / ledger | Track who earned what. Even if payouts are manual at first, the accounting must be right from day one. |
| Attribution | Every use of a community ingredient credits (and links to) its creator. Free marketing for creators = supply-side growth. |
| Auth + profiles | Buyers and creators. Profile = a creator's storefront. |

### SHOULD have (v1.1–v1.2)

- **Subscription tier** unlocking the full community-ingredient library (see §6).
- Barcode / photo pantry capture (SuperCook/Cooklist parity).
- Ratings & reviews on ingredients and recipes (trust + ranking signal).
- Search & filter ingredients (price, rating, dietary, "free only").
- "Shopping list" for missing recipe ingredients.
- Recipe-by-ingredient advanced filters (max missing items, dietary).

### COULD have (v2)

- Social feed / following creators / discovery (the Samsung Food layer).
- AI: recipe generation from your pantry, ingredient nutrition auto-fill,
  photo→pantry recognition.
- Collections / cookbooks a creator can sell as a bundle.
- Affiliate/shoppable links to buy the *physical* raw ingredients elsewhere.

### WON'T have (out of scope for now — and why)

- **Physical shipping of homemade food** (interpretation #2). Food-safety
  liability, per-state cottage-food law, perishables, app-store IAP rules. This
  is a separate business; revisit only after the digital marketplace is proven.
- Grocery price comparison / trip planning (that's the *other* PLAN.md's app).

---

## 6. Monetization

Two revenue lines, matching your idea:

1. **Marketplace take rate.** Platform keeps a cut of each paid-ingredient sale.
   Industry norm for creator content is **~20% + ~3% card fees**; you could go
   lower (10–15%) early to attract creators. Creators keep the rest.
2. **Subscription** ("Pantry Plus"): monthly fee unlocks the full library of
   community-made ingredients (all the ones creators opt into the pool), plus
   power features (barcode scan, unlimited pantry, AI suggestions).

**The tension to design around:** if a subscription unlocks *all* community
ingredients, why would anyone buy one individually — and how do creators get
paid from subscription revenue? You need a **creator revenue-share pool**: some
% of subscription income distributed to creators by how often their ingredients
are used (Spotify's streaming model). Decide early:

- **À la carte purchase** → one creator gets paid directly, buyer owns it forever.
- **Subscription pool** → creators paid pro-rata by usage from a shared pot.
- Likely you offer **both**, and a paid ingredient can be flagged "included with
  Pantry Plus."

Free tier should still let people taste the marketplace (browse ingredients, use
a limited number of free community ingredients) so they feel the value before
paying — same logic as the sibling PLAN.md's "let free users taste it."

Ballpark: marketplace 10–20% take; subscription ~$4.99/mo or ~$39.99/yr.

---

## 7. The hard problems (be honest early)

1. **Cold start / chicken-and-egg.** A marketplace with no ingredients is
   worthless, and a subscription to an empty library sells nothing. You need
   supply (creators) *before* demand pays off. Tactics: seed it yourself with a
   batch of genuinely useful base ingredients (spice blends, sauces, stocks);
   recruit a handful of food creators/influencers with a low/zero take rate;
   make attribution so good that creating an ingredient is free marketing.
   **Launch as free content-sharing first, turn on payments once there's supply.**
2. **What *is* an ingredient vs. a recipe?** "Grandma's Sauce" is arguably a
   recipe (it has sub-ingredients and steps) that you're *treating as* an
   ingredient in a bigger dish. You need a data model where a thing can be both:
   an ingredient object that optionally *contains* a recipe. Get this abstraction
   right — it's the core of the product (see §8).
3. **Quality & trust.** UGC ingredients need moderation (spam, offensive
   content, nonsense, plagiarized recipes), plus reviews/ratings so buyers don't
   get burned. A refund path for "this was garbage." Copyright: someone will
   upload a famous brand's "secret recipe."
4. **App-store rules.** Digital goods (unlockable ingredients, subscriptions)
   generally **must** use Apple/Google IAP → they take up to 30%, which eats
   your take rate. Model the economics with that 30% baked in. (This is a strong
   reason to keep it digital and *not* physical — physical goods have different,
   sometimes more favorable, rules but massive operational cost.)
5. **Payments & payouts.** Real money to real creators = KYC, tax forms (1099s
   in the US), payout rails (Stripe Connect is the standard), fraud, chargebacks.
   Don't hand-roll this; use Stripe Connect / RevenueCat.
6. **Recipe data for Product A.** To be credible on "cook from what you have"
   you need a recipe corpus. Options: license/aggregate a recipe API, let users
   import recipes (Samsung Food/Grandma's Recipes style), or make it *only*
   community recipes (slow to fill but on-brand). Probably a mix.

---

## 8. Data model (first pass)

The key insight: **Ingredient is a first-class, composable object**, and a
community ingredient may *own* a recipe.

```
User            — id, handle, is_creator, payout_account, subscription_status
PantryItem      — user, ingredient_ref, qty, unit, added_at, expires_at?
Ingredient      — id, name, type (basic | community), creator?, description,
                  photo, nutrition{}, tags[] (vegan, gluten_free, allergens…),
                  price, pricing_model (free | one_time | subscription_pool),
                  recipe?  ← a community ingredient can contain its own recipe
Recipe          — id, author, title, steps[], line_items[], visibility
RecipeLineItem  — recipe, ingredient_ref, qty, unit   (ref can be community!)
Purchase        — buyer, ingredient, price_paid, platform_fee, created_at
Unlock          — user, ingredient, source (purchase | subscription)
Subscription    — user, tier, status, period
CreatorPayout   — creator, amount, period, source (sales | sub_pool)
Review          — target (ingredient|recipe), user, rating, text
Report          — target, reporter, reason   (moderation)
```

"What can I make now?" query = for each recipe, count how many of its
`RecipeLineItem` ingredients the user has in `PantryItem` (or has an `Unlock`
for, if it's a community ingredient) → rank by % coverage.

---

## 9. Suggested stack

- **App:** React Native + Expo — one codebase, fast iteration.
- **Backend/DB:** Supabase or Firebase for auth + data to start.
- **Payments/payouts:** **Stripe Connect** for the marketplace (handles KYC,
  payouts, 1099s) + **RevenueCat** for the subscription over StoreKit/Play
  Billing. Verify app-store digital-goods rules before committing UI.
- **Barcode/photo (fast-follow):** device barcode scanning; a vision model or
  Open Food Facts lookup for auto-populating ingredient data.
- **AI (v2):** Claude API — Haiku-class for cheap high-volume tasks (parsing
  imported recipes, auto-tagging ingredients), a larger model for recipe
  generation from pantry.
- **Recipe data:** decide between a licensed API vs. import vs. community-only.

---

## 10. Suggested build order

| Phase | Focus | Deliverable |
|---|---|---|
| 0 | **Decide interpretation #1/#2/#3** (§2) + app-store & payments feasibility spike | Go/no-go on the marketplace model. **Do this before building UI.** |
| 1 | Pantry + recipes | Add pantry, browse recipes, "what can I make now?" %-match. |
| 2 | Ingredient objects | Create a community ingredient; use one in a recipe; attribution. |
| 3 | Payments | Buy/unlock a paid ingredient; creator ledger; Stripe Connect payouts. |
| 4 | Subscription | Pantry Plus tier + creator revenue-share pool. |
| 5 | Trust & scale | Reviews, moderation, search/filter, barcode scan. |
| 6 | Beta | Seed supply, recruit creators, measure the metrics below. |

**The metrics that matter in beta:**
1. **Supply:** # of community ingredients created, and % that are actually good.
2. **Liquidity:** % of created ingredients that get used/bought by *someone else*.
3. **Creator earnings:** does anyone make non-trivial money? (If not, the whole
   thesis is dead — fix it before scaling.)

---

## 11. Open questions (for you to decide)

1. **Physical or digital?** (§2 — the fork that changes everything.) Do you mean
   "Grandma mails you a jar," or "you unlock her sauce as a usable ingredient"?
2. **À la carte, subscription pool, or both** for creator payouts? (§6)
3. **Where do recipes come from** at launch — licensed API, user imports, or
   community-only? (§7.6)
4. **Take rate** — how much does the platform keep? (industry ~20%; lower to
   attract early creators?)
5. **iOS-first or both?** (Recommend iOS-first for beta speed.)
6. **Name** — "Pantry" is descriptive but likely hard to trademark/rank in app
   stores (many apps use it). Worth deciding before store assets.

---

## TL;DR

- The **pantry + recipe-from-ingredients** part is a commodity — SuperCook,
  Cooklist, KitchenPal, Recipy, Samsung Food all do it well. Match it, don't
  bet on it.
- The **creator ingredient marketplace** is your real, novel idea. Build the
  whole app around proving it works.
- **Decide first** whether "ingredients" are physical (huge, risky) or digital/
  unlockable (buildable). Strongly recommend digital for the MVP.
- Biggest risks: cold-start supply, the ingredient-vs-recipe data abstraction,
  UGC trust/moderation, and app-store 30% on digital goods eating your take rate.
- Two revenue lines: marketplace take (~10–20%) + a subscription that unlocks the
  library, with a creator revenue-share pool so creators still get paid.
