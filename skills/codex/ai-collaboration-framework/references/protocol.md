# Protocol Reference

The normative public standard lives in:

- `standard/zh-CN.md`
- `standard/en-US.md`

This file is an operational index for the Codex skill, not a second copy of the standard.

## Load the Standard When

- The user asks about rule details or rationale.
- A change could affect lifecycle, roles, versioning, acceptance, or governance.
- You are upgrading or accepting the framework itself with `升级 skill` / `Upgrade skill` or `验收 skill` / `Accept skill`.

## Operational Summary

- Lifecycle: Draft -> Review -> Candidate -> Approved -> Published -> Archived.
- Review levels: A blocks, B may block by Owner decision, C never blocks acceptance.
- Upgrade mode creates a Candidate and Collaboration Token.
- Acceptance mode checks only A-level and must-fix B-level issues.
- Three passing acceptance rounds recommend Owner final choice; they do not publish automatically.
- Framework self-upgrade starts from the public version line, such as v1.0 -> v1.1 Candidate.
- Framework self-acceptance uses `验收 skill` / `Accept skill`, checks the minimum framework surface, and outputs the Acceptance Token in chat by default.
- User assets keep their own version lines and do not inherit the framework version.
