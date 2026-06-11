# galata-thirdparty

Public mirror of third-party binary artefacts redistributed by the
[panaView (galata)](https://github.com/jiaweitao001/galata) project.

This repository exists for **one purpose only**: anonymous, stable, public
download of third-party `.7z` archives consumed by `galata`'s CI and
developer setup scripts (e.g., `.github/actions/setup-libmpv/action.yml`).
Hosting the artefacts in a sibling public repository — instead of upstream
nightly mirrors (which expire and change without notice) or private storage
(which requires authentication) — lets `galata`'s build reproduce on
anonymous contributors' machines and on CI runners without any secret.

## Repository layout

```
LICENSE       Apache-2.0 for the repository's own files (this README, NOTICE.md, scripts)
NOTICE.md     Third-party attribution for artefacts in releases (e.g. LGPL-2.1+ for libmpv)
README.md     This file
```

The actual binary artefacts live in GitHub Releases:
<https://github.com/jiaweitao001/galata-thirdparty/releases>

## Release tag naming

| Prefix              | Artefact                          | Example                |
|---------------------|-----------------------------------|------------------------|
| `libmpv-lgpl-<sha>` | LGPL build of libmpv-2.dll (mpv)  | `libmpv-lgpl-13a3e3a`  |

`<sha>` is the short (7-character) upstream commit SHA of the source tree
that produced the binary.

## Immutability policy (mandatory)

**Published release tags are NEVER deleted and NEVER overwritten.**

- An artefact uploaded to a release tag is permanent. The SHA-256 of the
  asset at a given tag is stable for the lifetime of the repository.
- To "refresh" an artefact pin — for example, to roll forward to a newer
  upstream commit, or to re-build with different flags — create a **new
  tag** `<prefix>-<new-sha>`. The old tag stays in place indefinitely so
  any historical `galata` commit referencing it remains buildable
  (reproducibility audit).
- This policy is enforced by social commitment and, optionally, by
  GitHub repository **Settings → Rules → Tag protection** rulesets.

### Why this matters

The consuming `galata` project pins artefact URLs **and** SHA-256 hashes
in `third_party/MANIFEST.toml`. If a tag's asset were silently replaced,
every historical `galata` build would either:

- fail SHA validation (best case — loud failure), or
- worse, silently swap to a binary the project never audited (chain-of-
  custody break).

Treat published tags as **append-only**. If you need to fix a mistake,
create a new tag; do not re-touch the old one.

## Adding a new release (maintainer workflow)

1. Prepare the artefact (e.g., the LGPL libmpv build) and capture build
   provenance: dependency audit report, build log excerpts, upstream
   commit SHA.
2. Publish:

   ```powershell
   gh release create libmpv-lgpl-<sha> path\to\mpv-dev-x86_64-LGPL-<date>-git-<sha>.7z `
     --title "libmpv LGPL build <sha>" `
     --notes "Upstream mpv commit: <full-sha>`n`nBuild flags: -Dgpl=false`n`nDependency audit: <link to dependency-audit.md>"
   ```

3. Update the consuming `galata` repo's `third_party/MANIFEST.toml`:
   - `url` → new release download URL
   - `sha256` → SHA-256 of the `.7z` archive
   - `dll_sha256` → SHA-256 of the extracted `libmpv-2.dll`
   - `upstream_commit` → the mpv source commit SHA
   - `configure_flags` → `"-Dgpl=false"`
   - `notes` → include a pointer to the dependency audit
4. **Never re-touch the tag afterwards.**

## Licence

The contents of this repository (this `README.md`, `NOTICE.md`, and any
future scripts or tooling) are licensed under the **Apache License 2.0**;
see `LICENSE`.

**The release artefacts are NOT Apache-2.0.** They ship under their
respective upstream licences; see `NOTICE.md` for full attribution.
