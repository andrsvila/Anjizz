# Grocery App MVP — Product Plan

*Working name: Anjizz (TBD)*

## 1. The One-Sentence Pitch

**"Type your grocery list like a note, and the app finds the cheapest (or healthiest, or best-deal) real products across nearby stores, shows you exactly how much you're saving, and plans the fewest store stops to get it all."**

The savings number is the hook. Every design decision should feed that moment:
*"You're saving $23.47 this trip."*

## 2. The Core Loop (this IS the MVP)

```
Type list  →  Press Done  →  AI matches real products  →  Pick preset
(like notes)                 across stores                ("cheapest" etc.)
                                                              ↓
Check off items  ←  Trip plan (which stores,  ←  Savings summary
at the store        fewest stops)                ("you save $X")
```

Everything else — recipes, discover feed, posting, following chefs, meal
plans, pantry — is **not** the core loop and should ship after the loop
works end-to-end. The app wins or loses on this loop alone.

## 3. Feature Decisions (MoSCoW)

### MUST have (MVP — nothing ships without these)

| Feature | Notes |
|---|---|
| Notes-style list entry | Fast, zero-friction typing. One item per line, autocomplete from history. This is the front door — it must feel better than the Notes app. |
| "Done" → AI product matching | Each list item ("chicken", "milk") resolves to real products at real stores. Paged results, one page per item. |
| Choice presets | `Cheapest` / `Healthiest` / `Best deal` + "AI picks for me" (defaults to cheapest). |
| Manual browse & swap | User can always override the AI's pick per item. Trust requires control. |
| "Don't recommend again" | Per-product blocklist. Simple, high trust value. |
| Savings summary | Per-item savings vs. the common/average price, plus the end-of-list total: "without this app you'd pay $X; you're paying $Y; you saved $Z." |
| Trip planner | Groups picks into ≤2–3 stores. Optimizes for (savings − gas/time cost). Never sends users to 16 stores — cap stops and show the tradeoff ("adding a 3rd stop saves $1.80 — skip it?"). |
| In-store checklist | Check boxes as you shop, grouped by store, smart-sorted by aisle/category. Plus "export to Notes" (share sheet / plain text). |
| Dietary filters | Vegan, vegetarian, gluten-free, lactose-free set once in settings, applied to all AI picks. |

### SHOULD have (fast follow, v1.1–v1.2)

- Custom natural-language presets ("most protein", "no seed oils") — the preset
  buttons cover 90% at launch; free-text presets are an easy add once the
  matching pipeline exists.
- Import a list via link / PDF / pasted text, with the user telling the AI what
  it is (recipe / grocery list / meal plan) and AI extracting the items.
- Pantry ("My Fridge") — manual list of what you have; lists auto-skip items
  you already own.
- Price history on an item ("chicken breast is 12% cheaper than usual this week").

### COULD have (v2 — the social layer)

- Discover feed, posting recipes / meal plans / grocery lists, following chefs.
- Recipe → grocery list conversion ("cook this" adds missing ingredients).
- Saved screen (saved recipes, lists, meal plans).
- Meal-plan AI recommendations on Home.

**Why defer social:** a feed is a second product. It needs content, moderation,
and network effects, and it dilutes the savings pitch at launch. Ship the tool,
then add the community once there are users to form one. (Keep Discover/Home
designs — they're the v2 blueprint.)

### WON'T have (explicitly out of scope for now)

- In-app pickup/ordering (future feature, needs retailer partnerships).
- Delivery integration.
- Coupons/loyalty-card management (big lift; revisit after MVP).

## 4. Free vs. Premium

| | Free | Premium |
|---|---|---|
| Grocery list (notes-style) | ✅ | ✅ |
| Manual price/stock lookup per item, per store | ✅ | ✅ |
| Recipe finder | ✅ | ✅ |
| AI product matching & presets | ❌ | ✅ |
| Automatic cross-store price comparison | ❌ | ✅ |
| Savings summary | ❌ *(but see below)* | ✅ |
| Trip optimizer | ❌ | ✅ |
| Dietary auto-filtering | ❌ | ✅ |

Two suggestions on the tiering:

1. **Let free users taste the savings.** Show free users a blurred/teaser
   savings number ("Premium would have saved you ~$18 on this list"). That
   number is your entire conversion funnel — don't hide it completely.
2. **Consider a trial instead of a hard wall** (first 3 AI lists free). AI
   matching is the product; people pay after they've felt it work once.

Pricing ballpark: $4.99/mo or $39.99/yr. The pitch writes itself: *"pays for
itself if it saves you $5/month"* — and the app literally displays that number.

## 5. Screen Map (MVP)

```
Tab bar:  [Home]  [Lists]  [Pantry*]  [Profile]        (*post-MVP tab)

Home
 ├─ "Start a list" (primary CTA)
 ├─ Active list card (resume)
 ├─ Trip snapshot (stores for current trip)
 └─ (v2: AI meal-plan recs, import via link/PDF/notes)

List Entry  — notes-style typing screen, [Done] button
   ↓
Optimize    — preset picker (Cheapest / Healthiest / Best deal / AI pick / custom)
   ↓
Results     — one page per list item, swipeable; each page shows matched
              products across stores; tap to swap, long-press → "don't
              recommend again"; running savings ticker at top
   ↓
Summary     — total price, total savings, "without the app you'd pay $X"
   ↓
Trip Plan   — store stops (≤3), map order, per-store sublists
   ↓
Checklist   — in-store mode: check boxes, grouped by store then aisle;
              "Export to Notes" button

Profile
 ├─ Dietary preferences (vegan-only toggle, GF, lactose-free, …)
 ├─ Nutrition preferences
 ├─ Blocked products ("don't recommend" list — needs an undo home!)
 ├─ Home store / max stops / max detour settings
 └─ (v2: My Fridge, followed chefs)
```

Design-page status from the original brief: Home ✅, Discover ✅ (park it for
v2), Saved (v2), Profile (needed for MVP — it holds dietary prefs), Checklist
(MVP), Post-AI results screen (MVP — this is the money screen), Post
recipe/meal plan (v2).

## 6. The Hard Problem (be honest about this early)

**Live grocery price data is the whole product, and it's the hardest thing on
this list.** There's no free "all grocery prices" API. Options, roughly in
order of practicality:

1. **Retailer APIs** — Kroger has a real public API (products + prices per
   store). Walmart has affiliate/catalog APIs. Target/Albertsons are harder.
   Start with 1–2 chains that have APIs and launch in regions they cover.
2. **Third-party data providers** — services that aggregate retail prices
   (paid, quality varies).
3. **Crowdsourced prices** — users confirm/correct prices at checkout
   (Flipp/Basket-style). Great long-term moat, cold-start problem short-term.
4. **Weekly-ad ingestion** — parse public weekly circulars for deal pricing;
   good for "best deal" preset even without full catalogs.

**MVP recommendation:** launch metro-limited with Kroger-family + Walmart
coverage, be upfront in the UI when a price is an estimate ("avg. price, may
vary in store"), and add crowdsourced confirmation from day one so the data
gets better with use. Do a data-feasibility spike (1 week) before building UI.

The "common price" baseline for the savings math: define it as the **median
price of the matched product category across tracked stores in the user's
area** — stable, defensible, and hard to accuse of inflating savings.

## 7. How the AI Pieces Work (architecture sketch)

- **Item resolution** ("milk" → candidate products): LLM turns the free-text
  line into a structured query (category, qualifiers like "2%", quantity),
  then a normal search ranks products from the price database. The LLM
  interprets; the database answers. Don't ask the LLM to know prices.
- **Presets** are ranking functions over candidates:
  - *Cheapest*: unit price (per oz/lb — critical, or "cheapest" rewards tiny sizes).
  - *Healthiest*: nutrition score (e.g. simplified Nutri-Score from the
    nutrition data in product catalogs / Open Food Facts).
  - *Best deal*: discount depth vs. that item's usual price + unit-price rank.
  - *Custom text presets*: LLM translates "most protein" into a sort/filter
    over the structured nutrition fields.
- **Dietary filters** are hard constraints applied before ranking, from
  product tags/ingredient data — never let the LLM "guess" vegan.
- **Trip optimizer**: small combinatorial problem — for store subsets of size
  1..N (N≈3), compute (total basket cost + travel cost estimate), pick the
  best. Show the runner-up ("1 more stop saves $1.80") so users trust the cap.
- **Model split**: cheap/fast model (Haiku-class) for item parsing at scale;
  bigger model only for imports (PDF/recipe extraction) and custom presets.

## 8. Data Model (first pass)

```
User          — id, dietary_prefs[], home_location, max_stops, settings
GroceryList   — id, user, status (draft|optimized|shopping|done), created_at
ListItem      — list, raw_text, parsed {category, qualifiers, qty}, checked
Product       — id, store, name, brand, size, unit_price, price, nutrition{},
                tags[] (vegan, gluten_free, …), last_seen_at
ItemMatch     — list_item, product, source (ai|manual), preset_used
BlockedProduct— user, product  ("don't recommend again")
Store         — id, chain, location, hours
Trip          — list, stores[], est_total, est_savings, route_order
PriceSample   — product, price, seen_at, source (api|ad|crowd)  ← history
PantryItem*   — user, category, qty   (*post-MVP)
```

## 9. Suggested Stack

- **App:** React Native + Expo (one codebase, fast iteration, easy share-sheet
  integration for "export to Notes").
- **Backend:** Supabase or Firebase for auth/db to start; one small API
  service (Node or Python) for the matching pipeline and price ingestion jobs.
- **AI:** Claude API — Haiku for high-volume item parsing, Sonnet/Opus-class
  for imports and custom preset interpretation.
- **Maps/routing:** Google Maps or Mapbox for the trip planner.
- **Payments:** RevenueCat over StoreKit/Play Billing for the subscription.

## 10. Build Order

| Phase | Weeks | Deliverable |
|---|---|---|
| 0. Data spike | 1 | Prove you can get real prices for ~50 common items from ≥2 chains in one metro. **Go/no-go gate.** |
| 1. List core | 2 | Notes-style entry, local persistence, manual price entry (this doubles as the free tier). |
| 2. Matching | 3 | "Done" → AI matching → results pages, presets, swap, block. |
| 3. Savings + trip | 2 | Savings math + summary screen; trip optimizer; store-grouped checklist; export to Notes. |
| 4. Accounts & paywall | 2 | Auth, dietary prefs in Profile, free/premium gating, subscription. |
| 5. Beta | 2+ | TestFlight in one metro; measure the two numbers below. |

**The two metrics that matter in beta:**
1. % of lists that reach the savings-summary screen (loop completion).
2. Reported savings per list (is the promise real?).

If both are healthy, then build Pantry → imports → the social layer.

## 11. Open Questions

1. **Launch metro?** Pick one city with good Kroger/Walmart density — data
   coverage decides this more than anything else.
2. **iOS-first or both?** Recommend iOS-first for beta speed.
3. **Savings baseline messaging** — legal/marketing review of "you saved $X"
   claims (must be defensible; the median-price definition above helps).
4. **Does the free tier include one teaser AI list?** (Recommended: yes.)
5. **Name** — worth deciding before app-store assets.
