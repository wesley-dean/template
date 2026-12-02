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
A repository administrator should import both files after creating a
repository and before beginning normal development.

The exports are available in [`.github/rulesets/`](.github/rulesets/):

- [restrict-deletions-force-pushes-on-main](.github/rulesets/restrict-deletions-force-pushes-on-main.json):
  protects `main` against deletion and force pushes, with no bypass actors.
- [require-pull-requests-on-main](.github/rulesets/require-pull-requests-on-main.json):
  requires signed commits and pull request review, including code owner
  approval, subject to the exported bypass configuration.

To install the rulesets:

1. Download both JSON files from the repository (use the raw file contents).
2. In the new repository, open **Settings > Rulesets > Rulesets**.
3. Select **New ruleset > Import a ruleset** and choose the first JSON file.
4. Review the target branch, rules, bypass actors, and active enforcement
   status, then select **Create**.
5. Repeat for the other JSON file.  Confirm both rulesets are active.

The exports retain their original source metadata.  Review the imported
configuration rather than treating the export identifiers as identifiers in
the new repository.  Both exports target `refs/heads/main` explicitly.
If the repository uses another default branch, adjust the target before
creating the rulesets.  Verify the `CODEOWNERS` entries refer to users or
teams with the requisite repository access.

The pull request ruleset contains an always-bypass repository role and an
empty required-status-check list.  Review the bypass assignment and configure
the repository-specific required checks as appropriate; the export does not
require any named checks.  The two rulesets are intended to be installed
together.

For details, see GitHub's
[import instructions](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/managing-rulesets-for-a-repository#importing-a-ruleset).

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
