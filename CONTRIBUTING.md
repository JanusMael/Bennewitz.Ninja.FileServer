# Contributing

## Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- [PowerShell 7+](https://github.com/PowerShell/PowerShell) (`pwsh`) — for publish scripts
- [Docker](https://www.docker.com/) — optional, for Docker image testing

## Repository layout

| Path | What it is |
| --- | --- |
| `src/Bennewitz.Ninja.FileServer` | The component. A Razor class library packed as the `Bennewitz.Ninja.FileServer` NuGet package; its assembly is named `…​.Hosting` so it can sit beside the executable in one output folder. |
| `src/Bennewitz.Ninja.FileServer.Cli` | The standalone server. Translates `settings.json`, environment variables, and CLI arguments into one `MapFileServer` call and does nothing the package cannot do. |
| `tests/Bennewitz.Ninja.FileServer.Tests` | Tests for the component, including the containment rules. |
| `samples/SampleWebApp` | A host that installs the component **from a package**, not a project reference. Not in the solution: it needs a packed local feed to restore. |
| `publish/` | Single-file publish per RID, the local package feed, and the boot smoke test. |
| `docker/` | Both images and their build scripts. |

## Building and running locally

```sh
# Debug run (reads settings.json from the project directory)
dotnet run --project src/Bennewitz.Ninja.FileServer.Cli

# Release build
dotnet build -c Release
```

Create a `settings.json` in the CLI project directory. It is copied to the build output, which
is where the app reads it from — configuration is resolved next to the application, not from the
working directory:

```json
{
  "ServedFilesRoot": "/path/to/your/files",
  "HttpPort": 5550
}
```

## Tests

```sh
# Whole suite
dotnet test

# One area
dotnet test --filter-class "*FileServerPathTests"
```

The tests are xunit.v3 on Microsoft.Testing.Platform, selected by `global.json`, which also pins
the SDK to 10.0.400 or a later feature band. VSTest's `--filter` expressions do not apply; the
runner takes `--filter-class`, `--filter-method` and `--filter-namespace`, with `*` wildcards.

The suite covers the component library. The CLI host has none of its own by design: it
translates settings into a single `MapFileServer` call, so its behaviour is the component's.

Three things worth knowing before adding to it:

- **Containment tests use the real filesystem.** Whether a path escapes a root is a property of
  the filesystem, and an abstraction can answer differently from the thing being protected.
  `TempDirectory` creates and cleans up real directories.
- **Symlink tests skip themselves where links cannot be created.** `[SymlinkFact]` probes the
  capability once by trying it; on Windows without Developer Mode or elevation those tests
  report as skipped rather than failing. Check the skip count before concluding a change is safe.
- **Refusal tests need a positive twin.** A containment suite that only asserts refusals passes
  just as well when everything is refused, so each rule has a matching test that something
  legitimate still works — a traversal that returns inside the root, a sibling directory sharing
  a name prefix, an unprotected mount served anonymously.

When changing containment or the extension filter, break the rule on purpose and confirm the
suite goes red before fixing it. Removing link resolution from `FileServerPath` should fail four
tests; removing the download-path extension check should fail
`Mount_AllowedExtensions_HidesAndRefusesFilteredFiles`. The same goes for sensitive paths: removing
the `Policy.IsRefused` check from `Handle` should turn `SensitivePathTests` red, and matching
`ExposedSensitivePatterns` case-insensitively should fail `Exposure_IsCaseSensitive`. Adding a
project under `src/` that says nothing about `IsPackable` should fail
`Every_packable_project_is_classified`, and a `*.nupkg` glob in `release.yml` should fail
`The_release_workflow_globs_nothing_and_publishes_what_is_declared`. A public library method that
returns a Markdig type and defaults a `CancellationToken` should fail
`BNAQ1002_no_leak_prone_type_appears_in_the_public_surface` and
`BNAQ1001_no_public_method_takes_a_defaulted_cancellation_token`. A test that
survives its own mutation is not protecting anything.

## Testing the package locally

A project reference proves less than it looks: the compiler sees types the package might not
actually ship. To exercise the component the way a consumer installs it:

```sh
# Pack into publish/local-feed — a fresh prerelease version each time, and it prints the version
pwsh publish/Pack-Local.ps1

# Run the sample against that build rather than the published one
dotnet run --project samples/SampleWebApp -p:FileServerVersion=2026.8.19-local.t1530
```

Without the override the sample restores the newest published release, so a fresh clone runs
without packing anything first. Testing an unreleased component means naming its version — the
flag is what makes the sample prove the build in front of you rather than the one on NuGet.org.

`samples/SampleWebApp` mounts the component four times — default styling, inside the host's
layout, with an extension filter, and behind `RequireAuthorization` — so one run covers the
claims that matter. See [samples/README.md](samples/README.md).

Two things that will otherwise cost you an afternoon:

- **NuGet caches by id and version.** Re-packing the same version leaves consumers building
  against the previous bits. `Pack-Local.ps1` stamps a new prerelease each run and evicts the
  cached copies, so this cannot bite silently.
- **A prerelease identifier of only digits may not have a leading zero.** SemVer calls it a
  numeric identifier; NuGet reports the violation as `RestoreTask returned false but did not log
  an error`, which names neither the version nor the rule. The script's default timestamp is
  prefixed with a letter for this reason.

## Publishing a local binary

```sh
# Single RID — outputs to publish/dist/
pwsh publish/Publish-Rid.ps1 -Rid win-x64 -Clean

# All RIDs interactively
pwsh publish/publish.ps1

# All RIDs unattended (CI mode)
pwsh publish/publish.ps1 -All
```

## Releasing

Versions follow a `YYYY.Q.MMDD` calendar scheme, `Q` being the quarter, so 5 January 2027 is
`2027.1.105`. Releases up to `2026.11.16` followed `YYYY.M.D`. The tag is the source of truth:
`scripts/release-target.cs` reads the version from it and refuses one that is malformed, or below the
newest on NuGet.org, and the workflow passes it in as `PublicVersion`, which becomes the NuGet package
version and is recorded in each assembly as `AssemblyMetadata("PublicVersion")`. The assembly version is
another: the time of the build, from AutoVersioning. Nothing needs editing in a `.csproj` to cut a release.

1. Merge to `main`.
2. Move the `[Unreleased]` entries in `CHANGELOG.md` under a new `## [YYYY.Q.MMDD] — YYYY-MM-DD`
   heading, and update the two link definitions at the bottom of the file.
3. Tag and push:

   ```sh
   git tag v2027.1.105
   git push origin v2027.1.105
   ```

The `Release` workflow then publishes all six single-file binaries, packs the component, pushes
it to NuGet.org, and creates the GitHub Release with the archives and the `.nupkg` attached.

4. Once the package is live on NuGet.org, bump the `FileServerVersion` default in
   `samples/SampleWebApp/SampleWebApp.csproj` to the version just released.

That last step comes *after* the publish, not with the cut. The default has to name a version that
exists: bumping it in the release commit would leave `main` restoring a package that has not been
pushed yet, and a fresh clone of the sample would fail to build for as long as that took. One
version behind is harmless; pointing at a version that does not exist is not.

### Publishing credentials

Publishing uses [trusted publishing](https://learn.microsoft.com/en-us/nuget/nuget-org/trusted-publishing):
GitHub mints a short-lived OIDC token that NuGet.org exchanges for a publish token, so there is
no long-lived API key in the repository to rotate or leak. Two things have to line up:

- A policy at [nuget.org/account/trustedpublishing](https://www.nuget.org/account/trustedpublishing)
  naming repository owner `JanusMael`, repository `Bennewitz.Ninja.FileServer`, and workflow file
  `release.yml`. The filename must match exactly — it is how NuGet.org identifies the caller.
- A repository **variable** `NUGET_USER` holding the **nuget.org profile name** of whoever created
  the policy, not an email address. It is not a credential; it only says which account the token
  is exchanged against. Keep it a variable, not a secret: a masked value turns a failed login into
  `owned by user '***'`, hiding the one value that would explain it.

Without `NUGET_USER` a tag is refused before anything is built: a GitHub Release without its
package would read as evidence the package shipped.

What a tag publishes is declared, never globbed. `packages.push` names each id pushed to nuget.org,
and `packages.local` names any that pack but must stay private. `PackagingTests` fails on a
project that packs and is in neither list (a project packs unless it sets `IsPackable` to
`false`), and `scripts/assert-packages.cs` checks the packed output against both lists in CI and
again before the push. Adding a package means adding its id to `packages.push` and confirming the
trusted-publishing policy's glob patterns cover it — one policy for every id, never one per id.

### Checking the credentials without releasing

A version on NuGet.org is permanent, so confirm the policy works before the tag that depends on
it. Run the `Release` workflow by hand — **Actions → Release → Run workflow**, or:

```sh
gh workflow run release.yml
```

A manual run logs in and stops: every publishing step is gated on a tag push, so it cannot
release anything. It fails loudly if `NUGET_USER` is missing, and otherwise reports which account
it authenticated as.

The check has to live in the release workflow rather than a test workflow of its own, because
the OIDC token is bound to the workflow file and any other filename would fail to match the
policy. GitHub also only offers manual runs for workflows on the default branch, so this becomes
available once the workflow is merged to `main`.

To add an approval gate before anything reaches NuGet.org, create a `release` environment with
required reviewers, add `environment: release` to the `publish` job, and set the same environment
name on the nuget.org policy.

## Code style

- C# uses the existing nullable and implicit-usings settings; match the surrounding style.
- `TreatWarningsAsErrors` is enabled — the build must produce zero warnings.
- No new public API surface unless the feature genuinely requires it.

## Pull requests

1. Fork the repository and create a branch from `main`.
2. Make your changes; ensure `dotnet build -c Release` and `dotnet test` both pass cleanly.
3. Open a pull request against `main` with a clear description of what changed and why.

## Reporting issues

Open an issue on GitHub. Include the platform, binary version (run `FileServer --help` to see it), and steps to reproduce.
