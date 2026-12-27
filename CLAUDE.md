# Jarred

Kubernetes charts as Pkl packages, for Brinery. README.md says why, and how it relates to Brinery, Halfsour, Jarred and Piccalilli. The [kōan standard](https://github.com/radiosilence/koan/blob/main/STANDARD.md) applies.

## Git

- Work in pull requests, squash-merged, with signed commits. Merge `main` into a branch; never rebase or force-push one.
- Never push tags or run `cargo publish`: CI does both when a release pull request merges. The one exception was 0.0.0, published by hand because crates.io accepts a trusted publisher only for a crate that exists.

## Changelog

`CHANGELOG.md` is generated from `changelog.d/` by `mise run changelog`; never edit it by hand. Each pull request adds one fragment, `changelog.d/unreleased/<section>/<pr>-<slug>.md`, holding one `- **Lead.** Detail.` line.

## Releasing

`mise run release patch|minor|major|X.Y.Z`, or the **Release** workflow, opens a `release-vX.Y.Z` pull request. Merging it publishes the crate through crates.io's trusted publishing, then the GitHub release. Running **CI/CD** on `main` retries a release that failed part way. The publish job runs in the `crates-io` environment, which only `main` may use and which crates.io requires. The **Release** workflow needs a `RELEASE_TOKEN` secret, since a pull request opened with the workflow's own token starts no workflows.

## CI/CD

`.github/workflows/ci-cd.yml` ends in `Checks`, the one status the ruleset requires. Its `changes` job decides which domains a pull request touches from allowlists of paths, so a new top-level source directory must be added there. `main` checks everything, and runs twice a week.

## Check

```sh
mise run check   # format, clippy, tests, docs, changelog, workflows, scripts
mise run fast    # Cargo.lock and format, in seconds; the pre-push hook
```

## Invariants

Nothing is implemented yet; the first code is written to these.

- **A chart knows nothing of who deploys it.** It returns the routes and sign-in clients it wants as data; hostnames, TLS, DNS and secret values belong to the deployer.
- **A chart makes Kubernetes objects and nothing else,** so it can be rendered as plain manifests.
- **A secret is named, not passed,** when a chart is rendered as manifests.
