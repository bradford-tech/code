# Build-fix playbook

The operating manual for fixing a broken BradfordCode build — written for the
`claude-build-fix.yml` CI loop, equally useful to a human. This file is
**tracked** precisely so the CI fix session has it; keep it current when a new
failure class or gotcha is discovered.

## What this repo is

A **build recipe**, not an editor source tree. Each build downloads upstream
Microsoft VS Code source at the commit pinned in `upstream/stable.json`,
applies `patches/*.patch` plus a `product.json` overlay plus a `src/stable/`
file overlay, then compiles and packages a macOS arm64 app (and a linux-x64
remote extension host). When upstream releases a new version, one or more
patches usually stop applying — that is the normal failure this playbook fixes.

## The three substitution mechanisms

1. **Token replacement** — patches contain literal placeholders
   (`!!APP_NAME!!`, `!!BINARY_NAME!!`, `!!GH_REPO_PATH!!`,
   `!!RELEASE_VERSION!!`). `apply_patch()` in `utils.sh` substitutes them into
   a temp copy before `git apply` and restores the original file afterwards.
   **A patch file must keep its `!!TOKEN!!` placeholders.** If you regenerate a
   patch, produce it from a tree where the tokens were applied RAW (no
   substitution) so `git diff` reproduces the tokens. If a patch ever contains
   a literal `BradfordCode` where `!!APP_NAME!!` should be, run
   `git checkout -- patches/` before anything else — committing it breaks the
   token mechanism for every future build.
2. **`product.json` overlay** — the repo-root `product.json` is jq-merged over
   upstream's in `prepare_vscode.sh`, which also sets many fields
   imperatively.
3. **`src/stable/` overlay** — files copied wholesale into `vscode/` before
   patching (icons, letterpress SVGs, `code.icns`).

## Patch ordering

`NN-area-description.patch`. `00-*` are mutually independent. In multi-digit
groups (`10-*`, `11-*`, `12-*`) index N depends on indices 0..N-1 of the same
group. `patches/osx/` applies after the top-level patches. Patches apply
**sequentially against one tree** — later patches legitimately depend on
earlier ones.

## Step 1 — Diagnose

```bash
gh run view <run-id> --log-failed
```

Historical failure classes, most→least common:

- **Patch apply rejections** after an upstream version bump (the `00-ext-github-*`
  pair is the most fragile; 1.133.0 broke four patches at once).
- **TypeScript errors in `compile-src`** from dangling references after our
  patches remove code upstream now uses.
- **tsgo/tsb compiler divergence** — a type error in a *pristine upstream* file
  that only the build-mode compile sees. See "Two type-checkers" below.
- **`vscode-min-prepack` ASCII hygiene check** rejecting non-ASCII regex
  literals introduced by a patch.
- **Native module ABI mismatch** (`NODE_MODULE_VERSION`) after a Node version
  bump — check `.nvmrc` against upstream's `vscode/.nvmrc`.
- **Node patch-version floor.** Upstream's `build/npm/preinstall.ts` rejects
  any Node older than `vscode/.nvmrc` within the same major ("Please use
  Node.js v24.22.3 or newer"), and CI installs the version in *our* `.nvmrc`.
  1.149.0 raised it 24.22.1 → 24.22.3. Bump `.nvmrc` with every pin bump that
  raises upstream's.
- **Package-manager migration.** 1.146.0 moved upstream from npm to pnpm
  (`packageManager: pnpm@x.y.z`): every `package-lock.json` and the root
  `.npmrc` vanished, so five patches failed with "No such file or directory"
  and `npm ci` could not run. Native-build settings moved from `.npmrc` to
  the `nativeBuild` field of each install root's `package.json`.
  `prepare_vscode.sh` now installs the pinned pnpm via upstream's
  `build/azure-pipelines/common/installPnpm.ts` and runs
  `pnpm install --frozen-lockfile`; see "Lockfile hunks (pnpm)" below.
- **Packaging-only features that assume Microsoft's Electron build.** Product
  builds download Electron from `product.electronArtifactFeed`; ours use stock
  GitHub Electron. 1.144.0's `generateNodeCompileCache` failed in
  `vscode-darwin-arm64-min-packing` with "produced 0 arm64 version-tag
  directories": stock Node appends `-<uid>` to the cache tag and ignores
  `readOnly`. Patched out by `00-build-disable-node-compile-cache.patch`
  (guarded by `./dev/test-node-compile-cache-gate.sh`). `ci-verify.sh` stops
  before packaging, so this class only reproduces by running the packing task.

- **Transient Apple-service failures in `Sign + notarize + DMG`** — codesign's
  timestamp service or the stapler's CloudKit ticket lookup
  (`NSURLErrorDomain -1005 "The network connection was lost"`, stapler
  `Error 68`). Not a patch problem: both calls go through
  `build/osx/codesign-with-retry.sh` (guarded by `./dev/test-codesign-retry.sh`);
  if a new message slips past its `TRANSIENT_PATTERN`, widen the pattern there.

- **`build-reh` dies in `Install build dependencies` with
  `Temporary failure resolving 'archive.ubuntu.com'` / `security.ubuntu.com` /
  `azure.archive.ubuntu.com`** — the Ubuntu mirrors' DNS is down (2026-11-11,
  actions/runner-images#15296), not anything in this repo; `packages.microsoft.com`
  keeps resolving on the same runner. The step retries 3× with backoff under a
  `timeout` and then exits 1 with `::error::apt could not fetch build
  dependencies`. Re-run the job once `nslookup archive.ubuntu.com` works from any
  Linux runner. Guarded by `./dev/test-pr-report-gating.sh`, which also asserts
  that `report-pr-success` / `report-pr-failure` wait on `build-reh` — a PR is not
  green until both artifacts built.

**Check which job failed before assuming it's a patch problem.** `release`
failures look like build failures in the issue text but have nothing to do with
patches. If `build` and `build-reh` are green, skip straight to the release job's
log — see "Release-job failures" below.

## Release-job failures

The `release` job runs ~15 minutes after checkout, and **main moves under it**
(dependabot bumps action pins inside `.github/workflows/`). Anything that cuts a
branch from the run's own `GITHUB_SHA` is racing.

`GITHUB_TOKEN` is a GitHub App token with **no `workflows` permission**, and
there is no `workflows:` key for `permissions:` — it cannot be granted. So a push
is rejected whenever the pushed branch's workflow files differ from the default
branch's:

```
! [remote rejected] release/X -> release/X (refusing to allow a GitHub App to
  create or update workflow `.github/workflows/claude-build-fix.yml` without
  `workflows` permission)
```

The trap: GitHub compares the branch's workflow files **against the default
branch**, not the diff of the commits being pushed. A release commit touching
only `upstream/stable.json` + `latest.json` is still rejected, so the error names
a file the commit never touched and reads like a permissions bug rather than the
staleness bug it is. Cost run 33795347082 a full release after both builds had
already passed.

Fix pattern: `git fetch origin main` and cut the branch from `FETCH_HEAD`,
re-applying generated files on top — never from the checked-out SHA. Guarded by
`./dev/test-release-branch-race.sh`, which extracts and runs the real workflow
step, so it cannot drift from the step it guards.

**Fixing this class means editing a workflow file, which the fix-loop's own
`claude[bot]` token may likewise be unable to push.** If the push is rejected,
say so in the PR/issue and hand it to a human rather than routing the change
somewhere else — a shell script called *from* the workflow still requires editing
the workflow.

## Two type-checkers (tsgo vs tsb)

Since 1.138.0, `compileTask` in `build/lib/compilation.ts` type-checks **twice**:

- `spawnTsgo(...)` — `@typescript/native`, the **Go** compiler, `--noEmit`. Logs
  `Finished compile-src <tsconfig> with N errors`. Runs in dev *and* build mode.
- the `tsb` emit pipeline — imports `typescript`, which `package.json` aliases to
  `npm:@typescript/typescript6`, the **JS** compiler. Logs
  `Finished compilation with N errors`. Build mode only (`transpileOnly: false`).

**They disagree.** 1.138.0 shipped `codexProviderConfiguration.test.ts` with three
`const client = new TestConfigurationClient(() => ...client.readCount...)`
self-referential initializers: tsgo accepts them, the JS compiler rejects them
with TS7022/TS7024 circularity. Upstream's dev loop and PR gate only run tsgo, so
the defect shipped; our release build runs `vscode-min-prepack` →
`compile-build-without-mangling` → the tsb path, and fails.

Consequences for diagnosis:

- A log containing **both** `compile-src ... with 0 errors` and
  `compilation with N errors` is not a contradiction — it is this split. The
  `compilation` line is the authoritative one.
- `npm run compile` (and so `ci-verify.sh` **without** `--full`) uses the dev path
  and **cannot reproduce this class**. You must use `--full`.
- The failing file may be pristine upstream code that no patch touches. Grep
  `patches/` for it before assuming we broke it.
- Fix by adding the explicit annotation the JS compiler wants
  (`const client: TestConfigurationClient = ...`); it is a no-op for tsgo.

### Type-checking on a RAM-constrained runner

`npm run gulp vscode-min-prepack` hardcodes `--max-old-space-size=8192`. On a
runner with less than ~8 GB it OOMs (`FATAL ERROR: Ineffective mark-compacts`,
`Abort trap: 6`, exit 134) **after ~60 min and before the reporter prints the
type errors** — so a genuine type failure looks like an infra crash. Whole-program
`tsc6 --noEmit` OOMs the same way.

Bounded workaround — type-check just the suspect file's dependency closure with
the same compiler the build uses:

```bash
cd vscode
cat > src/tsconfig.check.json <<'EOF'
{ "extends": "./tsconfig.json", "include": ["./typings", "<path to file>.ts"] }
EOF
node node_modules/typescript/bin/tsc6 -p src/tsconfig.check.json --noEmit
rm src/tsconfig.check.json      # never commit it
```

Runs in minutes. The narrow program emits extra `TS2591`/`TS7006` noise because
it drops most of the `types`/`typings` graph — that noise is **identical with and
without your fix**, so always run it both ways and compare only the error codes
you are targeting.

## Step 2 — Enumerate every broken patch

```bash
./dev/dry-apply-patches.sh                 # against the staged vscode/ tree
./dev/dry-apply-patches.sh --commit <sha>  # roll the tree forward first
./dev/dry-apply-patches.sh --verbose       # full rejection text
```

`prepare_vscode.sh` halts at the *first* rejection, so a failing build log
names exactly one patch even when several are broken. Dry-apply continues past
failures and names them all. **Never** hand-roll a loop that stops at the first
failure, and **never** `git apply --check` each patch against a pristine tree —
later patches depend on earlier ones and will report false breaks.

## Step 3 — Fix, then verify BEFORE pushing

```bash
CI_BUILD=yes ./dev/ci-verify.sh --commit <target-sha>   # prepare + npm ci + compile
CI_BUILD=yes ./dev/ci-verify.sh --full ...              # adds vscode-min-prepack (minify + ASCII check)
./dev/ci-verify.sh --skip-prepare                       # re-run compile only (fast inner loop)
```

Patches *applying* is necessary, not sufficient — the compile runs after, and a
type-level mistake never shows up in a dry-apply. The efficient inner loop:

1. Prototype the fix by editing `vscode/` directly; `--skip-prepare` re-runs
   the (incremental) compile in minutes.
2. When it compiles, regenerate the patch from the tree's diff (tokens intact).
3. Run one full `ci-verify.sh` from a clean tree to prove the regenerated
   patch reproduces the fix.

State the verification tier you actually reached in the PR body ("compile
passed", "full prepack passed", or "could not verify: <why>"). Never imply a
verified fix without a passing run.

## Lockfile hunks (pnpm)

Patches that change dependencies (`00-remote-add-missing-dependencies`,
`00-vsce-use-custom-lib`, `20-keymap-*`, `21-policy-*`,
`51-ext-copilot-remove-it`) carry
`pnpm-lock.yaml` hunks, and the install is `--frozen-lockfile`, so the
lockfile must match `package.json` exactly. Never hand-edit those hunks;
regenerate them. With the tree staged at "all earlier patches applied" and
the patch's `package.json` edits in place, run this in the affected install
root (`.`, `build/` or `remote/`; each has its own `pnpm-lock.yaml`):

```bash
pnpm install --lockfile-only --ignore-scripts
```

Then `git diff` the lockfile into the patch.

- `pnpm-workspace.yaml` has `strictDepBuilds: true`. A swapped native package
  (e.g. `@vscodium/policy-watcher`) needs its own `allowBuilds` entry
  (`'<name>@<exact version>': true`), or the install fails.
- `minimumReleaseAge` (7 days) applies to new resolutions. A just-published
  `@vscodium/*` version will not resolve until it ages, unless it is listed in
  `minimumReleaseAgeExclude`.
- Per-package settings that used to live in `.npmrc` become exported
  `npm_config_*` env vars in `prepare_vscode.sh`. pnpm passes the caller's
  environment through to install scripts (e.g.
  `npm_config_build_from_source_native_keymap=no`).
- A `separateRoots` entry in `build/npm/dirs.ts` for a directory we delete
  (`extensions/copilot`) makes postinstall fail. Remove it in the patch that
  removes the directory.
- 1.147.0 moved `extensions/copilot` (and `chat-lib`) from a separate root
  into the **root** workspace: `pnpm-workspace.yaml` `packages`,
  `workspaceMembers`/`layoutRoots` in `build/npm/dirs.ts`, and the root
  `pnpm-lock.yaml` importers. `51-ext-copilot-remove-it` removes all three;
  regenerate the root lockfile after dropping the workspace entries.
- 1.148.0 renamed `@github/copilot-sdk` → `@microsoft/copilot-sdk`, so every
  import line `51-ext-copilot-remove-it` edits or deletes conflicted. A 3-way
  cherry-pick resolves those mechanically (take the patch side when upstream's
  side is the base with only the package name changed). The real work is
  upstream code that newly imports modules the patch deletes
  (`copilotBuiltinSkills`, `copilotSlashCommandCompletionProvider`): keep such
  a module and alias its SDK types locally rather than chasing importers. Run
  a relative-import resolver over `src/` on both the old and new stacks and
  diff the results; grep is not enough.
- When upstream drops a native dependency from its own tree, it also drops
  the `allowBuilds` entry — but a `@vscodium/*` swap may still pull it in.
  1.149.0's `@vscode/vsce@4.1.1` no longer needs `keytar`, so upstream removed
  `keytar@7.9.0: true` from `build/pnpm-workspace.yaml`; our
  `@vscodium/vsce@3.6.1` still depends on it and the `build/` postinstall died
  with `ERR_PNPM_IGNORED_BUILDS`. `00-vsce-use-custom-lib` now re-adds it.
  This class only shows up in `ci-verify.sh`, never in a dry-apply.
- A dependency line that upstream both **moves and re-versions** loses the
  patch's deletion of it without any conflict. 1.150.0 moved
  `@microsoft/copilot-sdk` within root `package.json` dependencies; the
  cherry-picked `51-ext-copilot-remove-it` conflicted only on the neighbouring
  `@devcontainers/cli` line, and the SDK dependency silently stayed. Grep the
  resolved `package.json` for every dependency the old patch removed.
- When upstream bumps a package we swap for a `@vscodium/*` fork, check the
  fork still has every API upstream now calls. 1.150.0 bumped `native-keymap`
  to 3.5.0 and started calling `getKeyboardLayouts()` (Wayland multi-layout),
  which no `@vscodium/native-keymap` release has; `20-keymap-use-custom-lib`
  now calls it optionally via a local helper.
- When upstream drops the dependency a patch exists to move or swap (1.147.0
  removed `tree-sitter` from `build/package.json`, emptying the old
  `30-build-add-missing-dependencies`), delete the patch rather than rebasing it.

### Rebasing a large patch: cherry-pick, don't hand-merge

For a patch too large to resolve hunk by hunk (`51-ext-copilot-remove-it` is
~160k lines), get a real 3-way merge. In `vscode/`, `git fetch --depth 1` the
**previous** pin, apply the old patch stack there (raw, one commit per patch),
then apply the rebased stack on the new pin and `git cherry-pick --no-commit`
the old patch's commit on top. Most files auto-merge; resolve modify/delete
conflicts with `git rm`. Then re-run the dangling-import check below, because
new upstream files will not show up as conflicts.

## Regenerated-patch checklist

- **Deletions survive?** `git apply --reject` cannot delete a file whose
  content drifted and emits **no** `.rej` for it — the deletion silently
  vanishes from a regenerated patch. Compare `deleted file mode` counts old vs
  new.
- **No dangling imports** of modules the patch deletes.
- **New upstream files** importing something we remove? Grep the removed
  package across `src/` (1.133.0 added three files importing the removed
  `@github/copilot-sdk`).
- **Local type aliases still match usage.** An alias standing in for a removed
  SDK type goes stale silently: 1.133.0's `getPermissionDisplay` grew from
  reading one field to nine, and the inherited `{ kind: ... }` alias applied
  cleanly then failed the build with ten TS2339s. Grep every property access
  against the alias.
- **A bare `any` alias breaks callbacks.** Under `noImplicitAny`, a callback
  on a value derived from an `any` alias (`rpc.foo(x).catch(error => …)`,
  `d.toolRequests?.some(request => …)`, `s.fields.map(f => …)`) gets no
  contextual type and fails with TS7006. 1.151.0's new
  `copilotNextActionPrediction.ts` hit twelve of these. Give the alias a
  minimal structural stand-in (methods returning `Promise<any>`, arrays typed
  as arrays), or annotate the callback parameter.
- **New upstream tests of removed code.** Upstream adds tests to files we
  keep (1.151.0: `extensions/github/src/test/github.test.ts` imports the
  `copyVscodeDevLink` that `00-ext-github-remove-vscodedev` deletes). The
  dangling-import check finds the missing module; also grep for removed
  *exports* of modules that still exist.

## Pin consistency

A PR-triggered build always builds the version pinned in
`upstream/stable.json` — not the version your patches target. If the fix is
for a newer upstream tag, the fix PR **must also bump `upstream/stable.json`**
(both `tag` and `commit`), or the PR build clones the old tree and fails
instantly. This exact miss cost an attempt on 1.134.0.

**The commit hash must be the git tag's, not the update API's.** Microsoft's
update API and git tag can name different commits for the same version
(1.134.0: API `110a328`, tag `474a349` after a re-tag), and `get_repo.sh`
silently builds the git-authoritative hash. Always resolve the pin with:

```bash
git ls-remote https://github.com/microsoft/vscode.git "refs/tags/<tag>"
```

Symptom of getting this wrong: dry-apply and ci-verify green on the staged
tree, while CI rejects the same patches with "patch does not apply" in
seconds — you are verifying a commit CI never builds. If CI failures make no
sense against your local tree, compare `git rev-parse HEAD` in `vscode/`
against the failing build log's "checkout" / get_repo output (it prints a
warning when it swaps hashes) before touching any patch.

## Warm start (CI loop)

Before touching anything: read the failure issue's thread (prior attempt
comments) and look for an existing fix PR:

```bash
gh pr list --search "Refs #<issue> in:body state:open" --json number,headRefName,author
```

If one exists and its author is `claude[bot]`, read its commits and comments,
then **push to its branch** (`git fetch origin && git switch <headRefName>`).
Duplicate PRs split the fix across orphan branches that can never merge.

### When the existing fix PR is already green

**A green fix PR does not stop the nightly cron.** The cron builds `main`, so it
keeps failing with the original rejection until that PR *merges* — the new
failure issue comment is expected, not evidence that the fix is wrong. Attempts
2, 3 and 4 of the 1.137.0 incident were each spent re-diagnosing a build that
#70 had already fixed.

Confirm, don't rebuild:

1. `gh pr checks <pr>` green, and `gh pr view <pr> --json mergeStateStatus,reviewDecision`
   showing `BLOCKED` / `REVIEW_REQUIRED` → the blocker is human review, not the
   patches.
2. Check the failing run's `MS_COMMIT` against the branch's `upstream/stable.json`
   pin. If they agree, you are not in the pin-swap trap and the patches are fine.
3. Re-run the cheap integrity checks (dry-apply, deletion-set and token counts)
   to confirm the branch has not gone stale, then **say so on the PR and stop.**

Do not open a second PR, and do not push a no-op or cosmetic commit to look
busy: that re-runs a ~25-minute build and can turn a green PR red, destroying
the one asset the incident has.

The loop terminates itself — at `FIX_ATTEMPT_CAP` (5) `claude-build-fix.yml`
swaps `build-failure` → `needs-human`, after which the cron only records
recurrences instead of dispatching. Adding `needs-human` early is the supported
way to stop burning attempts on a fix that is already done.

## Non-interactive session rules (CI loop)

The fix session runs headless (`claude -p` via the Agent SDK). Two things
follow that do not hold in an interactive terminal:

- **Ending a turn ends the run.** There is no user to answer a question or
  say "continue". The SDK returns a *successful* result the moment the
  assistant stops calling tools, and the workflow cannot tell that from a
  finished fix.
- **Background tasks never report back.** Completion notifications are not
  delivered in headless mode, and the background shell is killed about five
  seconds after the result returns. A turn that ends "waiting for the
  notification" has silently thrown the whole session away.

Issue #96 spent two attempts exactly this way: each rebased all six broken
patches in ~7 minutes, started `ci-verify.sh` in the background, ended the
turn to wait, and the job finished green with nothing pushed. The workflow
now sets `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1` (no `run_in_background`,
no auto-backgrounding of commands that hit their timeout) and
`BASH_MAX_TIMEOUT_MS=5400000` so one foreground `ci-verify.sh` call can run
to completion. Run long commands in the foreground with an explicit timeout;
if something must outlive one tool call, `nohup ... > log 2>&1 &` and poll
the log with `sleep` loops. Never end a turn before the PR exists.

The "Summarize Claude session" step prints a redacted outline of the session
(assistant prose, tool names, truncated commands) to the job log, so the next
green-but-empty run can be read without reproducing it locally.

## Loop contract

- One PR per issue. The PR body must contain `Refs #<issue>` on its own line —
  the cron's `report-pr-failure` job parses it to dispatch the next iteration.
- Never push to main. Never force-push. Never merge.
- When the PR's build goes green, the cron hands it to a human for review;
  when a release for the tag succeeds, the issue closes automatically.
