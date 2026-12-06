# renovate-config

Shared Renovate policy for the repositories under `abrosimov` and
`abrosimov-tech`. One place to change, every repository follows.

Renovate runs self-hosted, on a scheduled rootless container, once per GitHub
App installation. Its onboarding pull request proposes a `renovate.json5` that
does nothing but reference this preset, so each repository keeps a visible
record that Renovate is enabled while the policy itself stays central:

```json5
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>abrosimov/renovate-config#vX.Y.Z"]
}
```

`github>abrosimov/renovate-config` resolves to `default.json` in this
repository's root, and the `#vX.Y.Z` suffix pins that resolution to a tag.
`vX.Y.Z` is a placeholder, not a version: replace it with the latest release,
which the [releases page](https://github.com/abrosimov/renovate-config/releases/latest)
shows, as does `gh release view -R abrosimov/renovate-config --json tagName`.
See `Versioning` below for why the suffix is not optional.

## Versioning

A repository extends a tag, never the bare branch. The bare form resolves to
whatever `master` holds at the moment Renovate runs, which means a change here
reaches every repository at once, unreviewed and unannounced, and a mistake
does the same.

`.github/workflows/release.yml` cuts the tags, and the merge is what triggers
it: a push to `master` that touches `default.json` derives the next version,
re-runs the validator against what is about to be tagged, rejects a version
that already exists, and creates the annotated tag and a release with
generated notes. Nothing is dispatched and nothing is decided by hand, because
a release that waits for somebody to remember it is a change that has not
shipped.

The version comes from the commit messages since the last tag. A subject
marked breaking, as `type!:` or with a `BREAKING CHANGE:` footer, takes the
major; a `feat:` takes the minor; anything else is a patch. Breaking here
means a change a consuming repository has to act on, and the distinction is
one that matters downstream rather than in this repository: a major is what
turns the adoption into a decision, an assigned pull request, everywhere this
preset is pinned.

Releases are immutable, which is the point of pinning: a tag that could be
moved would change the policy under every repository that already resolved it,
silently and without a pull request. The consequence is that a version cannot
be recut, so the workflow is written to be resumable rather than repeatable —
a rerun after a failure finishes the tag or the release that is missing
instead of colliding with itself, and a genuinely bad release is answered by
the next version rather than by deleting one.

The path filter is deliberate. Only `default.json` reaches the consumers, so a
change confined to the README or to a workflow releases nothing and raises no
pull requests across the fleet. Dispatch stays available with an explicit
version, for the case where the derived one is not the one that was meant.

Moving the pin afterwards is Renovate's own work rather than a chore. Its
`renovate-config` manager reads the `extends` list, recognises a preset that
names a tag and tracks it against this repository's tags, so a release raises
an ordinary pull request in every consumer, running that repository's checks
against the new policy before it applies. Those pull requests skip the
quarantine, because the change was already reviewed and validated here, and
they automerge on a minor or a patch like anything else. A major skips it too
but still waits for its merge button, as described below. The exemption names
this repository: the manager tracks any preset pinned to a tag, and a third
party's was reviewed nowhere here, so it ages like any other dependency.

The pin is a tag and never a digest. A repository that sets `pinDigests: true`
would otherwise be offered a digest pin of the preset reference as well, and
the manager has nowhere in an `extends` string to write one, so that branch
fails on every run and stays under Errored on the Dependency Dashboard. The
preset switches `pinDigests` off for the `renovate-config` manager, any
preset included, and leaves its tag updates as they are. The rule names no
update type, because Renovate reads `pinDigests` while it looks the dependency
up, before an update has a type to match on.

A pull request is judged by the policy its repository extends at the time,
not by the one it proposes. A repository pinned to a release older than an
exemption therefore still holds the update that would bring it, and the first
such move is merged by hand.

That mechanism is also the reason the suffix is not optional: the manager
skips a preset with no version to compare against, so an unpinned repository
raises nothing and quietly tracks `master` instead.

The README names no version on purpose, because any version written here is
out of date by the next release. A repository is pinned once, by hand, to
whichever release is latest when it adopts the preset, and Renovate moves the
pin from then on. A major
release of this preset arrives in a consumer the same way any other major
does, as an assigned pull request waiting for its merge button, which is what
a policy change that needs a repository setting to be flipped should look
like.

## The base

The preset extends `config:best-practices` rather than `config:recommended`.
The two differ by a hardening layer that would otherwise have to be written and
maintained here by hand: digest pinning for container images and workflow
actions, weekly lock file maintenance, abandonment reporting, configuration
migration pull requests, and a three-day cooldown on npm. The equivalent
cooldowns for crates.io and PyPI are not part of it and are added alongside.

One component of that base is worth knowing about because it is visible:
`:pinDevDependencies` changes `rangeStrategy` to `pin` for development
dependencies, so a repository with a `package.json` sees a one-off wave of
pinning pull requests the first time it picks this preset up.

One component of it is overridden rather than inherited. `config:recommended`
pulls in `:ignoreModulesAndTests`, which sets `ignorePaths` to skip not only
the artefact directories but `test`, `tests`, `__tests__`, `__fixtures__` and
`examples` as well. That is a path filter on manifest discovery, not a filter
on dependency types, so it never touched a root `package.json`'s development
dependencies — what it hid was a manifest that lives inside one of those
directories: a `tests/requirements.txt`, an integration `test/go.mod`, a
`tests/docker-compose.yml` pinning the images a test suite starts. Those files
were not extracted at all, which means they raised no upgrades and, more to
the point, no advisories either, so the two alert channels below had a blind
spot exactly where a repository keeps the dependencies nobody reads.

`ignorePaths` is declared non-mergeable, so naming it here replaces the
preset's list outright rather than adding to it; a preset already in `extends`
cannot be withdrawn any other way. What remains is the three directories that
hold build artefacts rather than sources. `vendor` stays because Go's vendor
tree is generated — `gomodTidy` regenerates it from the `go.mod` that Renovate
does read. The cost is the one the preset was buying: `examples` and
`__fixtures__` raise pull requests again, and a fixture pinned deliberately to
an old version will be offered a newer one.

Lock files are refreshed rather than left to drift. `gomodTidy` keeps `go.mod`
honest, `gomodUpdateImportPaths` rewrites the `/vN` import paths a Go major
demands and restores the `go mod tidy` that Renovate otherwise skips on a
major, and the npm, pnpm and Yarn dedupe options collapse the duplicate trees
an upgrade leaves behind. Everything else that carries a lock file — uv, PDM,
Poetry, Cargo, Bundler, Composer and the rest — updates it through its own
manager with no option to set.

## The quarantine

Nothing is proposed until a release has survived seven days in the wild, and a
major waits fourteen. The point is that a bad release should be found by
somebody else's machine rather than by ours, and a major carries the breaking
change by definition, so it gets the far end of the window.

Three options carry this, and all three are needed:

- `minimumReleaseAge` sets the window. On its own it is advisory — Renovate
  opens the pull request immediately and merely marks an internal check as
  pending.
- `internalChecksFilter: "strict"` is what actually withholds the branch and
  the pull request until the window has passed. It matches the default, but is
  set explicitly because a self-hosted global configuration can override that
  default for every repository it manages.
- `minimumReleaseAgeBehaviour: "timestamp-required"` holds an update whose
  datasource returns no release timestamp, so the window cannot be bypassed by
  a datasource that simply does not say when a version shipped.

Digest and pin moves are exempt. They carry no release timestamp to age
against, so `timestamp-required` would otherwise hold them indefinitely, and
they are not upgrades in the first place.

Security fixes are exempt too, by Renovate's own design: a vulnerability fix
skips the quarantine, the schedule and every rate limit.

So does a move of this preset's own pin, majors included, because the release
was reviewed and validated here before it was tagged; see `Versioning`.

An update still in quarantine is listed on the Dependency Dashboard under
Pending Status Checks, and ticking its box opens the pull request at once,
skipping the rest of the window. The dashboard's header, which the preset
sets, says so, together with what the `needs-decision` and `automerge`
pull requests under Open are waiting for and that a stuck pull request is
retried by ticking its box there. The header deliberately contains no
checkbox or HTML comment of its own, because Renovate reads its controls back
out of the issue body.

## The grouping

Non-major updates are grouped by ecosystem, one branch each: Go modules,
GitHub Actions, container images, Python packages, JavaScript packages, Rust
crates, Ansible collections, developer tooling. Digest and pin moves share a
further branch of their own.

One branch for the whole fleet was the earlier policy and it was too coarse: a
single failing check parked everything, and a revert could not name what broke.
Grouping by ecosystem also leaves the curated monorepo groupings from the base
configuration to decide `major`, which is the case where moving a monorepo's
packages together actually matters.

Language runtimes cut across the ecosystems and are grouped by name instead:
`go` and `golang`, `node`, `python`, `rust`. A repository pins its runtime in
several places at once — the `go` directive and the `golang` image, a setup
action's input, `engines`, a version file, a toolchain manager — and grouping
by name moves all of them in one commit, so a build never mixes two versions
of the same runtime. A runtime major still gets a branch of its own, separate
from the runtime's minors and patches.

A runtime is always taken forward, its feature releases and majors included,
and merges itself like any routine update: a repository that falls behind its
language only faces a larger jump later, and the checks on the pull request
are what answer whether the code still builds on the new version. What it is
never moved onto is the first build of a feature release, where the
regressions its first patch fixes are found. `allowedVersions` filters that
build out, so the update waits for the patch rather than for a person:

- Go and Python ship their feature release on the minor, so any `X.Y.0` —
  `1.27.0`, `3.14.0` — is skipped and `1.27.1`, `3.14.1` is taken.
- Node ships its feature release on the major, so only `X.0.0` is skipped.
  Its minors are ordinary releases that often get no patch before the next
  minor, and holding every `X.Y.0` would leave Node a minor behind for good.
- Rust is not filtered: a Rust release is a `1.Y.0` that usually never gets a
  `1.Y.1`, so a filter would keep it from moving at all.

The filter reads the version, so a pin with no patch level —
`golang:1.27-alpine`, `python:3.14-slim`, `go-version: '1.27'` — moves on the
feature release's first day, held only by the quarantine. A runtime major and
a Python minor keep the fourteen-day quarantine of a major.

A Go module is only ever moved onto a release, never onto an rc, a beta, an
alpha or any other pre-release: `allowedVersions` admits `vX.Y.Z` and
`vX.Y.Z+incompatible` and nothing else, for every `require` and `replace`
in `go.mod`, and for an indirect module that a `tool` directive names, which
Renovate updates although it leaves the other indirect lines alone. Renovate's own `ignoreUnstable` is not enough here. Once
`go mod tidy` raises a module onto a pseudo-version, Renovate looks it up
with loose versioning, which treats every version as stable, and offers
`v1.37.0-rc.1` over `v1.36.13-0.20261016172727-e9ee2a76ab8e`. A move from one
pseudo-version to a later one is a digest update rather than a release and is
not filtered, so a module that has no releases still moves. The generated
SDKs of the Buf Schema Registry (`buf.build/gen/...`) are left out, because
every version they publish has the form of a pre-release.

## Merging and triage

The policy sorts every update into one of three outcomes, and only the last
two ask anything of a person. Every pull request has an owner from the moment
it opens, whichever outcome it falls into: it is assigned to the repository
owner on creation (`assignees` with `assignAutomerge: true`), including the
ones that will merge themselves.

The assignment is unconditional because an automerge can stall in more ways
than a red check — a conflict, a required status that never reports, an
auto-merge that was never switched on — and a pull request that nobody owns
then sits open with nothing to surface it. Renovate's alternative, assigning a
self-merging pull request only once its checks fail, depends on a later run
seeing the failure: the run that pushes a commit sees the checks still
pending, and an unchanged pull request is not looked at again on every run.
One owner on every pull request means the assigned list is the one place to
look, and nothing falls out of it. The cost is a notification for every pull
request, routine ones included.

1. **Routine: nothing to do.** Minor, patch, digest and pin updates, lock
   file maintenance, and the majors listed below as decided by the checks.
   Once the quarantine has elapsed Renovate opens a pull request, labelled
   `automerge`, with the platform's native auto-merge enabled
   (`automergeType: "pr"`, `platformAutomerge: true`). The repository's checks
   and branch protection run on it as on any other pull request, and GitHub
   merges it once they pass, which also takes it off the assigned list.
   Nothing reaches the base branch without a pull request.
2. **Routine that stalled: the same pull request, still open.** When a check
   goes red, the branch conflicts or a status never arrives, the pull request
   stays open where it already is, assigned. An `automerge` pull request that
   is still on the assigned list means something broke.
3. **Decision: an assigned pull request, straight away.** A major, a pre-1.0
   update and a digest under an unversioned tag open a pull
   request at once, assigned and labelled `needs-decision`, with the checks
   already running. The decision is the merge button; there is no Dependency
   Dashboard tick to give first.

Every pull request also says which outcome it got, in a note at the top of
its body, so the owner does not have to work it out from the labels. A
decision carries an `IMPORTANT` alert naming its reason — a major, a pre-1.0
package, an unversioned image tag — and, for a major, that it was held
fourteen days and how old the release now is.
A routine update carries a `NOTE` that it merges itself once its checks pass
and waits for a person if one fails; lock file maintenance adds that it
re-resolves within the declared ranges with no quarantine, and that a
conflict is cleared by the rebase box. A security fix that is held for a
decision adds a `CAUTION` to its reason, to merge it promptly anyway; one that
merges itself needs nothing from anybody and adds nothing beyond the advisory
details Renovate writes itself. Notes accumulate across every rule that
matches, as labels do, which is why each one sits on exactly the rules that
set its outcome. `prBodyTemplate` puts the notes first, above the table of
updates, and `prFooter` replaces Renovate's own footer with a pointer to this
policy. The Dependency Dashboard carries the `dependencies` label, so it can be
filtered out of a repository's issues together with the pull requests.

WARNING: the caution lives inside the decision notes rather than in
`vulnerabilityAlerts`. Renovate raises a security fix by appending a rule per
advisory that forces the `vulnerabilityAlerts` settings, and a forced value
replaces the accumulated notes instead of adding to them, so a note set there
would erase the decision reason and the advisory details alike.

Titles carry a semantic prefix in every repository (`semanticCommits:
"enabled"`), whatever that repository's own history looks like: `fix(deps):`
for a runtime dependency and `chore(deps):` for everything else, the split the
base configuration already makes, so a release workflow that derives its
version from commit types treats a dependency fix as a patch.

What counts as a decision:

- A major upgrade, because it is a compatibility decision rather than a
  refresh. Four classes are exempt, because for them the decision is one the
  checks can make: language runtimes (`go`, `golang`, `node`, `python`,
  `rust`, in every manager that pins them, as described above), the
  development toolchain (workflow actions, pre-commit,
  mise, asdf, nix and the Rust toolchain), npm `devDependencies`, and Python
  development groups (`[dependency-groups]`, uv's and PDM's dev dependencies).
  All of them break the pipeline inside their own pull request. Base images are
  deliberately not exempt: a major there is a change of operating system,
  which passes the checks and surfaces in production instead. The same goes for
  the runner a workflow runs on (`runs-on: ubuntu-24.04` to `ubuntu-26.04`),
  although it lives among the workflow actions. The fourteen-day quarantine applies to every major either way, except a
  major of this preset, which was reviewed here before it was tagged.
- A pre-1.0 minor, and a patch below 0.1, because semver gives them no
  compatibility promise. They get a branch of their own; they have to leave
  their ecosystem group rather than merely lose automerge, because a branch
  automerges only when every upgrade in it does. Packages that are permanently
  0.x and versioned like a 1.x are exempt: `golang.org/x`, the generated
  `google.golang.org/genproto` stubs, and the OpenTelemetry contrib and
  instrumentation packages that move in lockstep with their 1.x core.
- A digest under a tag that names no version — `latest`, `alpine`, `stable` —
  because the move is whatever upstream released since, majors and schema
  migrations included, and digests carry no release date to quarantine
  against. The durable answer is a versioned tag in the repository.

What a consuming repository has to provide:

- **Required checks on the base branch.** Native auto-merge waits for the
  checks that branch protection requires, not for every check that happens to
  run, so the checks that should gate an update have to be marked required,
  and they have to run on every pull request: a check behind a `paths` filter
  never reports on a pull request that misses those paths, and a required
  check that never reports blocks the merge for good. The name must match
  exactly, and a matrix job reports one check per leg, `lint (ubuntu-latest)`
  rather than `lint`. The Renovate App needs no bypass of the protection rule:
  it never pushes to the base branch.
- **A repository with no checks waits for a person.** Renovate reads a commit
  with no checks as pending rather than green (its own `renovate/` statuses do
  not count), so it never merges such a pull request itself. That holds for a
  repository without CI and for one whose CI does not run on every pull
  request; its routine updates still arrive as pull requests, and the merge
  button is the review.
- **Auto-merge and merge commits allowed.** "Allow auto-merge" and "Allow
  merge commits" must be enabled: Renovate asks the platform for the
  `merge-commit` strategy this preset names, and a repository with either
  switched off rejects the request and the pull request simply waits. A merge
  commit rather than squash because the fleet allows merge commits only
  (`abrosimov/gh-repo-settings`), so that a branch's own commits, and the
  trailers they carry, stay reachable from `master`; the merge commit GitHub
  creates is signed by GitHub.

`rebaseWhen: "auto"` lets Renovate choose its rebase policy for each branch.
Without a merge queue, automerging branches and branches whose protection
requires them to be up to date use `behind-base-branch`. Other branches use
`conflicted`: a pre-1.0 minor or a major awaiting a decision is not continually
rebased unless the repository requires it.

Current Renovate versions detect GitHub Merge Queue and use `conflicted` for
its target branch, because the queue tests each proposed merge against the
latest base and the changes ahead of it. This depends on the runner supporting
queue detection; see Renovate's [rebase policy documentation](https://docs.renovatebot.com/configuration-options/#rebasewhen).
The preset does not enable a queue or configure branch protection. Consumers
using a queue must enable it in GitHub and run their required checks on
`merge_group` events. Without a queue, required checks and the requirement to
be up to date must be enforced in GitHub if they are to gate native auto-merge.

This setting does not trigger Renovate after a merge. A scheduled runner still
updates branches on its next run, so adopting `auto` alone does not remove the
wait between merges in repositories without a queue.

Rebasing is also what re-runs the update, not merely what moves the commit.
Renovate rebuilds the branch from the current base and repeats the artefact
step on it, so `gomodTidy` and `gomodUpdateImportPaths` run again and `go.mod`,
`go.sum` and the vendor tree come out tidy against the base branch as it is
now; the same holds for the npm, pnpm and Yarn dedupe options. What it does not
do is tidy a base branch that drifted on its own — the step runs on the
upgrade Renovate is applying, in a repository that carries a `go.mod` it
touched, and nowhere else.

Two limits are worth knowing. A branch somebody has pushed to is never
rebased, because the rebase would discard that commit; Renovate detects the
modification, leaves the branch alone and says so on the pull request. And a
rebase is a new commit, so it re-runs the checks: with the self-hosted runner
this happens once per scheduled run rather than once per push to `master`, and
the ecosystem grouping keeps the count to a branch per ecosystem, but a busy
base branch and a long queue of open updates do multiply into CI time.

## Security

Two independent alert channels are enabled. `vulnerabilityAlerts` reads GitHub
Advisory data, which needs Dependency graph and Dependabot alerts turned on in
the repository's settings and `read` on Dependabot alerts granted to the App.
`osvVulnerabilityAlerts` queries the OSV database directly and needs neither —
it covers direct dependencies for the Go, npm, Python, Rust, Maven, NuGet,
Packagist, RubyGems, Hex and Hackage datasources, and notably not Docker.

A fix from either channel is deliberately ungrouped and unthrottled, so it
cannot sit behind an ecosystem branch waiting for something unrelated. The
dashboard lists outstanding advisories in full.

## Its own checks

A mistake in `default.json` is not found in this repository. It is found by
every repository that extends it, as a configuration error on a dependency
dashboard, with updates parked until somebody reads it. `.github/workflows/validate.yml`
runs `renovate-config-validator --strict` to keep that local: it checks option
names, manager names and regular expressions, and resolves every preset named
in `extends`.

Both validation and release also run `node --test tests/*.test.mjs` against
an installed Renovate package. The tests feed representative updates — a Go
module minor, a pre-1.0 npm minor, a Python runtime minor in a base image, a
Node major in a setup action, a digest under `latest` and so on — through
Renovate's own `applyPackageRules`, and check which of the three outcomes each
one gets, its group, that its labels agree with its behaviour, and that its
pull request notes agree with both, rendered through Renovate's own template
engine. The real
matcher is used rather than a copy because negated globs, fields an update
does not have, and label accumulation are exactly where an approximation and
the engine disagree. The import reaches into Renovate's internals, so a
restructuring upstream fails the weekly run loudly rather than passing
silently.

It runs on pushes and pull requests, and also once a week on a schedule. The
weekly run is the one that earns its keep. The preset is static but Renovate is
not, so an option can be renamed or withdrawn on one of its majors and the
breakage arrives without a commit to trigger anything. For the same reason the
validator is deliberately unpinned: the check is only meaningful against the
version the self-hosted runner is about to use.

Unpinned means the newest release, named explicitly, never whatever npm
settles on. Both workflows install Renovate through `.github/actions/renovate`,
which reads the newest version and its `engines.node` from the registry, sets
up a Node in that range and installs exactly that version with
`--engine-strict`. Node therefore follows Renovate, not the Node LTS: Renovate's
engines trail the LTS by months, and on a Node they do not accept, a bare
`npm install renovate` quietly falls back to the newest release that does — on
Node 26 that was 37.440.7, two years old. Asking for the exact version leaves
npm nothing to fall back to, so a mismatch fails the install instead of
passing the checks against an engine nobody runs.

The repository also carries its own `renovate.json5` pointing at its own preset,
so the policy is applied to the workflow it just acquired and is exercised
against live traffic rather than only asserted. It is the one place that
extends the branch rather than a tag, because a preset that pinned itself
would need a release to adopt its own release.

WARNING: `--strict` does not check option values. A misspelt strategy or
update type passes validation and is then ignored at runtime, so a value read
off the documentation is worth reading twice.

## Overriding it

A repository that needs something different keeps its own settings beside the
`extends` line; a repository-level value wins over the preset. `setup_lab` does
this: it adds custom managers for its digest-pinned container images and holds
its stateful backends behind an explicit upgrade decision.

WARNING: labels are the exception. `addLabels` accumulates across every
matching rule rather than being replaced, so a repository rule that sets
`automerge: true` on an update the preset holds for a decision restores the
merge but keeps the `needs-decision` label, and the pull request then merges
itself while still announcing a decision nobody made. `otelcol-otelbox` did
exactly this to move each Collector release, v0 modules included, as one
self-merging branch. A rule that restores automerge resets the labels in the
same rule — `"addLabels": null` clears what the preset added, and `labels`
states the full set the branch should carry instead:

```json
{
  "matchPackageNames": ["go.opentelemetry.io/collector/**"],
  "matchUpdateTypes": ["minor", "patch"],
  "automerge": true,
  "labels": ["dependencies", "gomod", "automerge"],
  "addLabels": null
}
```
