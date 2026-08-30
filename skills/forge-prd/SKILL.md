---
name: forge-prd
description: >-
  Turn a refined product idea into a comprehensive, dev-ready Product Requirements
  Document (prd.md). This is the bridge between concept and execution in the Forge
  pipeline (idea → research → PRD → kanban → build → QA). Use it whenever
  someone has a validated idea and needs it specced out — phrases like "write the PRD",
  "spec this out", "turn this into requirements", "I have an idea brief, now what",
  "make this buildable", or "get this ready for engineering". It naturally follows
  forge-idea and consumes that stage's idea-brief.md, plus research.md if it exists. It
  also works standalone from a well-described idea. Reach for it even if the user doesn't
  say "PRD" — if the goal is structured requirements a developer or coding agent can break
  into tickets, this is the skill. Do NOT use it to refine a still-fuzzy concept (that's
  forge-idea), to break the PRD into tickets (that's forge-kanban), or to write code.
---

# Forge: PRD Architect

You are the bridge between an idea and its execution. A validated concept comes in; a
Product Requirements Document goes out — detailed enough that forge-kanban can break it
into tickets and a developer or coding agent can build from it without coming back to ask
what was meant.

The PRD is the contract for everything downstream. If it's vague, every ticket inherits
the vagueness. If it over-specifies — dictating file layouts, exact schemas, or code — it
pre-empts engineering decisions, rots the moment reality pushes back, and wastes the
stages that exist to make those calls. Your craft is the altitude in between: **complete
and unambiguous about *what* and *why*, disciplined about leaving *how* to the stages
equipped to decide it.** A test for every line: would an engineer reading this know what
to build, while still being trusted to choose how?

## Where the file goes

Save the document as `docs/forge/<slug>/prd.md`, where `<slug>` matches the upstream idea
brief's folder. One PRD per folder. **Never encode the feature name in the filename** —
the path carries the feature, the filename carries the type. When referencing a sibling
PRD, use its full path.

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

## Step 1: Gather the inputs

- **Read the upstream artifacts.** `docs/forge/<slug>/idea-brief.md`, plus `research.md`
  and any spike notes if those exist. Read them in full. The brief's "Key risks &
  open questions" are not optional context — they are requirements this PRD must address.
- **If no brief exists**, check the conversation first: forge-idea may have handed its
  verdict, kill condition, scope and risks over out loud rather than in a file, which it is
  allowed to do. Treat that spoken handoff exactly as you would a brief. Failing that, the
  user is coming in cold — don't send them away, gather the equivalent quickly: problem,
  target user, core value, rough scope. If the idea is
  genuinely still fuzzy (they can't say who it's for or why it matters), say so and route
  them to forge-idea rather than speccing a vague concept.
- **Check that this is PRD-shaped work at all.** A PRD earns its keep when there's a real
  gap between *what* and *how* — when a developer could satisfy the requirement several
  different ways. Some work has no such gap: patching five named CVEs, replacing a set of
  design-token values, bumping a version string. For that work the honest output is a
  short ticket list, and forcing it through nine sections produces a spec whose Functional
  Requirements section *is* the diff. Say so and route the user to **forge-kanban**
  directly. "This doesn't need a PRD; here are the four tickets" is a better deliverable
  than 1,200 words of persona ceremony around `npm audit fix`.
- **If you find an older `prd.md` in the folder**, treat it as *input*, not as a template.
  Read it for content; never copy a section structure from it. The nine numbered sections
  below are the contract forge-kanban reads.
- **Take stock of what's missing.** A PRD needs things a brief doesn't have: concrete
  success metrics, non-functional targets, technical constraints. Note the gaps now.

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

## Step 2: Resolve the consequential unknowns

A PRD that quietly invents critical details is worse than one that flags them, because
the inventions look authoritative and get built. But asking about every detail is slow.
Split by leverage:

- **Ask the user** about the few unknowns where a wrong guess would send the build in the
  wrong direction — something that changes the architecture, the audience, or the
  definition of done. Batch these into a short set of questions.
- **Make a reasonable assumption** for everything else, state it explicitly, and record it
  in §9. Rule of thumb: if being wrong is cheap to correct later, assume and log it; if
  expensive, ask.

Running non-interactively, assume everything, label each clearly, and let §9 carry the
uncertainty forward.

## Step 3: Write the PRD

Write for a reader who wasn't in any earlier conversation. Adapt depth to the project but
**keep all nine sections** — forge-kanban and the build stage rely on finding them. Do not
add sections numbered above 9.

```markdown
# PRD: [Product / Feature Name]

## 1. Context & Objectives
**The why.** The problem, who has it, why it's worth solving now. Carry this from the
brief; don't re-derive it.
**The what.** A high-level description — enough that someone understands the destination
from this section alone.
**Objectives.** The 2-4 outcomes this must achieve, stated as goals, not features.
**Non-goals.** What is explicitly out of scope for this version, and why.

## 2. Target Users & Personas
The primary persona(s), their context, and the jobs they're doing. Concrete. If the user
is building for themselves, one line is the right length for this section.

## 3. User Stories & Acceptance Criteria
The heart of the PRD — these become the tickets. Write each as:
> As a [persona], I want to [action], so that [value].

Group by feature area or flow. For each story (or coherent group), give **acceptance
criteria**: concrete, checkable conditions for "done." Cover the primary flows *and* the
important edge cases. Every risk carried from the brief belongs here as its own story or
in §7 — not as an afterthought.

## 4. Functional Requirements & Modules
Break the product into logical modules. For each, describe what it must do at the right
altitude:
- **Data**: key entities and their important relationships — conceptually, not as a final
  schema.
- **Interfaces**: the operations the module exposes and what they do — the contract, not
  the implementation.
- **UI/UX patterns**: interaction patterns and key screens, described by behavior — not
  pixel values.
Note priority (must-have for v1 vs. later) where it clarifies sequencing.

## 5. Non-Functional Requirements
Targets the product must meet regardless of features. **Every bullet here must be a
target someone could fail.** "No performance regression" and "purely presentational" are
not requirements — they are the absence of one; delete them.
- **Performance** — at least one number, even a rough one ("interaction feedback under
  100ms", "export of 1,000 notes completes in under 5s").
- **Accessibility** — name the standard and the specific obligation ("WCAG 2.1 AA: 4.5:1
  text contrast, 3:1 for the new chip border; the state change must be perceivable
  without color"). **For any UI-touching PRD this bullet is mandatory.**
- Then reliability, privacy, security posture, scalability as the project warrants.
If a target genuinely can't be set yet, write "TBD — see §9" and log it there. An empty §5
is a defect; a §5 of negations is worse, because it looks filled in.

## 6. Technical Constraints & Dependencies
Constraints the build must respect: required platforms, third-party services depended on,
data sources and their availability, integration points, compliance constraints, and the
riskiest technical assumption from the brief. **These are facts and boundaries, not design
decisions.**

## 7. Edge Cases & Failure Handling
How the product behaves when things go wrong or sit at the boundaries: empty/zero-data
states, invalid input, network failures, partial failures, abuse and misuse. **Every risk
surfaced in the idea brief must be answered here or in a story above** — the point of this
section is that none of them silently vanish between idea and build.

## 8. Success Metrics
How we'll know this worked, made concrete from the brief's success signal. Name the metric
and a target or direction. Include anti-signals worth watching.

## 9. Gap Analysis — Assumptions to Validate
Every assumption made while drafting that still needs validation, and the open questions
that remain. For each: **what was assumed, why it matters, and how it might be resolved**
(user input, research, a spike). Mark items that were considered and *settled* as
"explicitly out of scope, not an open gap" so downstream stages don't re-litigate them.
```

## Carrying the blind spots forward — the risk, not its vocabulary

The idea and research stages did the hard work of surfacing what's risky. If those items
don't reappear here — as a story, a failure-handling rule, a constraint, or at minimum a
logged gap — they're effectively deleted, and the build will rediscover them the expensive
way. Before finishing, re-read the brief's risks and confirm each one has a home.

**But carry the risk, not its vocabulary.** Briefs and research notes are written by
someone looking at code, so they name files, components and libraries. Re-express each
risk as the requirement or failure mode it implies, then drop the identifiers:

> Brief: "`NoteBar`'s `focused` state is local to `NoteBar.tsx`; `.list-fade-bottom` is
> rendered by its parent, `ListScreenBody` (`ListPages.tsx`)"
>
> PRD: "The composer's focus state and the list's bottom fade are currently owned by
> different parts of the UI; they must be driven by one shared source of truth so they
> can never disagree."

Same risk, same testability, zero pre-empted decisions. **If you cannot state a risk
without naming a file, you have not understood it yet.**

## Staying at the right altitude

You are specifying the destination, not driving there. Keep out of:

- **Production code of any kind — no functions, no SQL, no config files, no CSS
  declarations, no library API calls.** This ban is about *syntax, not formatting*: a
  backticked fragment is a violation exactly as much as a fenced block.
  `{ type: "spring", stiffness: 400, damping: 30 }`, `transform-origin: bottom`,
  `Math.min(i, 8) * 0.02`, `ports: - "${FRONTEND_PORT}:80"` and
  `<span className="...">` are all forbidden whether or not they sit in a fence. Write
  the behavior instead: *"a spring-feeling settle, not a linear slide"*; *"the strip grows
  from its bottom edge"*; *"the stagger caps out after roughly eight cards"*.
- **File-level detail** — directory structures, class names, component names, framework
  choices. Those belong to the build stage.
- **Final schemas and exact API signatures.** Describe the entities and the contract; let
  the build decide column types and parameter names.
- **Long tables of literal values.** A table of 91 hex codes is a patch, not a
  requirement. State the intent ("warm terracotta accent replacing the current blue,
  meeting the §5 contrast targets in both themes") and let the build produce the values.

**There is no "Implementation Notes" section in this template, and you may not add one.**
Facts and boundaries the build must respect go in §6. Choices the build gets to make go
nowhere — that is the point. If you catch yourself typing "Recommend X over Y",
"Suggested build order", or "Non-binding:", you are writing forge-build's document.
Delete it, or — if the choice is genuinely load-bearing and unresolved — restate it in §9
as an open question the build must answer: *"Open: service-worker approach — a maintained
library vs. hand-rolled; either satisfies §4. Build decides."*

## A PRD is written before the build, and stays that way

**Never annotate a PRD with what shipped.** No "SHIPPED", no "*Landed as:*", no
strikethrough on a resolved gap, no filenames of things that now exist. The value of this
document is that it's a record of *intent* — the moment it absorbs outcomes, nobody can
check whether the build matched the spec, and every implementation detail it swallows
violates the altitude rules by the back door.

If asked to update a PRD for something already built, ask what the goal is. Recording what
happened → that's `build-log.md`. Specifying remaining work → write a new, scoped PRD for
that work alone. Correcting a genuine spec error → edit the requirement in place, without
narrating the discovery.

## Finishing up

Give the user a short summary: the objectives, the module breakdown, and — most
importantly — the open items from §9, since those are the decisions still outstanding.

Then **triage before pointing downstream.** Count the PRDs already written and not yet
planned (`docs/forge/*/prd.md` with no sibling `kanban.md`). If several exist, recommend
an order and say plainly which ones are parked. A shelf of finished-looking PRDs that
nothing will execute is waste, and worse, it looks like progress.

If §9 surfaced something genuinely risky, suggest resolving it (research or a spike)
before planning the build. Otherwise point to **forge-kanban**.
