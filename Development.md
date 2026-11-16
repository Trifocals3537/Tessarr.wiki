Tessarr's application is written in Go. Frontend assets are built with the root npm project; the documentation site has its own npm project under `docs`.

## Prepare a checkout

```bash
git clone https://github.com/Trifocals3537/Tessarr.git
cd Tessarr
```

Use the Go version declared in [go.mod](https://github.com/Trifocals3537/Tessarr/blob/main/go.mod) and the Node version selected by [CI](https://github.com/Trifocals3537/Tessarr/blob/main/.github/workflows/ci.yml). Native Linux builds with FUSE support need the relevant development headers; the Ubuntu CI installs `libfuse-dev`.

## Build and check locally

From the repository root:

```bash
npm ci --ignore-scripts
npm test
npm run build
go test ./...
go vet ./...
go build -trimpath -o tessarr .
```

Frontend changes can update tracked files under `pkg/server/assets/build`; include the generated assets when required by CI. The pipeline checks that rebuilding them leaves the committed output current.

The full CI also covers Windows and Linux tests, static analysis, vulnerability analysis, race tests, a native binary, and seedbox-compatible Linux packaging. Use its current workflow as the reference for pinned tools and platform-specific steps.

For the documentation site:

```bash
cd docs
npm ci
npm run build
```

## Pull requests

Read the [pull request template](https://github.com/Trifocals3537/Tessarr/blob/main/.github/pull_request_template.md), choose the intended target branch, and explain the behavior changed and checks performed. The template directs feature work toward `beta`; repository-level configuration may need the default branch.

Keep credentials and local configuration out of commits. Secret push protection, Dependabot, and extended CodeQL scans are enabled for this repository. Weekly dependency-maintenance pull requests group minor and patch updates while leaving major upgrades separate; review and existing checks still apply.

## Releases

Releases are deliberate, manually dispatched operations. Merging a pull request does not publish a release or beta image.

Use the [release process](https://github.com/Trifocals3537/Tessarr/blob/main/.github/RELEASING.md) for exact prerequisites and inputs. Stable releases use `main`; beta and release-candidate publication uses `beta` with its required exact revision and successful CI evidence. Do not create release tags manually or replace published tags.

## Maintain this wiki

Use **Edit** or **New page** in the wiki. Keep summaries aligned with the corresponding source guides, and update the home page and sidebar when adding a section. Use generic example paths and placeholder credentials.

The wiki is a separate Git repository after initialization:

```bash
git clone https://github.com/Trifocals3537/Tessarr.wiki.git
```

Report vulnerabilities using the [security policy](https://github.com/Trifocals3537/Tessarr/security/policy).
