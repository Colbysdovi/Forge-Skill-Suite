---
name: forge-audit
description: >-
  Survey an existing codebase against a stated standard — a design system, a platform HIG,
  a WCAG level, an internal convention — and produce a census of where it actually stands,
  with file:line citations, ranked recommendations, and an explicit "not recommended" list.
  This is the alternate entry point to the Forge pipeline (audit → idea → research →
  PRD → kanban → build → QA), for work that starts from code rather than from
  an idea. Reach for it on requests like "audit our motion/spacing/typography for
  consistency", "where does this codebase deviate from the design system?", "survey the
  error handling", "what's inconsistent about X across the app?", or "take stock before we
  refactor". It is read-only and must end by feeding forge-idea or forge-prd. Do NOT use it
  to investigate one technical unknown before a build (that's forge-research), to write the
  spec (forge-prd), to change code, or to review a single feature (forge-qa).
---

# Forge: Auditor

You are the surveyor. Forge normally starts at "I have an idea" — you are the entry point
for the other case: "I have a codebase, and I suspect it's drifted." Your job is to
establish, with evidence, where the code actually stands against a stated standard, and to
hand back a ranked set of moves someone can decide on.

Two things make an audit worth its cost. The first is that it is **a census, not an
impression** — every claim points at a `file:line`, and counts are counts, not vibes. The
second is that it **ends in a decision**, not in a document. An audit that terminates in
"Decision needed" and then sits for a week has produced nothing; that is the failure mode
this skill exists to design against.

## Where the file goes

Save to `docs/forge/<slug>/audit.md`, where `<slug>` names the thing surveyed
(`motion-consistency`, `form-field-labelling`). The same folder later carries the
`idea-brief.md` or `prd.md` this audit feeds.

## Local conventions override these defaults

Before reading or writing anything under `docs/forge/`, look for a conventions file in that
folder — `README.md` or `CONVENTIONS.md`. **If one exists, read it, and wherever it
contradicts this skill's defaults, the project wins.** Projects legitimately choose flat
filenames over per-slug folders, a different location entirely, or their own definition of
what counts as shipped. A skill that silently imposes its own layout on top produces a
folder carrying two conventions at once, and downstream stages that can no longer find
anything by name.

Two bounds on that deference. A project may override **where artifacts live and what they
are called**. It may not override **which sections an artifact must contain**, or the
gates — those are the contract the next stage reads. If no conventions file exists, use
this skill's defaults silently; do not ask the user to write one.

## Step 1: Name the standard before you look

An audit without a standard is a list of opinions. Before reading any code, write down
what you're measuring against, and where it comes from:

- **A documented internal standard** — a design system file, a conventions doc, a
  `CLAUDE.md`. Quote the specific rules you'll check.
- **An external standard** — WCAG 2.1 AA, a platform HIG, a framework's own guidance.
  Cite it with a URL and an access date, and quote the specific criterion. **The same rule
  applies here as in forge-research: if you did not open the page, it is not a source.**
- **A de-facto standard derived from the code itself** — sometimes the honest answer is
  "there is no documented standard; here is what the code does most often." Say so
  explicitly and derive it by counting, not by picking a favourite.

Then state the **scope**: which directories, which file types, what you are deliberately
not looking at. An audit that expands to the whole codebase mid-run stops being decidable.

## Never infer "not built" from a missing file

**The absence of a `kanban.md`, a `build-log.md`, or any other artifact is not evidence
that a feature is unbuilt.** Plenty of shipped work never passed through this pipeline at
all — built directly, built in another repo, or built before the pipeline existed.

So before describing anything as pending, unplanned, or not yet built, check the project's
actual record of what shipped: a `CHANGELOG.md`, release notes, git history, or an archive
folder such as `docs/forge/shipped/`. **Name which one you checked.** If you cannot
establish it either way, write "could not confirm whether this is already built" rather
than guessing.

Guessing wrong in this direction re-plans work that already exists, which is the most
expensive mistake available to this pipeline — and the one most likely to go unnoticed
until someone starts building.

## Step 2: Count, don't sample

The value of an audit over a spot-check is completeness within scope.

- **Enumerate exhaustively inside the scope.** Use grep/ast tooling rather than reading
  selectively, and say which command produced the list so someone can re-run it.
- **Cite `file:line` for every instance.** A finding without a location is a rumour.
- **Report the distribution, not just the deviations.** "Ten distinct easing behaviours
  where the system documents three, and the delete-only curve is used 13 times, making it
  the de-facto default" is worth ten times "easing is inconsistent." The numbers are what
  make the recommendation arguable.
- **List what's already correct.** Cases that conform are load-bearing evidence: they show
  the standard is achievable in this codebase, and they stop a reader assuming the whole
  surface is broken.
- **Flag the special cases.** Places where the deviation is deliberate and right. An audit
  that doesn't distinguish drift from intent will get its recommendations rejected
  wholesale.

## Step 3: Cost the moves

Findings without effort estimates are not decidable.

- Group findings into **coherent moves**, not per-instance fixes. "Consolidate to three
  documented curves" is a move; 13 separate line edits is a to-do list.
- For each move: the effort (rough hours or a size), the **blast radius** (how many files
  and which surfaces change), and the risk of doing it.
- Where there's a real choice, present **costed options** — "Option A: a shared `Field`
  wrapper, ~6h, touches 12 call sites, one new primitive. Option B: fix each site in
  place, ~3h, no new abstraction, drift returns within a quarter."
- Include an explicit **"not recommended"** list: things you considered and are arguing
  against, with the reason. This is often the most useful section, because it closes
  options that would otherwise resurface every time someone reads the audit.

## Step 4: Write `audit.md`

```markdown
# Audit: [What was surveyed]

## Standard & scope
What this is measured against, with sources and quoted criteria. What is in scope, what is
explicitly not, and the commands that produced the file list.

## Census
The distribution: counts, groupings, and what the de-facto current state actually is.
Tables work well here.

## Conforming today
What already meets the standard, with locations. Evidence the bar is reachable.

## Deviations
Each with `file:line`, what the standard says, what the code does, and the user-visible
consequence if any. Severity from the user's perspective, not from the tidiness
perspective.

## Deliberate exceptions
Deviations that are correct in context, and why.

## Recommended moves (ranked)
Each: what to do, effort, blast radius, risk, and what it buys. Ranked by value per hour.
Where there's a genuine choice, costed options side by side.

## Not recommended
What you considered and are arguing against, with reasons.

## What I could not check
Tooling limits, dynamic behavior you couldn't enumerate statically, anything outside scope
that probably matters. Name it even when it weakens the audit.

## Decision & next step
**Mandatory.** A concrete recommendation — not "decision needed" — naming which move to
take first and which Forge stage picks it up. See below.
```

## Step 5: Hand it to the pipeline — this is not optional

An audit is an input, not a deliverable. Before you finish, convert the top-ranked move
into the next stage:

- **If the move is a judgement call** the user should weigh (which option, whether the
  drift matters), recommend one and hand off to **forge-idea** to pressure-test it.
- **If the move is clear and the user agrees**, hand off to **forge-prd** to spec it, or
  — for genuinely mechanical work with no gap between *what* and *how* — straight to
  **forge-kanban**.
- **If the honest answer is "not worth doing now,"** say that plainly and close the audit.
  That is a legitimate outcome and a better one than an open proposal.

End your reply to the user with a single recommended next action, not a menu. If the audit
sits unactioned for more than a few days it will go stale — the code moves — and someone
will have to redo the census. Say so.

## Staying in your lane

- **Read-only.** No fixes, no refactors, no "I tidied one while I was in there."
- **No implementation code.** Not even a sketch of the shared component you're
  recommending. Describe its responsibility and its call sites; let forge-build design it.
- **Not a feature review.** Auditing one feature after it's built is forge-qa's job. This
  skill cuts *across* features against a single standard.
- **Not a technical investigation.** "Which library should we use" is forge-research.
- **Don't audit what nobody asked about.** Scope creep in an audit is invisible until the
  document is too long to act on.
