# Claude Code skills: `prompt-guide` + `code-tags`

Two production-tested [Claude Code](https://claude.com/claude-code) skills, extracted from a
real Text-to-SQL agent codebase and de-identified for reuse.

> **Content language: Russian.** The skill bodies, rubrics and templates are written in
> Russian; the methodology, the XML skeletons and the tag grammar are language-agnostic and
> work on English codebases and English prompts. Trigger descriptions are bilingual.

| Skill | What it does |
|---|---|
| **`prompt-guide`** | Reviews and authors LLM system prompts using a belief-state / semantic-interference methodology: rule map, 8-dimension rubric, severity-graded findings, and task-typed prompt skeletons (deterministic generator / search task / ReAct-MCP agent). |
| **`code-tags`** | A greppable annotation grammar: long-lived `AI` notes in code (`KEYPOINT`, `WHY`, `DEBT`, `ASSUMPTION`, …) and temporary `CR` review threads where **`Q` (a question) is strictly not `FIX` (a change request)**. Includes a merge gate and IDE wiring. |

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

---

## Install

Copy either or both skill directories into your skills folder:

```bash
git clone https://github.com/<you>/claude-skills-public.git
cp -r claude-skills-public/skills/prompt-guide ~/.claude/skills/      # personal, all projects
cp -r claude-skills-public/skills/code-tags    .claude/skills/        # or per-project
```

Then invoke as `/prompt-guide` / `/code-tags`, or just describe the task — the `description`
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
