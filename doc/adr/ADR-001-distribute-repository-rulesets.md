# 1. Distribute repository rulesets with the template

Date: 2026-12-02

Updated: 2026-12-03

## Status

Accepted

## Intent and Documentation Posture

This decision records how the template distributes branch protections without
implying that their presence in Git constitutes enforcement by GitHub.

## Context

Repositories created from the template should have a repeatable starting
configuration for protecting their default branch.  The initial decision
stored two original exports targeting `main`.  The revised decision
normalizes those definitions and adds a third, supplied test-gate ruleset,
so they can be reused without reference to their original repository.  GitHub's repository template mechanism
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

Store three portable JSON ruleset recipes under `.github/rulesets/`.
Remove export-only identity and provenance fields (`id`, `source_type`,
and `source`), replace literal `main` targeting with
`~DEFAULT_BRANCH`, and align the recipe names and filenames with their
default-branch scope.  The destination repository supplies the scope
when the ruleset is created.  Preserve all other supplied policy fields.

The first recipe prohibits deletion and non-fast-forward updates without
bypass actors.  The second governs signed commits and pull request
approval, including code owner approval, with the supplied repository-role
bypass.  The third requires `test-gate` from integration ID `15368`
and repeats the deletion and force-push protections without bypass actors.
The overlap is intentional: the first recipe can be used before a test
gate exists, and the third remains faithful to the supplied policy.
The integration ID is a check-source constraint, not the source repository
or ruleset ID.  Removing it would weaken the provenance requirement.

Document both UI and CLI creation procedures in the README.  An
administrator should install the baseline protections before routine
development and install the test-gate recipe only after its check is
available from the expected integration.  Verify code owner access,
the role bypass, the check context, and integration compatibility.
The test-gate recipe preserves the supplied loose status-check policy
and enforcement on creation; the pull request recipe preserves its
strict setting and empty check list.

No repository settings are changed by committing these files.  Automatic
provisioning remains outside the scope of this decision.  Existing
rulesets are not renamed or updated automatically by changing recipes.

## Considered Alternatives

### Retain literal branch names and export metadata

The original approach preserved exact exports, but bound the policy to a
branch name and retained identifiers that describe the source instance.
Portable creation payloads allow the destination repository and its
default branch to determine scope while preserving security settings.

### Accept status checks from any integration

Removing the integration ID would make the test-gate recipe usable with
additional CI providers, but would also weaken the supplied constraint on
the origin of the required check.  Retain it and require administrators
to verify the expected source before activation.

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
- The supplied policy remains intact apart from the explicit change to
  default-branch targeting.  Repositories with different code owners,
  bypass requirements, or CI checks require review.
- The test-gate recipe can prevent updates until the expected check
  exists, so activation is sequenced after CI setup.
- Renamed recipe files replace the old exports in future template copies;
  existing installed rulesets require separate administrative reconciliation.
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
