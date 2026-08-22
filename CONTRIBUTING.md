# Contributing to Effati Consulting Projects

Thanks for taking the time to contribute. These are the default guidelines for all
public repositories in the [`effatico`](https://github.com/effatico) organization.
If a repository has its own `CONTRIBUTING.md`, that file wins.

## Ways to Contribute

- **Report a bug** — open an issue with reproduction steps, expected vs. actual behaviour,
  and your environment (OS, runtime version, package version).
- **Suggest a feature** — open an issue describing the problem first, then the proposed
  solution. Problems are easier to agree on than solutions.
- **Improve docs** — typos, unclear wording, and missing examples are all welcome PRs.
- **Submit code** — see the workflow below.

## Development Workflow

1. **Discuss first for anything non-trivial.** Open an issue before starting large changes
   so we can agree on the approach and avoid wasted work.
2. **Fork and branch.** Use a descriptive branch name: `feat/semantic-cache`,
   `fix/windows-path-handling`, `docs/install-steps`.
3. **Set up the project.** Follow the repository `README.md`. Most repos use a single
   bootstrap command (`npm install`, `cargo build`, `make setup`).
4. **Keep changes focused.** One logical change per pull request. Unrelated refactors and
   formatting churn make review much harder.
5. **Add tests.** Bug fixes should come with a regression test; features should come with
   coverage of the happy path and the important edge cases.
6. **Run the checks locally** before pushing — lint, type check, tests, and build.
7. **Open a pull request** against `main` and fill in the template.

## Commit Messages

We use [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<optional scope>): <short imperative summary>

<optional body explaining what and why, not how>

<optional footer, e.g. Closes #123 or BREAKING CHANGE: ...>
```

Common types: `feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`.

Examples:

```
feat(search): add fuzzy matching to symbol lookup
fix(cli): resolve relative paths on Windows
docs: clarify Homebrew install steps
```

## Code Style

- Follow the existing style in the file you are editing — consistency beats preference.
- Use the repository's formatter and linter (`prettier`/`eslint`, `rustfmt`/`clippy`,
  `gofmt`/`golangci-lint`) rather than hand formatting.
- Prefer clear names over comments; use comments to explain *why*, not *what*.
- Do not commit secrets, credentials, tokens, or generated log files.

## Pull Request Expectations

A PR is ready for review when:

- [ ] CI is green
- [ ] Tests cover the change
- [ ] Docs and changelog entries are updated if user-facing behaviour changed
- [ ] The description explains the motivation and any trade-offs
- [ ] Breaking changes are called out explicitly

Maintainers aim to give a first response within a few business days. Reviews are about
the code, never the author — see the [Code of Conduct](CODE_OF_CONDUCT.md).

## Licensing

Unless stated otherwise in the repository, contributions are accepted under the same
license as the project. By submitting a pull request you confirm you have the right to
license your contribution under those terms.

## Questions

Open a [discussion or issue](https://github.com/effatico) in the relevant repository, or
email [info@effati.se](mailto:info@effati.se).
