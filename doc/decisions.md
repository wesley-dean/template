# Architecture decisions

## ADR-000: Capability Scope, Epistemic Honesty, and Separation of Concerns

The foundational ADR governs the conduct of reasoning and assistance in
projects that adopt the template.  It prioritizes accuracy and evidence over
agreement or convenience, and requires explicit boundaries around capabilities.
It also establishes separation of concerns as a correctness property.
See [ADR-000](adr/ADR-000-capability-scope-and-epistemic-honesty.md).

## ADR-001: Distribute repository rulesets with the template

The template includes the original JSON exports for two complementary
`main` branch rulesets.  GitHub repository settings are distinct from the
version-controlled files, so each destination administrator imports and
verifies the policies.  This avoids embedding a privileged provisioning
credential in the template while retaining a repeatable configuration.
See [ADR-001](adr/ADR-001-distribute-repository-rulesets.md).
