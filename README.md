# Claude Code skills: `prompt-guide`, `code-tags`, `unit-testing`, `vertica-queries`, `wiki-maintainer`

Five production-tested [Claude Code](https://claude.com/claude-code) skills, extracted from
a real Text-to-SQL agent codebase and from an LLM agent workshop, de-identified for reuse.

> **Content language: Russian.** The skill bodies, rubrics and templates are written in
> Russian; the methodology, the XML skeletons and the tag grammar are language-agnostic and
> work on English codebases and English prompts. Trigger descriptions are bilingual.

| Skill | What it does |
|---|---|
| **`prompt-guide`** | Reviews and authors LLM system prompts using a belief-state / semantic-interference methodology: rule map, 8-dimension rubric, severity-graded findings, and task-typed prompt skeletons (deterministic generator / search task / ReAct-MCP agent). |
| **`code-tags`** | A greppable annotation grammar: long-lived `AI` notes in code (`KEYPOINT`, `WHY`, `DEBT`, `ASSUMPTION`, …) and temporary `CR` review threads where **`Q` (a question) is strictly not `FIX` (a change request)**. Includes a merge gate and IDE wiring. |
| **`unit-testing`** | Writes unit tests against a `U1–U6` rubric — surface map before code, behavioural asserts, an edge-case taxonomy indexed *by input type*, and a coverage self-review over your own diff. |
| **`vertica-queries`** | Query discipline for a **shared production Vertica cluster**: mandatory partition filters, why `LIMIT` doesn't bound work, per-plan memory budgets, catalog-first fact finding, dialect traps. Narrow audience, high stakes. |
| **`wiki-maintainer`** | Runs a markdown knowledge base as a pipeline — *change spec → pages → acceptance* — with a subagent review gate, human confirmation, and run state on disk (`.workshop/<run>/`), so a run survives a session restart and resumes mid-phase. Compiled from a workshop pipeline, not hand-written. |

---

## `prompt-guide` — what makes it different

Most prompt-review advice is taste. This skill grades against mechanisms, and every finding
names the mechanism it violates:

- **Belief state.** A prompt is a sequence of observations moving the model's belief
  distribution over the hidden task state. Consequence: reference data goes *before* the
  question (causal attention), user input goes last.
- **Curse of instructions.** Prompt-level accuracy ≈ (per-instruction accuracy)^n. At 10
  simultaneous rules even frontier models land at 0.2–0.5 (ManyIFEval). Consequence: a hard
  budget of **≤4 active rules per generation block**, enforced by an explicit *rule map*
  (which rule is live in which output block) — the main analytical artifact of a review.
- **Semantic interference.** A rule without a trigger is live everywhere and leaks across
  blocks. Consequence: every rule is `IF X → THEN Y`, scoped to an XML section, with an
  explicit negative case.
- **Superposition and collapse.** A generated token irreversibly fixes a path. Consequence:
  search tasks (debugging, planning) get *delayed collapse* (≥3–5 hypotheses before choosing);
  deterministic tasks (SQL, formatting) get *early explicit collapse* (intent → result).

Two modes: **REVIEW** (audit → scoreboard + findings with mechanism and rewritten fragment)
and **AUTHOR** (build or refactor a prompt from a task-typed skeleton + self-check).

It also fires on rule text that reaches the model **from data files** — YAML/JSON rule sets,
column descriptions, tool descriptions in configs, few-shot examples. Those are prompt
fragments, not data, and the same rules apply.

Sources and exact numbers live in `skills/prompt-guide/references/prompt_guide.md`, with the
caveats kept intact: the theory transfer from train-time to prompt-time is an engineering
analogy, not a proven equivalence.

## `code-tags` — what makes it different

The one thing it insists on: in review, **"I'm asking" and "I'm requiring" are different
speech acts**, and collapsing them is the most common review failure. Unsure → `CR Q:`.
Sure and requiring a change → `CR FIX:`.

```
# AI🔴p3 SEC @alice (blocking) t:#412: request body is logged whole — PII leaks into log storage
# AI🟠p2 KEYPOINT @alice: the only place payment strategy is chosen — all checkout routing hangs here
# CR🟠p2 Q @bob: why fall back to sqlite instead of raising? deliberate or overlooked?
#   ↳ deliberate: local dev without postgres. Added an AI🔵 WHY next to it.   ✅
```

Weight is an emoji **plus** an ASCII twin (`🔴p3`) so humans scan and CI greps. Owners are
mandatory on `p3`/`p2` — an unowned tag rots. Merge gate: `rg "CR" -l` is empty and no open
`p3`.

## `unit-testing` — what makes it different

Coverage tools tell you which *lines* ran. This skill is about whether a test would actually
fail on a regression, and it is opinionated in three places:

- **A surface map before the first test.** List the changed functions, branches and
  error-paths first (`U1`); tests are written against the map, not by feel. Everything else
  in the rubric hangs off that list.
- **An edge-case taxonomy indexed by input type, not by virtue.** You look up "this function
  takes a possibly-empty collection / a date / LLM JSON / a YAML config" and get the classes
  that actually bite: `"0 rows"` matching inside `"20 rows"`; `""` / `None` / `[]` /
  whitespace being four different contract outcomes; `set` iteration order cemented by an
  assert (green locally, flaky across processes — and the real defect is the missing
  tie-break in the *function*); a string where a list was expected, iterating character by
  character. Every class came from a production incident.
- **Not-coverage is named explicitly.** A test that transits through the code without
  asserting its effect is not coverage (`U2`). A tautological assert, a type-only assert,
  and `assert_called_once` on a private mock are defects (`U3`) — they pass under any
  behaviour. `bad.md` shows four such tests, each graded in the rubric's finding format.

Then a self-review pass over your own diff (`U1–U6`, severity `p3…p0`, one-line findings)
before you call the task done — advisory, but reported to the user.

The `p3/p2/p1/p0` weights are the same ones `code-tags` uses, so a coverage finding drops
into the code as a `CR🟠p2 FIX …` thread without translation.

## `vertica-queries` — what makes it different

Every rule in it was earned by breaking something on a live cluster shared with production
jobs. It is the narrowest skill here — Vertica 9.x only — and the most expensive one to
learn the hard way:

- **`LIMIT` bounds the output, not the work.** `SELECT DISTINCT col … LIMIT 20` builds the
  full distinct set first; `ORDER BY … LIMIT 200` on a partitioned table reads the head of
  *every* partition and merges them. One such query hung a cluster that was still recovering
  after the session was killed.
- **Memory is reserved for the whole plan, not per branch.** Thirteen `GROUP BY` branches in
  one `UNION ALL` requested 65 GB against a 64 GB cap and were rejected outright. "One query
  instead of many" is row-store intuition; in a column store it inverts.
- **Catalog before data.** Columns, types, partitioning, projection sort order, partition
  ranges and view definitions all come from `v_catalog` / `v_monitor` at zero scan cost — a
  table of exactly which system view answers which question, with the field-name traps
  (`table_column_name`, not `column_name`).
- **Cost is not visible in the syntax.** Three separate misjudgements "by the look of the
  SQL" are documented; `EXPLAIN` is free and settles it.

Plus the dialect traps that cost real debugging time: no `strftime`, no `NULLS LAST` in 9.3,
identifiers that cannot be parameterized, type strings that arrive with parameters (so
`'int' in 'interval'` is a real bug), aliases silently lower-cased, and `NULL` arriving as
`float('nan')` — which is truthy and survives an `is not None` check.

Adapt the example table names and the partition-key convention (`day`) to your warehouse;
everything else is cluster-generic.

---

## `wiki-maintainer` — what makes it different

It is not a "write me a wiki page" prompt. It is a **compiled pipeline**: the same phase
graph, review checklists and gate arithmetic that a Python workshop engine runs, emitted as
markdown phases that the agent executes itself. Two consequences:

- **State lives on disk, not in the context window.** `.workshop/<run>/state.json` is the
  single source of truth for the current phase; artifacts are versioned (`v1.xml`, `v2.xml`)
  with a `derived_from` link to their input. Restart the session mid-run and the agent reads
  the state back and continues from the same phase — resume is not a mode, it is the normal
  entry path.
- **The gate is counted, not eyeballed.** Review runs in a *subagent* that sees the artifact
  and its checklist but not how the artifact was written. Findings use a fixed severity
  format, and the score is written out (`p3=0 p2=1 p1=3 → FAIL`) before any decision. A FAIL
  returns the phase to RUNNING with the findings attached, and the version increments.

Human confirmation is explicit: `hitl: required` phases are confirmed by a person even in
autopilot mode — here, because a page written without source material is marked `unverified`
and only a human can clear it.

The skill ships a snapshot of the source wiki under `references/` as a *sample* of structure
and methodology. Where it writes is a separate thing: the target wiki profile (root, index
files, conventions file) is collected in phase 0 and stored in the run state, so the skill
can maintain a knowledge base whose conventions differ from the sample's.

---

## Install

Copy the skill directories you want into your skills folder:

```bash
git clone https://github.com/<you>/claude-skills-public.git
cp -r claude-skills-public/skills/prompt-guide ~/.claude/skills/      # personal, all projects
cp -r claude-skills-public/skills/code-tags    .claude/skills/        # or per-project
cp -r claude-skills-public/skills/unit-testing .claude/skills/
cp -r claude-skills-public/skills/vertica-queries .claude/skills/   # only if you run Vertica
cp -r claude-skills-public/skills/wiki-maintainer  .claude/skills/
```

Then invoke as `/prompt-guide` / `/code-tags` / `/unit-testing` / `/vertica-queries` / `/wiki-maintainer`, or just describe the task — the `description`
frontmatter carries the triggers, so Claude picks the skill up on its own.

The repo also ships a `.claude-plugin/plugin.json`, so it can be consumed as a Claude Code
plugin if you wire it into a marketplace.

## Adopting `code-tags` in a project

The skill is the working minimum; the full grammar is in
`skills/code-tags/references/conventions.md`. For a team, copy that file to `CONVENTIONS.md`
at your repo root, adapt owners and ticket format, and add the merge gate to CI:

```bash
rg "p3" -g "*.py" && echo "unresolved blockers"
rg "CR" -l && echo "review threads left in the tree"
```

## License

MIT — see `LICENSE`. The methodology references third-party research (Shai et al.,
Coconut/Hao et al., Harada et al., Anthropic docs); citations and caveats are preserved in
`prompt_guide.md`.
