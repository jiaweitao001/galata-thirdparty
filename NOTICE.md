# NOTICE

This repository (`jiaweitao001/galata-thirdparty`) hosts third-party binary
artefacts redistributed by the [panaView (galata)](https://github.com/jiaweitao001/galata)
project. The repository itself — its source files, scripts, and documentation —
is licensed under the **Apache License 2.0** (see `LICENSE`).

However, **the binary artefacts attached to GitHub Releases in this repository
are NOT covered by Apache-2.0.** Each artefact ships under its own upstream
licence and bundles the corresponding licence text inside its archive.

## libmpv binary artefacts — `libmpv-lgpl-<sha>` release tags

- **Upstream project**: [mpv-player/mpv](https://github.com/mpv-player/mpv),
  built via the [shinchiro/mpv-winbuild-cmake](https://github.com/shinchiro/mpv-winbuild-cmake)
  Windows packaging toolchain.
- **Licence**: GNU Lesser General Public License, version 2.1 or later
  (**LGPL-2.1-or-later**), as produced by mpv when built with the
  `-Dgpl=false` meson option. mpv defaults to GPL; this option explicitly
  switches off the GPL-only code paths so the resulting `libmpv-2.dll`
  may be redistributed under LGPL-2.1+.
- **In-archive licence material**: every release archive (`*.7z`) contains:
  - `LICENSE.LGPL` — the full LGPL-2.1 licence text from the mpv source tree.
  - `mpv-configuration` build flag string, embedded in `libmpv-2.dll`
    (retrievable with `strings libmpv-2.dll | grep -- '-Dgpl=false'`),
    proving the GPL code paths were disabled at build time.
- **Source pointer (LGPL §6 compliance for downstream re-distributors)**:
  the release notes for each `libmpv-lgpl-<sha>` tag include the upstream
  mpv source commit SHA. The corresponding source code is the public mpv
  tree at that commit:

  ```
  git clone https://github.com/mpv-player/mpv
  git -C mpv checkout <sha>
  ```

- **Build provenance audit**: each release additionally references a
  `dependency-audit.md` capturing `dumpbin /dependents` output, `7z l`
  archive listing, and the relevant build log excerpts. See the release
  notes for the link.

## Consuming the artefacts

The canonical consumer is the [panaView (galata)](https://github.com/jiaweitao001/galata)
project. Its `third_party/MANIFEST.toml` pins, per release tag:

- `url` — stable GitHub Release download URL.
- `sha256` — SHA-256 of the `.7z` archive.
- `dll_sha256` — SHA-256 of the extracted `libmpv-2.dll`.
- `upstream_commit` — the mpv source commit used as build input.
- `configure_flags` — `-Dgpl=false` (informational; the real binary
  guarantee is the `strings` check above).

Downstream consumers should likewise pin both the archive hash and the
extracted DLL hash, and should verify both before use.

## No warranty

These artefacts are mirrored for build convenience only. **Use at your own
risk.** Verify SHA-256 hashes before use. Neither this repository nor the
panaView project provides any warranty regarding the artefacts; the
upstream LGPL terms govern.
