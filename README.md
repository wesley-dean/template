# template

## Description

This is a template for a README.md file. It is a markdown file that is used to
describe a project. It is used to provide information about the project to the
users and contributors. It is a good practice to have a README.md file in your
project repository.

## Usage

You can use this template to create a README.md file for your project. You can

- Clone this repository
- Copy the README.md file to your project repository
- Edit the file to add information about your project

### Repository rulesets

New repositories created from this template inherit the ruleset JSON files,
but GitHub does not automatically install repository-level branch rulesets.
A repository administrator should import the applicable recipes after
creating a repository.

The portable definitions are available in [`.github/rulesets/`](.github/rulesets/):

- [restrict-deletions-force-pushes-on-default](.github/rulesets/restrict-deletions-force-pushes-on-default.json):
  protects the default branch against deletion and force pushes, with no bypass actors.
- [require-pull-requests-on-default](.github/rulesets/require-pull-requests-on-default.json):
  requires signed commits and pull request review, including code owner
  approval, subject to the configured repository-role bypass.
- [require-test-gate-on-default](.github/rulesets/require-test-gate-on-default.json):
  requires the `test-gate` status check from integration ID `15368`, also
  prohibits deletion and force pushes, and has no bypass actors.

All three recipes target `~DEFAULT_BRANCH`, which GitHub resolves to the
destination repository's default branch.  They contain no source repository
name or ruleset ID.  GitHub assigns the repository and ruleset identity
when the ruleset is created.

Install the first two protections before routine development.  Install the
test-gate recipe once the destination has a functioning CI workflow that
reports the exact `test-gate` context from the configured integration.
Without that check, the ruleset can block updates to the default branch,
including for administrators.  The recipe does not create a CI workflow.

#### Import using GitHub settings

1. Download the applicable JSON files (use the raw file contents).
2. In the destination repository, open **Settings > Rulesets > Rulesets**.
3. Select **New ruleset > Import a ruleset** and choose a JSON file.
4. Review the target branch, rules, bypass actors, expected check source,
   and active enforcement status, then select **Create**.
5. Repeat for the other applicable recipes and verify active enforcement.

#### Import using GitHub CLI

From the root of the destination repository, use an authenticated GitHub
CLI with repository administration write permission.  Confirm the target
before issuing any creation requests:

```bash
gh repo view --json nameWithOwner --jq '.nameWithOwner'
gh api 'repos/{owner}/{repo}/rulesets'
```

Install the baseline protections if equivalent rulesets do not already exist:

```bash
gh api --method POST 'repos/{owner}/{repo}/rulesets' \
  --input .github/rulesets/restrict-deletions-force-pushes-on-default.json
gh api --method POST 'repos/{owner}/{repo}/rulesets' \
  --input .github/rulesets/require-pull-requests-on-default.json
```

After confirming the test-gate prerequisite:

```bash
gh api --method POST 'repos/{owner}/{repo}/rulesets' \
  --input .github/rulesets/require-test-gate-on-default.json
```

Verify the installed configuration using the rulesets list and individual
ruleset details in GitHub.  The CLI commands create rulesets; they are not
idempotent and do not update existing rulesets.  Reconcile existing
rulesets explicitly instead of creating duplicates.  The CLI resolves
the repository placeholders from the current repository or `GH_REPO`.

#### Policy considerations

Verify that `CODEOWNERS` entries identify users or teams with the requisite
repository access.  The pull request recipe preserves the always-bypass
repository role and empty required-status-check list from the supplied
export.  Its strict-check setting does not itself require a named check.
The test-gate recipe independently requires a named check, preserves its
integration binding, and does not require branches to be up to date with
the default branch.  Review the expected integration in the destination;
removing the binding would allow status reports from other sources.

The deletion and force-push rules deliberately overlap between the
first and third recipes.  The separate baseline protection remains
effective even if the test-gate recipe is not installed.  The bypass
in the pull request recipe does not bypass the other two recipes.

For details, see GitHub's
[import instructions](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/managing-rulesets-for-a-repository#importing-a-ruleset)
and [ruleset API](https://docs.github.com/en/rest/repos/rules#create-a-repository-ruleset).

### Environment Variables

There are three environment variables that need to be set for this project to
work correctly:

- `PAT` - Your GitHub Personal Access Token
- `GPG_PRIVATE_KEY` - Your GPG Private Key
- `GPG_PRIVATE_KEY_PASSPHRASE` - Your GPG Private Key Passphrase

The `PAT` environment variable is used by MegaLinter to authenticate with the
GitHub API. The `GPG_PRIVATE_KEY` and `GPG_PRIVATE_KEY_PASSPHRASE` environment
variables are used to sign the commits that MegaLinter creates when
`APPLY_FIXES` is set to `true`.

If the MegaLinter action is disabled, none of these environment variables are
required.

### Conventional Commits

This project uses Conventional Commits. Conventional Commits is a specification
for adding human and machine readable meaning to commit messages. It is a
lightweight convention on top of commit messages. The specification can be
found at [conventionalcommits.org](https://www.conventionalcommits.org/).

Specifically, this project uses the
[bitshifted/git-auto-semver](https://github.com/bitshifted/git-auto-semver)
action to automatically increment the version number based on the commit
messages:


- `build`, `chore`, `ci`, `docs`, `fix`, `perf`, `refactor`, `revert`,
  `style`, `test`: bump micro (patch) number
- `feat`: bump minor version number
- `BREAKING CHANGE`: bump major version number

## Documentation

### Architecture Decision Records (ADRs)

This project is configured to use [Nat Pryce's](https://github.com/npryce)
[adr-tools](https://github.com/npryce/adr-tools) project.  There is a template
at `doc/adrs/templates/template.md` which can be edited at-will.  The ADR
template is built to support both human and machine (AI/LLM)-produced and
maintained ADRs.  The configuration file, `.adr-dir` resides at the root of
the project and may be updated if ADRs are to be stored in an alternate
directory.

For more information about ADRs, check out
[Michael Nygard](https://cognitect.com/authors/MichaelNygard.html)'s
[article](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
on the topic.

## License

This project is licensed under the Creative Commons License 1.0 Universal
License - see the [LICENSE](LICENSE) file for details.

## Contributing

Contributions are welcome. Please read the [CONTRIBUTING.md](CONTRIBUTING.md)
file for details.

### Code of Conduct

Please read the [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) file for details on
the code of conduct.  Long story short, be nice to each other and treat each
other with respect, compassion, and empathy, especially when you disagree.

## Authors

- Wes Dean
