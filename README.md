# FridgeKit — Know What's Still Good

That curry from Tuesday. The milk you opened on Sunday. FridgeKit tells you how long
38 everyday foods really keep — in the fridge, freezer and pantry — and keeps a quiet
eye on your leftovers so nothing turns into a science experiment.

**Live:** https://abhiramunni.github.io/fridgekit/

One single self-contained HTML file. No backend, no sign-up, no tracking.
Everything you add stays in your browser's localStorage, on your device only.

## What it does

- **Storage checker** — 38 everyday foods across five categories (Cooked, Dairy & eggs,
  Meat & fish, Produce, Pantry), each with plain day-counts for fridge, freezer and
  pantry, a best-spot highlight, and a practical storage tip. Search and category
  filters included.
- **My fridge** — track what you stored and when. FridgeKit counts down the days,
  sorts most-urgent first, and flags items as fresh, use-soon or past their best,
  with a progress bar showing how much of the safe window is used up. Add from the
  checker in one tap, or use the form (keep-days auto-fill for known foods).
- **The two-hour rule** — cooked food left on the counter has a deadline: 2 hours,
  or 1 hour when the room is above 32 °C. Slide the dials for a straight
  keep-or-toss answer, plus fridge/freezer/danger-zone temperature tiles.
- **Guides** — six short plain-language habits: first in first out, label and date,
  cool it fast, the door is the warmest shelf, reheat once and hot, and when in
  doubt throw it out.
- Copy your fridge list as text, remove the sample items, or erase everything
  (two-tap, so it never happens by accident).

## Worked example (hand-checked)

- Cooked rice keeps **4 days** in the fridge and **45 days** in the freezer.
- Chicken curry stored 3 days ago with a 4-day window → **1 day left**, flagged
  "Use by tomorrow".
- Milk opened 6 days ago with a 6-day window → **last day**.
- Leafy greens stored 6 days ago with a 4-day window → **past its best**.
- Food left out 1.5 hours at 28 °C → still fine (2-hour limit).
  The same 1.5 hours at 35 °C → toss it (1-hour limit above 32 °C).

## Design

Warm editorial palette — ivory paper, espresso ink, terracotta, bronze and amber.
The layout is a fridge door: a dark door rail with magnet navigation and a sticky
note, opening onto shelf sections. Cinematic intro (a fridge door swinging open
into warm light, tap to skip, quick on return visits), Ken Burns drift on the
AI-generated editorial photography, reveal-on-scroll shelves, and a three-step
onboarding coach. Plain-language helpers on every screen.

## A note on the numbers

Storage times are indicative, in line with public food-safety guidance. They assume
a fridge at 4 °C or below and food stored promptly in clean, sealed containers.
They are guides, not guarantees — your nose and eyes still get the final vote.
When in doubt, throw it out.

## Tech

- Single `index.html` (plus two WebP photos and a favicon). No build step.
- Vanilla JavaScript, localStorage only (`fridgekit_v1`).
- QA: 78/78 headless jsdom assertions, `node --check` clean, zero uncaught JS errors.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app |
| `fridgekit-hero.webp` | AI-generated fridge interior photo |
| `fridgekit-flatlay.webp` | AI-generated labelled-jars flat-lay |
| `favicon.svg` | Fridge-door mark |
| `404.html` | Friendly not-found page |
| `STORAGE-GUIDE.md` | The 38-food storage table in text form |
| `SAFETY.md` | Food-safety notes behind the numbers |
| `TWO-HOUR-RULE.md` | The counter rule, explained |

## License

MIT — see `LICENSE`.

Accessibility: keyboard focus rings, aria labels on controls, prefers-reduced-motion respected, plain-language helpers throughout.
