# AI Collaboration Framework v1.0

AI Collaboration Framework is an open framework for human-AI collaborative knowledge work. It is model-neutral, tool-neutral, and domain-neutral. Its purpose is to help different AI systems work on the same knowledge asset with stable roles, traceable judgments, and a clear stopping point.

## 1. Core Principles

1. AI collaboration is not about producing more versions. It is about making judgment clearer.
2. Final content must serve the asset goal, boundary, and real use context.
3. Models can change, roles can rotate, but the workflow should remain stable.
4. Upgrade mode and acceptance mode must stay separate.
5. The public framework starts at v1.0. Future framework upgrades use v1.1, v1.2, and so on.

## 2. Roles

- Owner: human decision maker responsible for goals, boundaries, and final choices.
- Reviewer: finds issues and classifies them as A/B/C.
- Editor: makes scoped changes and produces a Candidate.
- Critic: pressure-tests the Candidate for risks, contradictions, and omissions.
- Approver: human approver who decides whether a Candidate becomes Published.

Owner and Approver must be human. AI may act as Reviewer, Editor, or Critic, and may advise the Owner, but cannot replace final human approval.

## 3. Lifecycle

- Draft: initial asset.
- Review: under structured review.
- Candidate: upgraded version waiting for decision.
- Approved: accepted by a human approver.
- Published: active version for the intended audience.
- Archived: no longer active.

Candidate, Approved, and Published must be recorded separately.

## 4. A/B/C Review Levels

- A-level: blocker. Logical error, structural gap, factual issue, goal deviation, state/version inconsistency, or serious risk. Must fix.
- B-level: important issue. Ambiguity, weak execution, confusing structure, or insufficient support. Owner decides whether it blocks.
- C-level: optional improvement. Style, wording, formatting, or minor clarity. Never blocks acceptance.

Acceptance mode only handles A-level blockers and must-fix B-level issues.

## 5. Commands

### Upgrade This File

Upgrade the user-provided knowledge asset. Produce a Candidate and a Collaboration Token. Do not upgrade the framework itself.

### Accept This File

Validate the user-provided Candidate. Do not add new sections, concepts, or stylistic expansions. Produce or write an Acceptance Token.

### Upgrade Skill

Upgrade AI Collaboration Framework or its skill implementation. Continue from the public version line, such as v1.0 -> v1.1 Candidate. This is the only command that upgrades the framework itself.

### Accept Skill

Accept AI Collaboration Framework or its skill implementation. Do not add new sections, concepts, or stylistic expansions. Check only A-level blockers and must-fix B-level issues in the framework or skill.

## 6. Proposed Content Rule

New angles, concepts, or sections start as Proposed. A later AI must decide whether they fit the asset. If two independent reviewers reject a proposal, archive it and do not re-raise it without new evidence.

## 7. Issue Thread Rule

Maintain one thread per issue. Each AI keeps one current judgment in that thread. If convinced by later reasoning, update the judgment instead of creating parallel debate.

## 8. Three-Round Acceptance

If three valid acceptance rounds confirm zero A-level issues and zero must-fix B-level issues, the AI should recommend stopping Candidate iteration and submit the asset to the Owner for final choice:

- Publish.
- Fix specified blockers.
- Keep as Candidate.

Three-round acceptance does not publish automatically. Published requires explicit human confirmation.

## 9. Versioning

AI Collaboration Framework starts at v1.0. User assets keep their own version lines and do not inherit the framework version.

Recommended file naming:

```text
{asset-name}_v1.0.md
{asset-name}_v1.1.md
```

Collaboration state, roles, acceptance records, and tokens should be stored inside the asset or companion records, not in noisy filenames.

## 10. Tokens

Each upgrade round should produce a Collaboration Token. Each acceptance round should produce an Acceptance Token. Tokens may be stored inside the asset or in companion token files. If the AI cannot reliably edit the file, output copyable text in chat.

In an Acceptance Token, Published Baseline means the Published version explicitly approved by the Owner or Approver and active for the intended audience. If no Published version exists yet, write `none`. Draft, Review, or Candidate versions should not be used as the Published Baseline; mention the source draft in Non-blocking Notes when useful.
