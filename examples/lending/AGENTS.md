# Home-loan lending — agent rules

<!-- Generated from dna-codes-platform. Do not edit here: the next sync overwrites it. -->

Before you change lending permissions, approval thresholds, application status transitions or underwriting validation, use the DNA MCP tools (`design-read`, `design-write`, `run-read`, `run-write`).

- Read the DNA in `dna/` first. It is the source of these rules, not the code.
- Do not guess a business rule. If the DNA does not say, ask.
- Report each mismatch between the code and the DNA, and cite the DNA document.
- `design-write` with dryRun writes nothing, so use it freely on drafts. Call it without dryRun only when a person asks to save.
- To work inside the business, read what waits on you with `run-read`, and act with `run-write`.
- When a result says `needs_claim`, a person must claim the organization. Hand the link to them.
