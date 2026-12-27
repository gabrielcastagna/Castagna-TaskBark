# Castagna Smooth maintenance

## Repository layout

- `upstream`: `https://github.com/fursonek/smooth.git`
- `origin`: `https://github.com/gabrielcastagna/Castagna-TaskBark.git`
- `main`: upstream mirror; update it through a reviewed sync PR.
- `castagna`: Castagna work and infrastructure; do not put custom commits on `main`.
- `crates/castagna-core`: portable, testable logic.
- `crates/castagna-platform`: platform adapters. No integration or widget is implemented yet.

The local `origin` URL is configured, but no remote authentication check or push has been attempted. The repository's GitHub settings have not been changed.

## Internal updater

Build the fork with `--features castagna`. This excludes the download, validation, and executable replacement implementation at compile time. The feature-specific unit test feeds an upstream-shaped release to the updater entry points and verifies that lookup reports no release, fetch returns a disabled error, and handover emits no result. Do not publish a Castagna build without this feature.

The original release workflow is retained for upstream history but its build step includes `--features castagna`; the publish job is gated by the GitHub environment `castagna-release`. Before releases can be enabled, configure that environment with required human reviewers. A workflow file alone cannot configure environment protection.

## GitHub protections required before enabling automation

In the fork repository settings:

1. Set `castagna` as the default branch so the scheduled sync workflow is active; `main` remains the upstream mirror.
2. Protect `main` and `castagna`: require pull requests, at least one approval, status checks from Castagna validation, and dismiss stale approvals after new commits. Disable direct pushes and force pushes.
3. Create the `castagna-release` environment and require a human reviewer. Limit deployment branches to approved release tags or the protected `castagna` branch.
4. Keep GitHub Actions workflow permissions restricted. The sync workflow needs `contents: write` and `pull-requests: write` only to update its sync branch and open a PR; it never merges.

These settings are remote and have not been applied. Verify them in GitHub before relying on mandatory approval.

## Local checks

```powershell
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
cargo test --workspace --all-features --locked
cargo build --release --locked -p smooth-shell --features castagna
```

The current workstation has no `cargo` or `rustc` on PATH, so Rust checks must run in the Windows GitHub Actions workflow or after Rust is installed separately by the user. This task does not install toolchains or software.
