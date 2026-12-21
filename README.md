# OpenLyceum `.github`

Organization-level GitHub configuration for the [OpenLyceum](https://github.com/OpenLyceum) GitHub
organization. Simulation repositories inherit default community health files from this repo when they do
not define their own.

> This repo holds the community-health defaults that GitHub requires in the special
> `.github` repo. Reusable CI, the simulation catalog, and fleet automation live in a
> [separate orchestration repository](https://github.com/OpenLyceum/Baton).

## Contents

| Path | Purpose |
|---|---|
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Contribution guidelines (GitHub Flow, PR checklist, quality commands) |
| [`AGENTS.md`](AGENTS.md) | General AI-assistant guide for all SceneryStack sim repos |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | Contributor Covenant v2.1 |
| [`SECURITY.md`](SECURITY.md) | Security reporting via GitHub Security Advisories |
| [`LICENSE`](LICENSE) | GNU Affero GPL v3 — org default for simulation repos |
| [`LICENSE-MIT`](LICENSE-MIT) | MIT license — available for repos that opt out of the org AGPL default |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/) | Bug report and feature request templates |
| [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md) | Pull request template |
| [`profile/README.md`](profile/README.md) | Organization profile page |

## Default community files

GitHub automatically serves these files from this repository as organization-wide defaults for member
repos that do not have their own copies:

- `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `LICENSE`
- Issue and pull request templates under `.github/`

SceneryStack simulation repos should **not** duplicate `CONTRIBUTING.md` or `LICENSE` at the repo root;
link to the org defaults instead (see any sim `README.md` **Contributing** section).

Each sim repo keeps a **sim-specific** [`AGENTS.md`](AGENTS.md) at its root; shared SceneryStack conventions, bootstrap chain, module paths, and CI live in **this** org [`AGENTS.md`](AGENTS.md). Fleet structure and accessibility conventions live in [CONVENTIONS.md](https://github.com/OpenLyceum/Baton/blob/main/CONVENTIONS.md) and [ACCESSIBILITY.md](https://github.com/OpenLyceum/Baton/blob/main/ACCESSIBILITY.md). Do not add per-repo `CLAUDE.md` — use `AGENTS.md` instead.

## Shared CI, automation, and catalog

These live in the [orchestration repository](https://github.com/OpenLyceum/Baton):

- Reusable CI/CD workflows — each sim's `.github/workflows/ci.yml` calls
  `uses: OpenLyceum/Baton/.github/workflows/ci.yml@main`
- Compliance audit (`shared-compliance-check.yml`) enforcing the six-section README outline
- Repository catalog (`structure/repos.json`) and the `scripts/` tooling that reads it
- Dependabot templates (`config/`) and the simulation catalog site at
  [www.openlyceum.com](https://www.openlyceum.com/) (`pages.yml` + `docs/`)
- Fleet conventions (`CONVENTIONS.md`, `ACCESSIBILITY.md`) and SceneryStack AI reference docs (`skills/`)

See that repository's README for usage.

The old org Pages URL ([openlyceum.github.io/.github](https://openlyceum.github.io/.github/))
redirects to the canonical [simulation index](https://www.openlyceum.com/). That redirect stub is
[`docs/index.html`](docs/index.html), deployed by [`.github/workflows/pages.yml`](.github/workflows/pages.yml).
