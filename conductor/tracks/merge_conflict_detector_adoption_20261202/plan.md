# Plan: read-only merge-conflict detector adoption

## Scope and ownership

This task owns the new `.github/workflows/merge-conflict-reconcile.yml` and this
plan. It adds a small caller of repository-standards' reusable reconciliation
workflow at `aeacff32cb94f989d5bd8a6b71ae4721b1fbaac1`, using that exact revision
for both the workflow reference and its central-source input.

Existing CI, data refresh, documentation deployment, dependency updates,
scientific source, game-provider integration and other Conductor tracks retain
their current owners. This task changes no project runtime or model behavior.
The central implementation executes in its own checkout and uses its qualified
runtime; it does not install or execute this repository's application.

The caller observes PR changes, main pushes, other workflow activity, manual
requests and a daily schedule. Its only permissions are `contents: read` and
`pull-requests: read`. It inherits no secrets and has no local execution steps.
The shared job has a 12-minute timeout. Self-reconciliation workflow wakeups are
excluded and repository reconciliation is serialized.

Artifacts and bounded proposals are advisory. No model execution, branch write,
PR update, automatic merge, data acquisition, dashboard deployment or scientific
acceptance is granted by this adoption.

## Task

- [x] Read AGENTS.md, README, CONTRIBUTING and the owning Conductor workflow and
  registry. Observe base `36d5a106c0dcbb8884b91877e62aec1cea0478a0` and actual Git
  tree `14d5dd97fe79f358e5285a5ffe2dc8d2932605d1`.
- [x] Inspect all 22 current open-PR file inventories. The new caller and this
  record were absent and unclaimed; preserve neighboring workflow ownership.
- [x] Render the new caller from the canonical immutable central renderer.
- [x] Validate the actual rendered caller's source, event, permission,
  concurrency and recursion boundaries using Python 3.15.2 and PyYAML 6.0.3.
  Unique YAML keys, matching immutable pins, the shared source-only checkout,
  bounded timeout and run-number/event-focus wiring all passed.
- [ ] Commit the scoped task and attach its task summary using Git Notes.
- [ ] Publish a reviewable PR while shared-source qualification is pending;
  observe applicable native checks on its actual head. Merge only after central
  qualification and the applicable consumer gates pass.
- [ ] Observe receiving-main reconciliation after normal integration and retain
  the source/run identity before marking adoption complete.

## Validation and completion boundaries

`conductor/workflow.md` excludes non-code YAML/Markdown from its per-code-file
test-generation check and requires CI-relevant validation. The shared renderer
and controller have their own focused regressions. This adoption requires local
caller-boundary checks and native consumer execution, with the repository's
existing test, lint, coverage and link-check requirements preserved.

Application dependencies, Paignia native compilation and model test execution
are separate from this YAML-only source preparation. No runtime declarations,
locks, tests or existing CI gates are weakened to qualify it. Existing native
checks on the unchanged base are historical baseline evidence, not a result for
this candidate. The track is not complete or archived at source preparation.

Local `actionlint` and `zizmor` were unavailable. The project application and
Paignia test environments were not installed or executed for this additive
caller; no model downloads or dependency changes were performed. Native consumer
checks and receiving-main operation remain pending. Existing base checks passed
on the three supported operating systems, but they are not candidate evidence.


## Current shared implementation — P8

The receiving target for this PR is now central commit `815472862ddc38564816363f1d7d98a9a83306dd`,
built from implementation source `521a9fdce31ffec7995f66caf545c18e4e472024`. This supersedes the
prior receiving pin recorded above; earlier native validation and limitations
remain historical evidence for the unchanged consumer application source.

The current generated caller has SHA-256 `b37f2d2dc9529984fa4344798b0f81b156fff1c3ef44cacbc79c99b020fb33f1`
and Git blob `b6026f5074633270fee39c09e35364cf480eca6d`. Its parsed observer contract passed with
both immutable references matching, one read-only job and no inherited secrets.
The shared provider adds bounded query-size recovery while retaining complete
pagination and the existing request, time and byte limits. Fresh hosted checks
on this resulting PR head and receiving-branch delivery remain required.
