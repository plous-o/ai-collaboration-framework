# Contributing

AI Collaboration Framework uses the framework itself for changes.

## Change Types

- Framework upgrade: use `升级 skill` / `Upgrade skill` and produce the next Candidate version, such as v1.1 Candidate.
- Asset upgrade: use `升级这个文件` / `Upgrade this file` for a specific target asset.
- Acceptance: use `验收这个文件` / `Accept this file` and do not introduce new concepts.

## Review Rules

Classify issues as A/B/C:

- A: blocker, must fix.
- B: important, Owner decides whether it blocks.
- C: optional, never blocks acceptance.

New roles, concepts, templates, or workflow sections must start as Proposed. If two independent reviewers reject a proposal, archive it instead of re-raising it.

## Template Rule

The root `templates/` directory is the single source of truth for token and role templates. Skill references may point to those files, but should not maintain divergent copies.

## Release Rule

Three passing acceptance rounds may recommend publication, but only a human Owner or Approver can mark a version Published.
