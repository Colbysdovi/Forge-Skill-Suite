# Analogy bridges

A bridge is a domain the learner already has direct experience of, mapped onto the concept
being taught. The best bridges are not metaphors — they are the *same structure* wearing
different words, which is why they hold up under questioning.

**How to use this file:** pick the domain the learner actually lives in (from context — see
Step 0 of SKILL.md), find the row that matches the concept, declare the bridge out loud, and
state where it breaks. **Never present a bridge without its breaking point.** An unbounded
analogy produces confident wrongness, which is harder to fix than confusion.

If the learner's domain is not listed, the method still applies: find something they have
*felt*, not something they have read about.

---

## Design tools — Figma, Sketch, design systems

Unusually rich, because a working designer has lived most of computer science through
Figma without it being labelled as such. These are direct structural matches, not loose
comparisons.

| Concept | Bridge | Where it breaks |
|---|---|---|
| Inheritance / subclassing | Main component → instance → override | Code inheritance is a type relationship enforced at compile time; a Figma instance can be detached freely |
| The fragile base class problem | A library update rippling through nested instances and breaking overrides | Same failure, but code has no "reset override" button |
| Pointers / indirection | A design token — `color.brand.primary` names a place a colour lives, not the colour | Tokens resolve at build time; pointers can change under you at runtime |
| Semantic versioning, breaking changes | Publishing a library update and watching every consuming file shift | Figma shows you the diff before accepting; `npm install` usually does not |
| Eventual consistency, conflict resolution | Multiplayer cursors reconciling two people editing one frame | Figma resolves centrally; distributed systems often have no referee |
| Race conditions | Two people dragging the same layer at the same moment | Figma serialises for you — the whole difficulty in code is that nothing does |
| Flexbox | Auto-layout — literally the same model, different words | Almost none; auto-layout *is* flexbox. Say so |
| Enums / state machines | Component variants and their properties | Variants are a fixed matrix; state machines have transition rules between states |
| The DOM tree | The layers panel | The DOM is live and reacts to events; the layer tree is inert |
| Responsive breakpoints | Constraints and resizing rules | Constraints are per-frame; breakpoints restructure the whole layout |
| Git branching and merging | Figma branching | Figma merges visually; git merges textually and can produce conflicts a human must resolve |
| Caching and invalidation | A stale component thumbnail after an edit | Cache invalidation in code has no "it'll refresh eventually" fallback |
| Declarative vs imperative | Auto-layout ("describe the rule") vs nudging pixels ("do this, then this") | Clean mapping; use it early and often |

## Spreadsheets

Nearly universal, and stronger than it looks — a spreadsheet is a live dependency graph.

| Concept | Bridge | Where it breaks |
|---|---|---|
| Reactive state / dataflow | A cell recalculating when its input changes | Spreadsheets recompute everything; reactive systems try hard not to |
| Circular dependency | `=A1` in cell A1 | Same idea, and the error message is just as blunt |
| Pure functions | A formula: same inputs, same output, no side effects | Spreadsheet formulas cannot write elsewhere; code functions can and often do |
| Immutability | Values vs formulas — one is a fact, one is a derivation | — |
| Denormalisation | Copy-pasting a customer's name into 400 rows | The pain (updating them all) is exactly the pain in databases |

## Kitchens and cooking

For pipelines, concurrency, and resource contention. Everyone has queued for a hob.

| Concept | Bridge | Where it breaks |
|---|---|---|
| Concurrency vs parallelism | One cook alternating between four pans, vs four cooks | — |
| Blocking / async | Standing and watching the kettle, vs setting a timer and chopping | — |
| Deadlock | Two cooks each holding the pan the other needs | — |
| Throughput vs latency | Meals per hour vs how long *your* meal takes | — |
| Batching | Roasting all the vegetables in one tray | — |
| Backpressure | The pass filling up because the waiters are slower than the kitchen | — |
| Caching | Prepped mise en place | Ingredients spoil on a timer; caches go stale on events, which is less predictable |

## Post, logistics, and buildings

For networks, protocols, and addressing.

| Concept | Bridge | Where it breaks |
|---|---|---|
| Packets and reassembly | Shipping a wardrobe in six boxes | — |
| TCP vs UDP | Signed-for delivery vs dropping it through the letterbox | — |
| DNS | Looking up a company in a directory to get its street address | DNS answers are cached, so a moved company may keep receiving post at the old address |
| Ports | Flat numbers within one building | — |
| Load balancer | The person at the front of a queue directing people to free tills | — |
| Firewall | A doorman with a guest list | — |
| Proxy | A forwarding address | — |

## Libraries and archives

For storage, indexing, and lookup.

| Concept | Bridge | Where it breaks |
|---|---|---|
| Database index | The card catalogue | Indexes cost space and slow down writes; a card catalogue never slowed down shelving |
| Hash function | A rule that maps a title to exactly one shelf slot | Collisions — two titles landing on one slot — have no clean library equivalent |
| Full-text search vs lookup | Reading every book vs consulting the index | — |
| Pagination | Fetching one trolley of books at a time | — |
| Garbage collection | Clearing shelves nobody has a ticket for any more | GC has to prove nothing references it; a librarian can just ask |

---

## Choosing well

- **Prefer a domain the learner has *operated*, not merely observed.** Having used Figma
  multiplayer beats having read about distributed systems.
- **One bridge at a time.** Stacking two analogies in one explanation forces the learner to
  hold both, and neither lands.
- **Name the bridge out loud** — "this is component instances, but for X" — so it can be
  rejected. A silent analogy cannot be argued with.
- **Drop a bridge the moment it needs defending.** If it takes three sentences to explain
  why the analogy still holds, it has stopped being an analogy and become a second thing to
  learn. Switch domains instead (see Step 4 of SKILL.md).
- **Some concepts have no good bridge.** Say so and go concrete instead: one specific worked
  example, real values, end to end. A worked example works at every level.
