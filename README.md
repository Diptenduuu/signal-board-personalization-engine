# Signal Board — Ecommerce Personalization Rules Engine

A small, self-contained tool that reads raw shopper event streams and classifies each session into an actionable state — **browser, comparer, discount seeker, cart abandoner, or loyal customer** — with the evidence and confidence shown, not just a label. An LLM layer sits on top to translate the engine's output into a plain-English read and ready-to-ship nudge copy.

**[Live demo](#)** · Single file, no build step, opens directly in a browser.

---

## Why this exists

Most "personalization engines" are black boxes: a session goes in, a segment name comes out, and nobody can tell you why. This project deliberately does the opposite — the classification is a transparent, weighted rules engine you can read top to bottom, and the LLM is used only where it adds value: turning structured evidence into human-readable language, not making the classification decision itself.

---

## Tech stack

| Layer | Choice | Reasoning |
|---|---|---|
| Structure | Plain HTML5, single file | Zero build step — clone and open, or drop into GitHub Pages |
| Styling | Vanilla CSS with custom properties (`:root` variables) | Centralized theming; each shopper state has one color used consistently across badges, bars, and evidence markers |
| Fonts | Space Grotesk (display), IBM Plex Sans (body), IBM Plex Mono (data/evidence) via Google Fonts | Monospace for evidence/event data reflects the "raw log" feel of the content |
| Logic | Vanilla JavaScript (ES6+), no framework | The classifier is a pure function; UI is manual `innerHTML` re-renders off a plain JS array — appropriately lightweight for this scope |
| Classification | Hand-written weighted scoring engine | Deterministic and auditable — every point scored has a corresponding evidence string |
| AI layer | Anthropic Messages API (`claude-sonnet-4-6`), called client-side via `fetch()` | Converts engine output into a merchandiser-readable note + tailored nudge copy |
| Interactivity | Native checkboxes, range sliders, event listeners | Powers the live simulator with zero dependencies |

No backend, no database, no package manager. Everything runs in the browser.

---

## Architecture

```
Event stream + shopper history
            │
            ▼
     classify(session)              ← pure function, no side effects
            │
   ┌────────┼─────────┐
   ▼        ▼         ▼
scores   confidence  reasons[]      ← every one of the 5 states scored,
   │        │         │                not just the winner
   └────────┴─────────┘
            │
            ▼
      renderDetail()                ← bars, evidence list, recommended action
            │
            ▼
   generateInsight() [optional]     ← sends scores + reasons + history to
            │                          Claude for a plain-English narrative
            ▼                          + exact nudge copy
      AI-written insight
```

**Key design decision:** the LLM never sees raw events and never decides the classification. It only receives the engine's already-computed evidence and confidence, and is asked to *write*, not *decide*. This keeps the core logic testable and debuggable independent of the model, while still using the model for what it's best at.

---

## The 5 shopper states

| State | Signals the engine looks for | Default recommended action |
|---|---|---|
| **Browser** | Many page views, minimal product engagement, short dwell time, first-time visitor | Low-pressure content (lookbooks, style guides) — no discount, no urgency |
| **Comparer** | Multiple products viewed in one category, explicit compare views, long dwell time on product pages | Comparison tables, reviews, live chat |
| **Discount seeker** | Discount-intent searches, coupon page visits, failed coupon attempts, cart stall without checkout | Targeted, time-boxed offer (not sitewide) |
| **Cart abandoner** | Items added to cart with no purchase, checkout started but not completed, exit-intent fired | Exit-intent reminder + cart-recovery email within 1 hour |
| **Loyal customer** | 3+ past purchases, loyalty membership, fast low-friction purchase path, recent return visit | Fast checkout, loyalty balance surfaced, early access — no discounting |

Each session's confidence bars show the score for **all five states**, not just the winner, so you can see how close a call was.

---

## Features

- **Evidence-first UI** — every classification comes with the specific rule-triggered reasons behind it (e.g. *"Reached checkout but did not complete it"*)
- **Confidence breakdown** — horizontal bars for all 5 states per session, not a single badge
- **5 pre-built mock sessions**, each engineered to clearly demonstrate one state
- **Live simulator** — toggle individual events and drag sliders (past purchases, days since last visit, loyalty status) and watch the classification recompute instantly
- **AI-generated insight** — one click calls Claude with the engine's evidence and asks for a 2-sentence analyst read + exact on-site nudge copy, tailored to that specific session

---

## Running it

No install required.

```bash
git clone https://github.com/<your-username>/signal-board-personalization-engine.git
cd signal-board-personalization-engine
open index.html   # or just double-click the file
```

To host it live, enable **GitHub Pages** (Settings → Pages → deploy from `main` branch) and it'll be served directly — no server needed.

---

## What I'd extend next

- Swap the mock event arrays for a real event source (Segment, GA4, Shopify webhooks)
- Persist classifications over time to track state *transitions* (e.g. comparer → cart abandoner → loyal customer) rather than single-session snapshots
- A/B test the rule-based nudge copy against the LLM-generated copy to see which actually lifts conversion
- Add a confidence threshold below which the engine reports "unclassified" instead of forcing a best guess

---

## Author

Built as a portfolio project to demonstrate product judgment (rules design, evidence transparency, appropriate LLM placement) and clean, dependency-free front-end engineering.
