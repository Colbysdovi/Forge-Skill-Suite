# Forge Skill Suite

A pipeline of seven Claude skills that takes a rough idea to shipped code — with a gate at
every handoff where a human decides whether to continue — plus one standalone teaching
skill for the moments you need to understand something before you can build it.

Forge exists because the expensive mistakes in software happen early and quietly: an idea
nobody challenged, a library nobody verified, a requirement that vanished between the spec
and the ticket. Each skill in this suite owns one stage, produces one artifact, and hands
off to the next by exact filename. Every stage is allowed — and in places required — to stop
the line.

---

## Install

**Option A — the bundles.** Each `.skill` file in `bundles/` is a zip archive containing a
single `SKILL.md`. Open one in Claude and save it when prompted.

**Option B — the source.** Copy the folders in `skills/` into your skills directory:

```
skills/forge-idea/SKILL.md
skills/forge-research/SKILL.md
skills/forge-prd/SKILL.md
skills/forge-kanban/SKILL.md
skills/forge-build/SKILL.md
skills/forge-qa/SKILL.md
skills/forge-audit/SKILL.md
skills/forge-explain/SKILL.md
```

They're plain markdown with YAML frontmatter — no dependencies, no scripts, nothing to
build — except `forge-explain`, which also carries a `references/` folder that must travel
with it. Install all eight or just the stages you want; each one degrades gracefully when its
upstream artifact is missing.

---

## The eight skills

| Skill | What it does | Writes | Refuses to |
|---|---|---|---|
| **forge-idea** | Attacks a rough idea, hunts for the cheaper or sharper version, and reaches a verdict | `idea-brief.md` *(optional — it asks)* | Write the spec, choose a stack, write code |
| **forge-research** | Investigates a specific technical unknown against real docs and real code, ending in Go/No-Go | `research.md` | Write production code, decide product questions |
| **forge-prd** | Turns a validated idea into requirements a developer or agent can build from | `prd.md` | Name files, pick libraries, write schemas |
| **forge-kanban** | Decomposes the spec into small tickets with a verified dependency graph | `kanban.md` | Write code, ticket the pipeline's own stages |
| **forge-build** | Executes tickets in dependency order, verifying each against its Definition of Done | code, `build-log.md` | Mark anything Done on an unmet DoD, archive docs unasked |
| **forge-qa** | Audits the result and writes a validation plan a human can run | `qa-plan.md` | Touch the code, or run the plan itself |
| **forge-audit** | Surveys an existing codebase against a stated standard *(alternate entry point)* | `audit.md` | Change code, end on "decision needed" |
| **forge-explain** | Teaches a concept — top-level answer first, deep dives only where you ask, then checks it landed *(standalone)* | nothing, by default | Dump every layer at once, repeat itself slower, ask "does that make sense?" |

Everything for one feature lives in `docs/forge/<slug>/`. The folder carries identity, the
filename carries type — that's what lets each stage find its upstream artifact by exact
name rather than guessing.

**`forge-explain` is the exception, deliberately.** It writes no artifact, sits behind no
gate, and hands off to nothing. Its first answer is always one short paragraph plus a menu
of deeper branches — never the full explanation — and it goes deep one branch at a time. It carries the `forge-` prefix because it belongs to the
same family and shares the same instincts — calibrate before acting, verify instead of
assuming, change approach rather than repeat — but it is a teaching skill, not a stage.
Reach for it at any point, or on its own.

---

## The flow

Two ways in. Three gates where you decide, not the model. One loop back. And one skill
sitting outside the whole thing, reachable whenever the blocker is understanding rather
than work.

```mermaid
flowchart TD
    A1(["I have an idea"]) --> IDEA
    A2(["I have a codebase<br/>that has drifted"]) --> AUDIT

    AUDIT["forge-audit<br/>writes audit.md"]
    AUDIT --> AD{"What does the<br/>top-ranked move need?"}
    AD -->|"a judgement call"| IDEA
    AD -->|"clear and agreed"| PRD
    AD -->|"not worth doing"| STOP1(["Close the audit<br/>and say so"])

    IDEA["forge-idea<br/>critiques the idea"]
    IDEA --> V{"Verdict"}
    V -->|"Don't build this"| STOP2(["Stop<br/>reason recorded"])
    V -->|"Don't build yet"| SPIKE
    V -->|"Build as described<br/>smaller / different"| G1{{"GATE 1<br/>write a brief, or not?"}}
    G1 -->|"write nothing"| STOP5(["Nothing written<br/>thinking out loud"])
    G1 -->|"write it"| BRIEF["idea-brief.md"]
    G1 -->|"skip the file<br/>verdict + risks<br/>handed over out loud"| Q1
    BRIEF --> Q1{"Kill condition<br/>needs testing?"}
    Q1 -->|"yes"| RES
    Q1 -->|"no"| PRD

    RES["forge-research<br/>writes research.md"]
    RES --> GNG{"Go / No-Go"}
    GNG -->|"No-Go"| STOP3(["Stop or reframe<br/>back to forge-idea"])
    GNG -->|"needs live proof"| SPIKE
    GNG -->|"Go<br/>Go with conditions"| G2{{"GATE 2<br/>you accept the call"}}
    G2 --> PRD

    SPIKE[/"Spike<br/>you run it by hand"/]
    SPIKE --> RES

    PRD["forge-prd<br/>writes prd.md"]
    PRD --> T{"Triage:<br/>build this now?"}
    T -->|"park it"| SHELF(["Shelved<br/>named, not planned"])
    T -->|"now"| KAN

    KAN["forge-kanban<br/>writes kanban.md"]
    KAN --> BUILD

    BUILD["forge-build<br/>writes code + build-log.md"]
    BUILD --> DOD{"Every Definition<br/>of Done met?"}
    DOD -->|"blocked"| STOP4(["Report it<br/>never mark Done"])
    DOD -->|"yes"| QA

    QA["forge-qa<br/>writes qa-plan.md"]
    QA --> CONF{"Confidence score<br/>+ known issues"}
    CONF -->|"issues to fix"| BUILD
    CONF -->|"looks solid"| G3{{"GATE 3<br/>you run the QA plan"}}
    G3 --> SHIP(["Ship"])

    classDef skill fill:#1f2937,stroke:#0f172a,stroke-width:2px,color:#f9fafb
    classDef gate fill:#fef3c7,stroke:#b45309,stroke-width:2px,color:#78350f
    classDef stop fill:#fee2e2,stroke:#b91c1c,stroke-width:1.5px,color:#7f1d1d
    classDef entry fill:#e0f2fe,stroke:#0369a1,stroke-width:1.5px,color:#0c4a6e
    classDef manual fill:#ede9fe,stroke:#6d28d9,stroke-width:1.5px,color:#4c1d95
    classDef artifact fill:#f1f5f9,stroke:#475569,stroke-width:1.5px,color:#1e293b

    class AUDIT,IDEA,RES,PRD,KAN,BUILD,QA skill
    class G1,G2,G3 gate
    class STOP1,STOP2,STOP3,STOP4,STOP5,SHELF stop
    class BRIEF artifact
    class A1,A2,SHIP entry
    class SPIKE manual
```

*Rendered copies: [`forge-flow.png`](forge-flow.png) · [`forge-flow.svg`](forge-flow.svg) ·
source in [`flow.mmd`](flow.mmd)*

### The decision points

**forge-idea → Verdict.** The skill must end on exactly one of five calls: *build as
described*, *build the smaller version*, *build something different*, *don't build this
yet*, *don't build this*. It's a recommendation, not a decision — you overrule it freely —
but it isn't allowed to hedge its way out of taking a position.

**GATE 1 — write a brief, or not?** Not every conversation deserves a file. After the
verdict, forge-idea asks which you want: write `idea-brief.md`, skip it and go straight to
the spec, or write nothing at all because this was thinking out loud. It recommends one and
explains why, but it never files a brief unasked.

If you skip the file, the critique still has to survive — so the skill hands the verdict,
kill condition, scope and risks over out loud, and forge-prd consumes that spoken block
exactly as it would a brief. What the gate really enforces is the pause: a brief and a spec
must never land in the same breath, because then there was no moment where you could say
"actually, no."

**Kill condition → research or straight through.** Every full critique names one *kill
condition*: the fact that, if true, means don't build this as described. If testing it is
cheap, that's a research question or a spike. If there isn't one, the work is low-stakes and
goes straight to the spec.

**forge-research → Go / No-Go.** The verdict section must open with exactly `Go`, `No-Go`,
or `Go, with conditions`. No substituted vocabulary. If a question can only be answered by
running code, research scopes a **spike** and hands it back rather than quietly building
something.

**GATE 2 — you accept the call.** Research de-risks a decision; it doesn't authorize a
build.

**forge-prd → Triage.** Before pointing at the planning stage, the spec stage counts how
many specs are already written and unplanned, recommends an order, and names what's parked.
A shelf of finished-looking specs that nothing will execute is waste that looks like
progress.

**forge-build → Definition of Done.** A ticket is Done only when every DoD item is
demonstrably met, with the command or observation recorded in the build log. If the
verification method differs from the one the DoD names, the DoD is *not* met. A truthfully
blocked ticket is recoverable; a falsely completed one corrupts everything built on top of
it.

**forge-qa → Confidence + known issues, then GATE 3.** QA writes the validation plan; you
run it. It's read-only and it isn't allowed to execute the journeys and report a pass.
Issues loop back to the build stage with the known-issues list as the work.

---

## Design principles

These skills are opinionated in specific ways, and the constraints are the point.

**Artifacts are offered, not imposed.** The idea stage asks before writing anything; a
folder filling with briefs for conversations that went nowhere is its own kind of noise.
Where a file is skipped, the content is handed forward in conversation instead of lost.

**The project's conventions beat the skill's defaults.** Every pipeline stage looks for a
`README.md` or `CONVENTIONS.md` in `docs/forge/` before reading or writing anything, and
defers to it on where files live and what they're called. A project that has chosen flat
filenames, a different folder, or its own definition of "shipped" keeps that choice. What a
project may *not* override is which sections an artifact contains, or the gates — those are
the contract the next stage reads.

**Absence is never evidence.** No stage may conclude a feature is unbuilt because a
`kanban.md` or `build-log.md` is missing. Plenty of shipped work never went through a
pipeline. Before calling anything pending, a stage checks the project's real record of what
shipped — changelog, release notes, git history, archive folder — and names which one it
checked, or says plainly that it could not confirm. Re-planning work that already exists is
the most expensive mistake this pipeline can make, and the one least likely to be noticed.

**One skill, one artifact.** No stage writes another stage's document. Two skills producing
the same artifact from different templates is the fastest way to break the contract that
downstream stages depend on.

**Instructions beat exhortation.** "Be rigorous" produces nothing; "the first line of this
section must be exactly one of `Go` / `No-Go` / `Go, with conditions`" produces rigor. Where
these skills care about an outcome, they specify a mechanism rather than an aspiration.

**Verify, don't recall.** Any claim about a third party — a version number, a rate limit, a
licence, a release date — must trace to a page actually opened in that session, cited with a
verbatim quote. If the page wasn't opened, it isn't a source.

**Altitude discipline.** The spec says *what* and *why*; the build decides *how*. The ban on
code in a PRD is about syntax, not formatting — a backticked fragment counts as much as a
fenced block.

**Nothing binding hides in a note.** Non-functional requirements and edge cases have to land
on a ticket's Definition of Done. A requirement that exists in the spec but on no ticket has
been silently deleted, and nobody finds out until production.

**Requirements survive the handoffs.** Risks raised at the idea stage must reappear as a
story, a failure-handling rule, a constraint, or a logged gap. Carry the risk, not its
vocabulary — restate it as the requirement it implies rather than copying file and component
names forward.

**State facts once.** Each artifact owns its facts and references the others rather than
restating them. When a fact changes, the artifacts that asserted it get corrected or stamped
as superseded.

**Calibrate to stakes.** A change reversible in an afternoon gets a three-section brief and
one sharp question. A week of work, or anything touching data, gets the full treatment.
Running the full gauntlet on trivial work is how a process gets ignored for the things that
actually need it.

---

## Using it

Say what you want in plain language; the skills trigger on intent, not on their own names.

- *"I've got an idea for..."* → **forge-idea**
- *"Is this feasible? Which library should we use?"* → **forge-research**
- *"Spec this out"* → **forge-prd**
- *"Break this into tickets"* → **forge-kanban**
- *"Build the backlog"* → **forge-build**
- *"Is this ready to ship?"* → **forge-qa**
- *"Where has our styling drifted?"* → **forge-audit**

You can enter at any stage and skip any optional one. The pipeline is a default, not a
cage — but each skill will tell you when you've skipped something it needed.

---

## Licence

MIT. See [LICENSE](LICENSE).
