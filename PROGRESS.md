# Progress

## Unreleased

- **The family's version scheme and `scripts/release-target.cs` are adopted,** on 2027-01-01, on the
  maintainer's word, as decided 2026-11-10 (below). The exemption from `release-target` lapsed that day, so
  `check` failed until this. The next release is tagged `v2027.1.MMDD`.
  - `release.yml` takes the version, the tag and the ids from the script, in place of its own bash. A version
    that is not `YYYY.Q.MMDD`, or is below the newest on nuget.org, is refused before anything is built.
  - `scripts/repo-conventions.cs` is the template's current copy. New in it here: each instruction file is
    held to 40 KB, and the root's is 9.
  - The root `AGENTS.md` says where a lesson that another repository could use goes.
  - `CONTRIBUTING.md` said the tag becomes the assembly version. It never did: the released `2026.11.16` has
    the assembly version `2026.4.1116.1702`, the time of its build, and the tag as `PublicVersion` metadata.
  - Not taken: .NET 11, which waits for bleedink.com. Not yet exercised by a tag.
  - Verified on Windows: build with warnings as errors, 169 of 169 tests, and `check`, which conforms. The
    script took `v2027.1.101`, and refused `v2026.11.16` as malformed and `v2026.4.1231` as older than what
    nuget.org lists. A pack at `2027.1.101` held the one declared package, by the name the push step builds.
    Against the old `release.yml`, `PackagingTests` fails. The container image is left to CI.

## Released in 2026.11.16

**Decided 2026-11-16: release now, as `v2026.11.16`.** It ships the ReadyToRun fix and is the first
tag through the named-package release steps, so those are exercised before the 2027 scheme change
rather than alongside it. Released from `b146367`: the preflight and CI were green first, every
release step succeeded, the GitHub Release carries the `.nupkg` and the six named archives, and
nuget.org listed `2026.11.16` at 17:14Z, twelve minutes after the push. The sample, built from an
empty package folder, restored it from nuget.org, and `/files` served a listing.

Build and CI changes from `plans/00004` in Bennewitz.Ninja.Templates, the family's standard build
properties. None changes what a user of the package or the server sees.

- `IsContinuousIntegration` is gone and AutoVersioning is `2026.3.916` (`1f16364`).
- Central package management (`f10c674`): every version is in `Directory.Packages.props`, and the
  sample keeps its `$(FileServerVersion)` through a conditional `PackageVersion`; the tests gain
  AutoVersioning. Every package resolves as before. Both Dockerfiles copy `Directory.Packages.props`
  before the restore (`762cdd9`); CI builds only `Dockerfile`. `Dockerfile.bundle` has since been
  built locally (see the `NuGet.config` entry below).
- `scripts/repo-conventions.cs` evaluates every project against the family's build properties
  (`f10c674`, `514fec0`).
- The `nuget` topic is required only where `packages.push` names an id: `scripts/repo-conventions.cs` is
  the template's current copy again (Templates `fb6961a`).

From the Inspections consolidation (`plans/00009` in Bennewitz.Ninja.Templates), which
`repo-conventions` does not check:

- The tests reference `Bennewitz.Ninja.AssemblyQuality` `2026.4.1031`, the template's pin, and
  `Architecture/AssemblyQualityTests` runs BNAQ1001, BNAQ1002, BNAQ1004 and BNAQ1005 over the compiled
  library. It departs from the template's on purpose: BNAQ1002 names `Markdig` and `ColorCode`, which
  the library references directly, so it inspects something and asserts it did. A planted public
  method returning `MarkdownPipeline` with a defaulted token failed BNAQ1001 and BNAQ1002.
- `NuGet.config` is the template's again, with its warning about a subdirectory mapping a pattern
  to nuget.org.
- **Decided 2026-11-10, and done 2027-01-01: the version scheme changes at the first 2027 release.** Until then this
  repository releases `vYYYY.M.D` and does not adopt `scripts/release-target.cs`: a quarter-scheme
  version such as `2026.4.1110` sorts below the published `2026.9.23`, so nuget.org and every update
  would keep treating 2026.9.23 as newest. The first release of 2027 adopts `release-target.cs`
  and `YYYY.Q.MMDD` (`2027.1.MMDD`), which sorts above every earlier version.

Separately, the departures from `templates/bbpkg` that the Templates session's audit of `7205fc5`
found, which `repo-conventions` cannot see:

- `release.yml` reads `NUGET_USER` from a repository variable instead of a secret (`c99c92a`). The
  preflight logged in as `JanusMael` from the variable alone, and the secret is deleted.
- The release names what it publishes. `packages.push` lists `Bennewitz.Ninja.FileServer`, and
  `packages.local` is empty. The push and the GitHub Release take their ids from `packages.push`,
  and the six archives are named per RID. `scripts/assert-packages.cs` (the template's copy)
  checks the packed output in CI's new `pack` job and before the push, and `PackagingTests` checks
  the project files. A tag with `NUGET_USER` unset is now refused rather than released without
  its package. `PackagingTests` departs from the template on purpose: a project counts as packable
  unless it sets `IsPackable` to `false`, since the template's explicit-`true` test would miss a
  new library that says nothing (`89ca5c9`, CI green including the new `pack` job). Not yet
  exercised by a tag: the pack, assert and push loop were rehearsed locally against a solution
  pack.
- `publish/Publish-Rid.ps1` passes `-p:PublishReadyToRun=true`. The `ReadyToRun=true` it passed
  before is not an SDK property: a publish under each name showed no ReadyToRun header on the app's
  assemblies before and one after. The `win-x64` binary grows from 104.5 MB to 124.3 MB, and the
  published archive's binary starts and serves. `Smoke-Test.ps1` publishes without ReadyToRun, so
  CI still smoke-tests a non-ReadyToRun build. User-visible, so in the CHANGELOG (`32dd506`).
- `NuGet.config` is the template's: sources cleared, nuget.org only, `*` mapped to it. The sample's
  `nuget.config` maps its own package to both the local feed and nuget.org, and restates `*`:
  its patterns under the `nuget.org` key replace the root's for that key (a mapping under another
  key merges), so without `*` every other package fails `NU1100`. Both
  Dockerfiles copy `NuGet.config` before the restore. Restored into empty package folders: the
  solution, the sample at its default `2026.9.2`, and the sample at a local-only
  `2026.9.25-local.t1733`. Both images build locally, `Dockerfile.bundle` with a throwaway
  `FilesRoot/`, which settles the note above that its copy of the restore fix was unbuilt
  (`1dcda1b`).
- Tests run on xunit.v3 3.2.2 over Microsoft.Testing.Platform, with TrxReport 1.9.1; VSTest,
  `xunit.runner.visualstudio` and coverlet are gone, and the project is an executable.
  `global.json` is the template's (SDK 10.0.400, `latestFeature`, the platform as runner), and every
  workflow's `setup-dotnet` reads it. v3 required a source-location constructor on the three skip
  attributes and `TestContext.Current.CancellationToken` on 69 calls, threaded as each class's
  `Cancel` as bbapi and bbweb do. 165 pass on Windows, none skipped; forcing `WindowsFact` to skip
  reported 6 skipped and none failed, so the skip attributes still work under v3 (`e2decd9`).
  WSL's Ubuntu SDK (10.0.112) is below the pin, so WSL now has 10.0.401 from `dotnet-install.sh`
  in `~/.dotnet`, first on `PATH` through `~/.profile`. On Linux (ext4) the suite runs 158 passed,
  7 skipped (the Windows-only tests), 0 failed.
- The sample's `FileServerVersion` default is `2026.11.16`, the current release, per
  CONTRIBUTING's release step 4, moved once nuget.org listed it.
- CI's sample step builds against the package the run just packed. It had passed no
  `FileServerVersion`, so it restored the published release from nuget.org, as its comment said it
  did not. `build` now sets a run-unique `PublicVersion`, `YYYY.M.D-ci.r<run>.a<attempt>`, before
  the build, and passes it to the sample. nuget.org never has that version, so the restore can only
  succeed from the local feed. Rehearsed on Linux with an empty packages folder: the sample restored
  `2026.9.25-ci.r9999.a1`.
- **Synced to Bennewitz.Ninja.Templates `2026.4.1031`** (#12), on 2026-10-31.
  `scripts/repo-conventions.cs` and `scripts/assert-packages.cs` are that release's. The family's
  friend grants: `AssemblyInfo.InternalsVisibleTo.cs`, written by `grants`, an empty `.External.cs`,
  and a root `Directory.Build.targets` that links both and nothing else, since this repository maps
  `PublicVersion` to `Version` rather than the template's way round. The library opts out with
  `SolutionFriendGrants=false` and keeps its one grant, to the tests, so the CLI still sees only its
  public API, as `AGENTS.md` now says. The tests move to xunit.v3 `4.0.2`, Templates' xunit part 2,
  and TrxReport is gone: nothing passed `--report-trx`. The library stays not trimmable, which
  passes while no project here sets a trimming property, as #12 said.
- **Synced to Bennewitz.Ninja.Templates `2026.4.1103`**, on 2026-11-03. `scripts/repo-conventions.cs`
  is that release's, which also checks that markdown is checked out as LF; the root `.gitattributes`
  already does. `Microsoft.VisualStudio.Threading.Analyzers` `18.12.1` is referenced privately from
  the root `Directory.Build.props`, with only `VSTHRD101` and `VSTHRD110` on: the family's decision
  of 2026-11-03. Neither reports anything here. Build, 165 of 165 tests, pack, `assert-packages`,
  the sample against the local feed, the smoke test, and `check`, which conforms, pass on Windows.
  The packed nuspec gains no dependency.
- **`.gitignore` ignores `packages/`**, as the template's does. CI packs into `./packages/Release`,
  and a local run of the same step left a folder that `check` read as a top-level directory without
  an `AGENTS.md`.
- **Synced to Bennewitz.Ninja.Templates `2026.4.1109`**, on 2026-11-09. The scripts were already that
  release's; it moves the pins: AutoVersioning `2026.3.916` to `2026.4.1031`, whose diagnostics are
  `BNAV00` to `BNAV04` from `2026.3.928` on, and xunit.v3 `4.0.2` to `4.0.3`. Build with warnings as
  errors, 165 of 165 tests, pack, `assert-packages`, and `check`, which conforms, pass on Windows.
  The package does not change.
- **Synced to Bennewitz.Ninja.Templates `2026.4.1111`**, on 2026-11-11, on the maintainer's word.
  - `scripts/repo-conventions.cs` is that release's. It fails a repository whose `packages.push`
    names an id but whose release does not resolve through `scripts/release-target.cs`.
  - That rule is set aside here by `"exempt"` in `.github/repository.json`, for the version-scheme
    decision above. The exemption lapses on `2027-01-01`, and `check` then fails until
    `release-target.cs` is adopted.
  - `Bennewitz.Ninja.CodeQuality` `2026.4.1104` is referenced privately, every rule at its default,
    and reports nothing here.
  - Verified on Windows: build with warnings as errors, 169 of 169 tests, the sample built against
    the packed package and its smoke test, pack, `assert-packages`, and `check`, which conforms. The
    package does not change.
- **Synced to Bennewitz.Ninja.Templates `2026.4.1113`**, on 2026-11-13, on the maintainer's word.
  - `scripts/repo-conventions.cs` is that release's: `QualityPins.Required` names
    `Bennewitz.Ninja.CodeQuality` beside AssemblyQuality, and MSBuild's `-getProperty` JSON is read
    from the first `{` to the last `}`. `scripts/assert-packages.cs` was already that release's.
  - `Bennewitz.Ninja.CodeQuality` `2026.4.1104` to `2026.4.1111`, which reports nothing here.
  - That release's `release-target.cs` floor and its doc lines are not taken: this repository has no
    `release-target.cs` until the first release of 2027 (the exemption above).
  - Verified on Windows: build with warnings as errors, 169 of 169 tests, the sample built against
    the packed package and its smoke test, pack, `assert-packages`, and `check`, which conforms. The
    container image is left to CI. The package does not change.
- **Synced to Bennewitz.Ninja.Templates `2026.4.1114`**, on 2026-11-16, on the maintainer's word.
  - `Bennewitz.Ninja.CodeQuality` `2026.4.1111` to `2026.4.1113`, whose BNCQ1009 and BNCQ3001 now
    follow a delegate held in a local to its body. It reports nothing here. No other pin moves.
  - `scripts/repo-conventions.cs` and `scripts/assert-packages.cs` were already that release's.
  - That release's `publishing.md` lines on the version floor are not taken: this repository has
    no `docs/publishing.md`, and no `release-target.cs` until the first release of 2027.
  - Verified on Windows: build with warnings as errors, 169 of 169 tests, the sample built against
    the packed package and its smoke test, pack, `assert-packages`, and `check`, which conforms. The
    container image is left to CI. The package does not change.

**The library is deliberately not marked trimmable.** Measured for step 7 of that plan: with its three
`MapGet(string, Delegate)` calls moved to `RequestDelegate` handlers, the trim analyzer and an ILLink
pass report nothing. But a consumer publishing with `TrimMode=partial` then trims the library and
keeps each compiled Razor view without its constructor, and every listing and Markdown page answers
500. An embedded `ILLink.Descriptors.xml` preserving `AspNetCoreGeneratedDocument` fixes that, but
only a trimmed publish that serves a page can prove it stays fixed, and the library brings in MVC,
which is not supported trimmed. Marking it would need both, and a CI job to hold them.

## Completed — [plan 00001](plans/00001-unlisted-files.md): unlisted files and sensitive-path refusal

All eight steps are implemented and verified. Merged in
[#10](https://github.com/JanusMael/Bennewitz.Ninja.FileServer/pull/10) and released as 2026.9.23.
No work is in progress.

| Step | Status | Verified by |
| --- | --- | --- |
| 1. Pin listing behaviour | Done | Three listing tests passed against the unchanged code. |
| 2. Refuse sensitive paths | Done | 13 `SensitivePathTests` red before the fix, green after, parity test included. |
| 3. Pattern options | Done | `GlobPatternTests`. |
| 4. Unlisted filter | Done | `UnlistedPatternTests` (listing-provider cases). |
| 5. Exposed sensitive patterns | Done | `ExposedSensitivePatternTests`. |
| 6. End-to-end behaviour | Done | `UnlistedPatternTests` (request cases). Full suite on Windows: 159/159, none skipped. On Linux (WSL, ext4): 152 passed, 7 Windows-only skipped, 0 failed. |
| 7. CLI | Done | CLI run against a fixture with both flags; every listing and status the plan names. |
| 8. Docs and changelog | Done | Both READMEs, `CHANGELOG.md`, `CONTRIBUTING.md`; Release build with `-warnaserror` clean. |

## Decisions recorded during implementation

Where the build departed from the approved plan's wording. The plan stays as approved.

- **8.3 aliases are refused, not read back to their long name (6f).** .NET's directory
  enumeration matches long names only, so a lookup by alias finds nothing. Any `~` segment that
  reaches an entry only through its alias is therefore refused, even for an ordinary file. This
  fails closed; such a URL is never one the component generates.
- **Test placement.** The step 3–6 tests live in `GlobPatternTests`, `UnlistedPatternTests`,
  `SensitivePathTests` and `ExposedSensitivePatternTests`, rather than being added to
  `MountRegistrationTests`, `ExtensionFilterTests` and `MountRequestTests`. The coverage is the
  plan's.
- **Parity with exposure** runs with `.well-known` and `.well-known/**` both exposed. With the
  contents pattern alone, the directory is refused and cannot list what it serves (decision 6e),
  which the listed-exactly-when-served helper would report as a mismatch by design.
- **Raw versus canonical exposure matching is an equivalent mutant for the tested inputs.**
  `Matcher` itself collapses `..` and treats `\` as a separator. Canonical matching is kept as
  defence in depth.
