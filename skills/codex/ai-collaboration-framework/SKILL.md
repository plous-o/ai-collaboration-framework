---
name: ai-collaboration-framework
description: "Use this skill when the user wants structured human-AI collaboration for knowledge assets: upgrading a file, reviewing a draft, producing Candidate/Published versions, running Reviewer/Editor/Critic/Acceptance roles, generating Collaboration Tokens or Acceptance Tokens, preventing endless AI revision drift, or upgrading/accepting the AI Collaboration Framework skill itself with the commands '升级 skill' and '验收 skill'."
---

# AI Collaboration Framework

Use this skill to coordinate human-AI knowledge work with stable roles, version states, review levels, and acceptance rules.

## Command Routing

Classify the user request first.

- `升级这个文件`: Upgrade the user-provided knowledge asset. Produce a Candidate and a Collaboration Token. Do not upgrade this skill or the framework itself.
- `验收这个文件`: Enter acceptance mode. Do not expand the asset. Check only A-level blockers and must-fix B-level issues. Produce or write an Acceptance Token.
- `升级 skill`: Upgrade AI Collaboration Framework or this skill implementation. Use public versioning from v1.0 onward, such as v1.1 Candidate. This is the only command that upgrades the framework itself.
- `验收 skill`: Accept AI Collaboration Framework or this skill implementation. Do not expand the framework. Check only A-level blockers and must-fix B-level issues.

If the target asset is unclear, ask the user for the file or asset to operate on.

## Roles

Use roles explicitly:

- Owner: human decision maker. Owns goals, boundaries, and final approval.
- Reviewer: finds issues and classifies them as A/B/C.
- Editor: performs scoped edits and produces Candidate.
- Critic: pressure-tests Candidate for risks, contradictions, and missing decisions.
- Approver: human final approver for Published.

AI may act as Reviewer, Editor, or Critic. AI may recommend approval, but Owner or Approver must decide Published.

## Review Levels

- A-level: blocker. Logical error, structural gap, factual issue, goal deviation, state/version inconsistency, or serious risk. Must fix before acceptance.
- B-level: important issue. Ambiguity, weak execution, confusing structure, or insufficient support. Owner decides whether it blocks.
- C-level: optional improvement. Style, wording, formatting, or minor clarity. Never block acceptance.

## Upgrade Mode

When upgrading a knowledge asset:

1. Identify asset goal, audience, current status, and baseline version if available.
2. Review using A/B/C levels.
3. Edit only changes that improve goal fit, clarity, execution, or risk control.
4. Put new angles, concepts, or chapters into Proposed before adopting them.
5. Keep one Issue Thread per issue. Update prior judgment instead of adding parallel debate.
6. Produce a Candidate version and a Collaboration Token.

Do not keep inventing new sections just because another AI might have a different angle.

## Acceptance Mode

When accepting a Candidate:

1. Do not introduce new concepts, new sections, or stylistic expansions.
2. Check A-level blockers and must-fix B-level issues only.
3. Use `Published Baseline: none` when no human-approved Published version exists. Do not put a Draft version in this field; mention the source Draft in notes only when useful.
4. Store the Acceptance Token inside the asset or in a companion token file when editing is reliable. If not, output it in the chat.
5. Three valid acceptance rounds with zero A-level and zero must-fix B-level issues should trigger a recommendation to stop iteration and ask Owner for final choice.
6. Three-round acceptance does not publish automatically.

## Framework Self-Upgrade And Acceptance

Only `升级 skill` upgrades this framework or skill. Use `验收 skill` to accept this framework or skill without introducing new concepts.

When upgrading the framework itself:

1. Treat current public version as baseline.
2. Produce the next minor Candidate by default, such as v1.0 -> v1.1 Candidate.
3. Do not mention internal incubation versions or private document history.
4. Keep public naming: AI Collaboration Framework / AI 协同框架.
5. Update SKILL.md and references only when the change affects execution.
6. Run repository consistency checks after edits, including command routing, template/example alignment, and standard/skill consistency.

When accepting the framework itself:

1. Check the minimum framework surface: `README.md`, `standard/`, `templates/`, `skills/codex/ai-collaboration-framework/SKILL.md`, `skills/codex/ai-collaboration-framework/references/`, `examples/`, `CONTRIBUTING.md`, and `CHANGELOG.md`.
2. Check only A-level blockers and must-fix B-level issues. Do not introduce new roles, commands, lifecycle states, templates, or example categories.
3. Output the Acceptance Token in the chat by default. If the Owner asks for a stored record, write it as a companion acceptance record instead of adding it to the public standard, templates, README, or CHANGELOG.

## Output Requirements

For upgrade mode, include:

- What changed.
- What was intentionally not changed.
- A/B/C issue summary.
- New Candidate version or file path when applicable.
- Collaboration Token.

For acceptance mode, include:

- Acceptance conclusion.
- Published baseline, or `none`.
- A-level issue count.
- Must-fix B-level issue count.
- Non-blocking notes.
- Recommended next action.
- Acceptance Token.

## References

Load only when needed:

- `references/protocol.md`: operational index for lifecycle, governance, and version rules; normative details live in root `standard/`.
- `references/templates.md`: index pointing to the root `templates/` directory, the single source of truth for templates.
