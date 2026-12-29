# OrcaSlicer RPM

**English** | [Українська](README.uk.md)

[![Build OrcaSlicer RPM](https://github.com/MidnightRAT/OrcaSlicer-rpm/actions/workflows/build-rpm.yml/badge.svg)](https://github.com/MidnightRAT/OrcaSlicer-rpm/actions/workflows/build-rpm.yml)
[![Latest Release](https://img.shields.io/github/v/release/MidnightRAT/OrcaSlicer-rpm)](https://github.com/MidnightRAT/OrcaSlicer-rpm/releases/latest)

RPM packaging for [OrcaSlicer](https://github.com/OrcaSlicer/OrcaSlicer) — open-source FDM slicer for 3D printers, built with **maximum use of system libraries** from Fedora `-devel` packages.

## Donate

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/redeyesnightrat)

## Dependency strategy

Where possible the package uses **system libraries** from Fedora 45 `-devel` packages:

- Python 3.15 (embedded interpreter; Fedora 45's default `python3`), FFmpeg 9.0, Assimp 6.0.6, LibDataChannel 0.23,
  OCCT 7.9.3, Blosc, Boost 1.90 (static), CGAL 6.2.1, OpenCV 4.13, uv
- OpenSSL, libcurl, libpng, libjpeg-turbo, freetype, expat, zlib-ng (system ZLIB)
- Eigen3 5.0.1, cereal (header-only), GMP, MPFR, NLopt, Draco, Qhull, GLFW

> **CGAL.** OrcaSlicer 2.5 requires `find_package(CGAL 6.2)`, and Fedora 45 ships
> exactly CGAL 6.2.1 — so CGAL is used from the system. The deps patch keeps a
> version gate: a system CGAL older than 6.2 is rejected and the bundled
> CGAL 6.2.1 build is used as a fallback instead.

Only libraries with no compatible version in the distribution (or requiring custom patches) are **bundled** via `deps/`:

- wxWidgets 3.3.2 (Fedora 45 has only wxGTK 3.2.11), TBB 2021.5 (static,
  Fedora ships shared-only `tbb-devel`),
  OpenVDB (custom `tamasmeszaros` fork) + OpenEXR 2.5.5 for it,
  libnoise, SolveSpace/SLVS, wxInspector

The system-detection logic lives in eight patches:

- `patches/0001-deps-system-libraries.patch` — `deps/CMakeLists.txt` probes the
  system for the libraries above on non-Flatpak Linux builds and skips the
  bundled build for whatever is found (plus the CGAL ≥ 6.2 gate). If a package
  is missing the graph **falls back to the bundled build automatically**
  (fail-safe, no hard error). Also adds `cmake/modules/FindBlosc.cmake`,
  because Fedora only ships a `c-blosc-config.cmake` dummy config while
  OpenVDB needs a `Blosc::blosc` target.
- `patches/0002-bundled-deps-guard-depends.patch` — bundled `CGAL`/`Eigen`/
  `OpenVDB`/`MPFR` external projects only depend on the `dep_*` targets that
  actually exist; the rest (Boost/Eigen/GMP/MPFR/Blosc) come from the system
  and their targets are skipped.
- `patches/0003-main-python-boost-system.patch` — the main build uses the
  distribution's Python 3.15 (version range `3.15...3.16`, since a bare `3.15`
  means "≥ 3.15" and would pick a future 3.16) and system Boost
  (`Boost_NO_SYSTEM_PATHS FALSE`); `Python3_ROOT_DIR` is only pinned when the
  bundled CPython layout really exists.
- `patches/0004-main-opencv-occt-system.patch` — Fedora's OpenCV has no
  `opencv_world` target/lib (the bundled one did), so `src/libslic3r/CMakeLists.txt`
  links `${OpenCV_LIBRARIES}` (core/imgproc/imgcodecs); `OpenCASCADE_DIR` is
  only pinned when the bundled OCCT config is present in the deps prefix.
  The OCCT hunk is version-agnostic and applies to OrcaSlicer 2.5.0–2.5.5.
- `patches/0005-src-python-ffmpeg-install-guards.patch` — `INSTALL_RPATH` gets
  `$ORIGIN`, and the POST_BUILD libpython copy / FFmpeg `.so` `install()`s are
  guarded so they only run when the bundled Python/FFmpeg actually exists.
- `patches/0006-occt-7.9-boost-asio-compat.patch` — OCCT 7.9 (Fedora) compat:
  `Standard_Failure::what()` → `GetMessageString()`, the missing
  `GC_MakeSegment2d.hxx` → `GCE2d_MakeSegment`; Boost.Asio 1.90:
  `basic_resolver_iterator` → `basic_resolver_results::begin()`.
  Also disables `ORCA_BUILD_PYTHON_STUBGEN_MODULE` (static boost_log can't be
  linked into a shared module).
- `patches/0007-python-version-from-cmake.patch` — the `pythonX.Y` stdlib /
  executable names in `PythonInterpreter.cpp` are derived from the version of
  the interpreter found by `find_package(Python3)` (the
  `ORCA_PYTHON_VERSION_SHORT` compile definition) instead of a hardcoded
  `python3.12`, so the names always match the linked Python.
- `patches/0008-system-python-home.patch` — the embedded interpreter uses
  the **system Python prefix `/usr`** as its home instead of a skeleton
  under `/opt/OrcaSlicer/lib/python`: `valid_python_home()` accepts both
  `lib/` and `lib64/` stdlib layouts, `find_bundled_python_home()` tries
  `/usr` first on Linux, and the `python_lib` check picks `lib64` when it
  exists. With `PyConfig.home=/usr` CPython derives its stdlib from its
  own compiled-in `platlibdir` (`lib64` on Fedora →
  `/usr/lib64/python3.15`); previously it looked for
  `lib64/python3.15` under the skeleton home and failed with
  *"Could not find the standard library directory!"*.

> **Build generator gotcha:** the main build must use **single-config Ninja**
> (`-G Ninja` + `-DCMAKE_BUILD_TYPE=Release`), **not** upstream's
> `Ninja Multi-Config`. Fedora's qhull/glfw package configs export imported
> targets with only a `NOCONFIG` configuration; a multi-config generator fails
> at configure-time validation with `IMPORTED_LOCATION not set`.

> **Packaging gotcha (`stb_dxt`):** the in-tree header-only mini-library
> `deps_src/stb_dxt/CMakeLists.txt` unconditionally runs `install()` that drops
> `include/stb_dxt/stb_dxt.h` and `lib/cmake/stb_dxt/stb_dxtTargets.cmake` into
> the install prefix. These build-only dev artifacts are **not** covered by the
> spec's `%files`, so `rpmbuild` aborts at the packaging phase with
> *"installed (but not packaged) files"*. The `%install` section removes
> `%{buildroot}/opt/OrcaSlicer/include` and `%{buildroot}/opt/OrcaSlicer/lib`
> before packaging. The `lib/` tree is not recreated afterwards — the
> embedded Python uses the system prefix as its home (see below).

### Embedded Python

The GUI embeds CPython 3.15. The bundled CPython build is skipped in favour of
Fedora's `python3` / `python3-devel` (the distro default). Patch 0008 makes
`PythonInterpreter.cpp` use the **system Python prefix `/usr`** as the
interpreter home: `valid_python_home()` accepts a stdlib under either `lib/`
or `lib64/`, `find_bundled_python_home()` tries `/usr` first on Linux, and
the stdlib check prefers `lib64` when present. With `PyConfig.home=/usr`,
CPython derives its layout from its own compiled-in `platlibdir`
(`lib64` on Fedora, x86_64 and aarch64 alike), so it finds
`/usr/lib64/python3.15` (with `lib-dynload` and the system `site-packages`)
and the executable `/usr/bin/python3.15` — the package ships **no**
interpreter files and no skeleton symlinks under `/opt`.

The `python3.15` names come from patch 0007 (`ORCA_PYTHON_VERSION_SHORT`), so
they follow whatever interpreter `find_package(Python3)` picks.

Python packages installed from the GUI go through the system `uv`
(`/usr/bin/uv`, baked in via `-DORCA_BUNDLED_UV_EXECUTABLE`).

No Python modules are bundled: the package owns no `site-packages` of its own.
The third-party modules used by the shipped helper script
`resources/calib/temperature_tower/gen_belt_temp_tower.py` come from the
distribution and are pulled in as `Requires`: `python3-numpy`,
`python3-trimesh`, `python3-matplotlib`, `python3-shapely`
(`sudo dnf install` is enough — nothing is vendored).

> **Why an install can drag in `texlive` (~1 GB).** `python3-matplotlib` ships
> `Recommends: texlive-dvipng`, and `dnf` installs weak dependencies **by
> default**. Fedora's TeX tree is split into ~400 `texlive-*` packages wired
> together with cyclic requirements (`dblatex` ↔ `texlive-collection-*` ↔
> `latexmk` ↔ `texlive-shtthesis`), so a single Recommend cascades into the
> whole tree — measured at **416 packages / 1.07 GB**. Nothing here needs TeX:
> matplotlib's TeX path (`usetex=True`) is only for LaTeX-typeset labels, while
> the shipped scripts render text through `matplotlib.textpath.TextPath`
> (freetype/mathtext). The conditional `Requires: (texlive-dvipng if
> texlive-base)` means matplotlib is happy without TeX as long as `texlive-base`
> is absent. Verified with a clean-root resolve: `python3-matplotlib` →
> **295 pkgs / 497 MiB** with weak deps vs **123 pkgs / 357 MiB** without.
> The package itself declares no weak dependencies, so disabling them changes
> nothing else — see the install command below.

## Installation

### From COPR (Fedora, Recommended)

```bash
sudo dnf copr enable chirikrat/OrcaSlicer-rpm

# Recommended: --setopt=install_weak_deps=0 skips weak dependencies, so dnf
# does NOT pull the ~1 GB texlive tree (see the note above)
sudo dnf install orca-slicer --setopt=install_weak_deps=0
```

**About `--setopt=install_weak_deps=0`:**

- without it, `dnf` installs every `Recommends:` of every dependency, which here
  means `python3-matplotlib`'s `Recommends: texlive-dvipng` → the whole TeX tree
  (~400 packages, ≈1 GB);
- `orca-slicer` itself declares **no** weak dependencies, so the option changes
  nothing else — you only lose the unwanted `texlive` cascade;
- `python3-matplotlib` stays fully functional without TeX (the shipped scripts
  never call LaTeX);
- the option also applies to upgrades: `sudo dnf update --setopt=install_weak_deps=0`;
- you may omit it if you do want weak dependencies — the install works either way.

**Already installed and got `texlive` anyway?** Remove the entry point and the
rest of the TeX tree becomes orphaned and is dropped in the same transaction:

```bash
sudo dnf remove texlive-dvipng
```

Measured result: **552 packages / 1 GiB freed** (416 of them `texlive-*`).
`orca-slicer` and `python3-matplotlib` are **not** removed — matplotlib only
hard-requires `texlive-dvipng` *while* `texlive-base` is installed
(`Requires: (texlive-dvipng if texlive-base)`), and that condition disappears
with the TeX tree.

(`python3-matplotlib` itself cannot be removed while `orca-slicer` is
installed — the package hard-requires it.)

### From GitHub Release

Download the latest `orca-slicer-*.x86_64.rpm` (or `*.aarch64.rpm`) from [Releases](https://github.com/MidnightRAT/OrcaSlicer-rpm/releases) and install:

```bash
sudo dnf install orca-slicer-*.x86_64.rpm --setopt=install_weak_deps=0    # x86_64
sudo dnf install orca-slicer-*.aarch64.rpm --setopt=install_weak_deps=0   # aarch64
```

(The `--setopt=install_weak_deps=0` is optional — it skips the `texlive`
cascade described above; see *From COPR*.)

### Build from Source

```bash
# Bootstrap tools
sudo dnf install -y rpm-build rpmdevtools git git-lfs wget curl unzip

# Determine version and prepare the rpmbuild tree
VERSION=$(curl -sL https://api.github.com/repos/OrcaSlicer/OrcaSlicer/releases/latest \
  | grep -oE '"tag_name"[[:space:]]*:[[:space:]]*"[^"]*"' | head -n 1 \
  | cut -d '"' -f 4 | sed 's/^v//')
rpmdev-setuptree
wget -q "https://github.com/OrcaSlicer/OrcaSlicer/archive/refs/tags/v${VERSION}.tar.gz" \
  -O ~/rpmbuild/SOURCES/OrcaSlicer-${VERSION}.tar.gz
cp README.md ~/rpmbuild/SOURCES/
cp patches/0*.patch ~/rpmbuild/SOURCES/
sed -e "s/@VERSION@/${VERSION}/g" -e "s/@RELEASE@/1/g" \
  orca-slicer.spec > ~/rpmbuild/SPECS/orca-slicer.spec

# All BuildRequires come from the spec itself (single source of truth)
sudo dnf builddep -y ~/rpmbuild/SPECS/orca-slicer.spec

# Build: parallelism defaults to 2 (CI/COPR, 7 GB RAM); use 12 on a big box
rpmbuild -ba --define "orca_jobs 12" ~/rpmbuild/SPECS/orca-slicer.spec
```

> The `%build` downloads and builds the bundled `deps/` (needs network access);
> building takes a long time. System libraries are resolved at configure time
> from the `-devel` packages installed by `dnf builddep`.
>
> `rpmbuild -ba` produces **both** the SRPM (`~/rpmbuild/SRPMS/*.src.rpm`) and
> the binary RPM (`~/rpmbuild/RPMS/x86_64/*.x86_64.rpm`). Verify the artifacts
> with:
>
> ```bash
> rpmlint ~/rpmbuild/RPMS/x86_64/orca-slicer*.rpm   # 0 real errors
> rpm -qlp ~/rpmbuild/RPMS/x86_64/orca-slicer*.rpm  # file list
> ldd /opt/OrcaSlicer/bin/orca-slicer                # no "not found"
> /opt/OrcaSlicer/bin/orca-slicer --help             # smoke test
> ```
>
> > rpmlint reports `dir-or-file-in-opt` errors by design — the package installs
> > into `/opt/OrcaSlicer`; the remaining findings (`binary-or-shlib-defines-rpath`
> > for the intentional `$ORIGIN` RUNPATH, `files-duplicate`/`files-duplicated-waste`,
> > `unstripped-binary-or-object`) come from upstream web assets and the
> > intentional no-debug/no-strip choice in the spec.

## CI/CD

### GitHub Actions

There is **no weekly schedule**: a new upstream release is picked up only
when the packaging is updated on `main` (a change to `orca-slicer.spec` or
`patches/**`). Manual runs via `workflow_dispatch` remain possible (e.g. to
test a release branch before merging).

Automatically on such pushes to `main`:

1. Resolves the latest OrcaSlicer version from upstream `releases/latest`
2. Builds src.rpm and RPMs for **x86_64** (`ubuntu-latest`) and **aarch64**
   (`ubuntu-24.04-arm`) in Fedora 45 containers
   (`dnf builddep` installs everything the spec requires)
3. The `release` job uploads the RPMs to the GitHub Release
   (main builds only; branch dispatches produce job artifacts only)

### COPR

Automatically builds for Fedora 45 (**x86_64 and aarch64**) from the latest main branch:

- [COPR Project Page](https://copr.fedorainfracloud.org/coprs/chirikrat/OrcaSlicer-rpm/)

**Note:** Pushes to `main` trigger the workflow only when they change
`orca-slicer.spec` or `patches/**` — changes to the README, workflow files,
`.copr/**` or `CHANGELOG.md` alone do not start a build. Use
`workflow_dispatch` to run it manually in those cases.

## Project Structure

```
OrcaSlicer-rpm/
├── .copr/Makefile              # COPR SRPM build script
├── .github/workflows/          # GitHub Actions workflow
├── orca-slicer.spec            # RPM spec file (template: @VERSION@ / @RELEASE@ = 1)
├── patches/
│   ├── 0001-deps-system-libraries.patch
│   ├── 0002-bundled-deps-guard-depends.patch
│   ├── 0003-main-python-boost-system.patch
│   ├── 0004-main-opencv-occt-system.patch
│   ├── 0005-src-python-ffmpeg-install-guards.patch
│   ├── 0006-occt-7.9-boost-asio-compat.patch
│   ├── 0007-python-version-from-cmake.patch
│   └── 0008-system-python-home.patch
├── CHANGELOG.md
├── CHANGELOG.uk.md
├── README.md
└── README.uk.md
```

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for the full release history
(українська версія: [CHANGELOG.uk.md](CHANGELOG.uk.md)).

## License

AGPL-3.0 (same as OrcaSlicer)