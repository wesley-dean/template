# 1. Distribute repository rulesets with the template

Date: 2026-12-02

## Status

Accepted

## Intent and Documentation Posture

This decision records how the template distributes branch protections without
implying that their presence in Git constitutes enforcement by GitHub.

## Context

Repositories created from the template should have a repeatable starting
configuration for protecting `main`.  The supplied rulesets were exported
from `wesley-dean/noctis-lorica`.  GitHub's repository template mechanism
copies repository files and branches, while repository-level branch rulesets
are settings managed separately through the GitHub interface or API.

The template is hosted under a personal account.  A workflow in a derived
repository would need an appropriately authorized credential to create
repository rulesets via the API; the ordinary workflow token does not provide
repository administration write permission.

## Decision Drivers

- Preserve the supplied policy without silently modifying its rules.
- Make setup discoverable and repeatable for repository administrators.
- Avoid requiring privileged credentials in every derived repository.
- Distinguish version-controlled configuration from effective enforcement.

## Decision

Store the two original JSON exports under `.github/rulesets/`, preserving
their source metadata and policy fields.  Document the manual import procedure
in the README.  An administrator of each derived repository should import both
rulesets and confirm that they are active before routine development.

The rulesets target `main`; one prohibits deletion and non-fast-forward
updates without bypass actors, while the other governs signed commits and
pull request approval with the supplied bypass actor.  Preserve their
separation so that bypassing the pull request ruleset does not also bypass the
deletion and force-push restrictions.  Repository-specific status checks and
code owner access must be reviewed during provisioning.

No repository settings are changed by committing these files.  Automatic
provisioning is outside the scope of this decision.

## Considered Alternatives

### Rely on template settings

This would be convenient but does not install repository-level branch rulesets
when GitHub generates a repository from a template.

### Run an administrative GitHub Actions workflow

A workflow could call the repository ruleset API with an administrative
credential.  It would require credential provisioning in each destination or
an external privileged application, introduce a security-sensitive bootstrap
path, and require safeguards for retries and existing policies.  This is not
selected for the template.

### Use an external repository provisioner or organization-level rulesets

A trusted external provisioner could create a repository and install the
rulesets with an appropriately scoped credential.  Organization-level policy
could also apply automatically to eligible organization repositories.  Neither
is required for this personal-account template; both remain alternatives
should the provisioning model change.

## Consequences

- Ruleset definitions are versioned and copied to derived repositories.
- An explicit administrative import remains necessary.  Until it occurs,
  the files themselves offer no branch protection.
- The supplied policy remains intact; repositories with different branches,
  code owners, bypass requirements, or CI checks require review.
- Updating these files does not update any already installed rulesets.
  Administrators must reconcile changes independently.

## Open Questions and Follow-Ups

Revisit external automation if a trusted repository creation service is
introduced.  Any such service should verify the destination, detect existing
rulesets, and use narrowly scoped administrative credentials.

## Related Decisions

- [ADR-000](ADR-000-capability-scope-and-epistemic-honesty.md): distinguish
  documented capability from actual enforcement.
- [GitHub ruleset management](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/managing-rulesets-for-a-repository).
- [GitHub ruleset API](https://docs.github.com/en/rest/repos/rules).
