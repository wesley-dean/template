# Architecture decisions

## ADR-000: Capability Scope, Epistemic Honesty, and Separation of Concerns

The foundational ADR governs the conduct of reasoning and assistance in
projects that adopt the template.  It prioritizes accuracy and evidence over
agreement or convenience, and requires explicit boundaries around capabilities.
It also establishes separation of concerns as a correctness property.
See [ADR-000](adr/ADR-000-capability-scope-and-epistemic-honesty.md).

## ADR-001: Distribute repository rulesets with the template

The template includes three portable JSON recipes targeting the destination
repository's default branch without source repository identifiers.
Administrators install the baseline protections and enable the separate
test-gate recipe after the expected check is available.  GitHub settings
remain distinct from the files, and no privileged provisioning credential
is embedded in the template.
See [ADR-001](adr/ADR-001-distribute-repository-rulesets.md).
