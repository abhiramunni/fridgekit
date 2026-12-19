# The two-hour rule

Cooked food sitting at room temperature is in the bacterial danger zone
(roughly 5–60 °C). Public food-safety guidance is consistent:

- Refrigerate cooked food within **2 hours** of cooking or serving.
- If the room is above **32 °C** — a normal summer afternoon in much of India —
  the limit drops to **1 hour**.
- Past the limit, throw it out. Reheating kills many bacteria but does not
  reliably destroy the toxins some of them leave behind.

FridgeKit's dial implements exactly this: limit = 1 hour above 32 °C,
otherwise 2 hours; safe while time-out is at or under the limit.
Shallow containers cool faster — portion big pots before refrigerating.
