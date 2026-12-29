# Changelog

All notable changes to the OrcaSlicer RPM packaging project are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

**English** | [Українська](CHANGELOG.uk.md)

## [Unreleased]

### Documentation
- **Why installing `orca-slicer` pulls in `texlive` (~1 GB)** — explained in
  the README. `Requires: python3-matplotlib` carries matplotlib's weak
  `Recommends: texlive-dvipng`, and `dnf` installs weak dependencies by
  default; Fedora's TeX tree (~400 `texlive-*` packages, cyclically linked)
  then follows in one go — measured locally at 416 packages / 1.07 GB
  (removing `texlive-dvipng` frees 552 pkgs / 1 GiB). TeX is **not** needed:
  matplotlib uses it only for `usetex=True`, while the shipped scripts render
  text via `matplotlib.textpath.TextPath`, and the conditional
  `Requires: (texlive-dvipng if texlive-base)` stays unsatisfied as long as
  `texlive-base` is absent. Recommended install:
  `sudo dnf install orca-slicer --setopt=install_weak_deps=0`
  (matplotlib alone: 295 pkgs / 497 MiB with weak deps vs 123 pkgs / 357 MiB
  without; `orca-slicer` itself declares no weak dependencies). The spec is
  left as-is by choice — keep the hard `Requires` so the shipped script works
  out of the box.
- The COPR install section now spells out the `--setopt=install_weak_deps=0`
  option (what it does, that it also applies to `dnf update`, that the package
  has no weak deps of its own) and gives the cleanup command for an install
  that already pulled TeX: `sudo dnf remove texlive-dvipng` — verified to free
  **552 packages / 1 GiB** (416 of them `texlive-*`) while keeping
  `orca-slicer` and `python3-matplotlib` installed.

### Changed
- **GitHub Actions no longer runs on a weekly schedule.** The automatic
  `push` trigger is narrowed to `main` pushes that change `orca-slicer.spec`
  or `patches/**` (previously: any `main` push except README/`.copr/**`
  changes, plus a weekly cron that rebuilt whatever upstream had released
  latest). Manual `workflow_dispatch` runs remain available, e.g. to test a
  release branch before merging. A new upstream OrcaSlicer release is now
  picked up only when the packaging update lands on `main` as a
  spec/patches change.

### Added
- **Ukrainian translations of the docs**: `README.uk.md` and `CHANGELOG.uk.md`
  added alongside the English originals (which stay the main versions). The
  English files link to the Ukrainian ones and vice versa; both language
  versions are kept in sync with the 2.5.5-1 packaging state.

## [2.5.5-1] — 2026-12-28

### Changed
- Packaging updated to upstream **OrcaSlicer 2.5.5** (released 2026-12-27,
  a maintenance update on top of 2.5.4): all eight patches verified to apply
  cleanly and sequentially to the 2.5.5 sources (checked by applying them, in
  order, to the unpacked tarball — offsets only, no patch rebasing needed).
  Upstream diff 2.5.4 → 2.5.5 (60 commits / 1080 files, mostly profiles and
  i18n) touches neither `deps/` nor the bundled pins; in
  `src/libslic3r/CMakeLists.txt` it only adds the `DropOldestQueue.hpp` /
  `FramePacer.hpp` headers, and in `PythonInterpreter.cpp` a Windows-only
  `process_exiting()` shim far from patches 0007/0008 — so no new
  `find_package()` requirement, `BuildRequires`, or shipped Python script.
- Release counter reset: **2.5.4-2 → 2.5.5-1** (workflow, `.copr/Makefile`
  and the README build example now substitute `@RELEASE@` with `1`), as on
  `release/2.5.4` the GitHub `release` job and COPR stay main-only, so this
  branch's `workflow_dispatch` build produces x86_64/aarch64 artifacts only.

**Fedora 45 updates re-check — all satisfied, bundle re-audited unchanged:**

- Current F45 updates vs the 2.5.4 packaging comments: `openssl-devel`
  **4.0.4** (was 3.5.x — the major-version jump is the main risk, exercised
  by the full CI build), `libcurl` 8.21.0, `python3-devel` 3.15.3,
  `assimp` 6.0.6, `ffmpeg-free` 9.0.3, `freetype` 2.14.3, `libpng` 1.6.59,
  `uv` 0.13.14. Key versions unchanged: CGAL 6.2.1, Eigen 5.0.1,
  Boost 1.90, OCCT 7.9.3, OpenCV 4.13. No `BuildRequires` change needed.
- Fedora 45 (x86_64 and aarch64): `wxGTK-devel` still only **3.2.11** while
  upstream requires wxWidgets 3.3 → bundled.
- `tbb-devel` ships shared libraries only (no `tbb-static` on either arch)
  while `SLIC3R_STATIC=1` needs a static TBB → bundled (2021.5).
- `openvdb-devel` 13.1.0 is a different major version than the pinned
  `tamasmeszaros` 8.2 fork (+ OpenEXR 2.5.5, Fedora has 3.4.13) → bundled.
- `libnoise`, `solvespace`, `wxinspector` are not packaged on either arch
  → stay bundled.

## [2.5.4-2] — 2026-12-20

### Fixed
- **Embedded Python: "Could not find the standard library directory!"** on
  startup. Root cause: the RPM shipped a skeleton home
  `/opt/OrcaSlicer/lib/python` with `lib/python3.15` symlinked to the system
  stdlib, which satisfied upstream's `valid_python_home()` check
  (`<home>/lib/pythonX.Y/encodings`), but CPython — initialised with that
  skeleton as `PyConfig.home` — derives its stdlib path from its own
  compiled-in `platlibdir` (`lib64` on Fedora) and looked for
  `/opt/OrcaSlicer/lib/python/lib64/python3.15`, which did not exist
  (the manual workaround was a hand-made `lib64 -> lib` symlink).
- **New patch `0008-system-python-home.patch`**: the embedded interpreter
  now uses the **system Python prefix `/usr`** as its home.
  `valid_python_home()` accepts a stdlib under either `lib/` or `lib64/`,
  `find_bundled_python_home()` tries `/usr` first on Linux, and the
  `python_lib` check prefers `lib64` when it exists. With
  `PyConfig.home=/usr`, CPython finds `/usr/lib64/python3.15` (including
  `lib-dynload` and the system `site-packages`) and `/usr/bin/python3.15`
  natively — no `/opt` skeleton symlinks are shipped any more, so the
  packaging no longer creates `/opt/OrcaSlicer/lib/python` at all
  (and `%files` drops the `lib/` entry).
- Release counter bumped **2.5.4-1 → 2.5.4-2** so installed systems receive
  the fix as a normal dnf update (workflow, `.copr/Makefile`, README and
  the spec changelog updated accordingly). The bundled set and all
  BuildRequires are unchanged; still no local build — verified by patch
  application on the 2.5.4 tree and CI builds for x86_64/aarch64.

## [2.5.4-1] — 2026-12-19

### Changed
- Packaging updated to upstream **OrcaSlicer 2.5.4** (released 2026-12-14,
  a maintenance update on top of 2.5.3): all seven patches verified to apply
  cleanly to the 2.5.4 sources (checked by applying them to the unpacked
  tarball — no local build, per packaging workflow; CI builds both arches).
  No patch, `BuildRequires` or spec change is required beyond this entry.
- Upstream diff 2.5.3 → 2.5.4 (100 commits / 505 files) touches neither
  `deps/` nor the top-level / `src/` / `src/libslic3r` `CMakeLists.txt`
  files the patches modify; the only overlaps are
  `deps_src/imgui/imgui_widgets.cpp` and distant hunks in
  `src/slic3r/plugin/PythonInterpreter.cpp` (~1144/1192, far from patch
  `0007`'s hunk at ~177) — so no new third-party library or `find_package()`
  requirement appears and the patches stay byte-identical.
- Release counter reset: **2.5.3-2 → 2.5.4-1** (workflow, `.copr/Makefile`
  and the README build example now substitute `@RELEASE@` with `1`).
- CI: the `release` job is now guarded to `refs/heads/main`, so a
  `workflow_dispatch` build on `release/2.5.4` produces x86_64/aarch64
  artifacts only and does not publish a premature GitHub Release; the
  release is created by the push to `main` after merge (COPR likewise
  builds from `main`).

**Bundled set — re-audited, cannot be reduced further:**

- Fedora 45 (checked for both `x86_64` and `aarch64`): `wxGTK-devel` is
  still only **3.2.11** while upstream requires wxWidgets 3.3 → bundled.
- `tbb-devel` 2023.2.0 ships shared libraries only (no `.a` files, no
  `tbb-static` package on either arch) while `SLIC3R_STATIC=1` needs a
  static TBB → bundled (2021.5).
- `openvdb-devel` 13.1.0 is a different major version than the pinned
  `tamasmeszaros` 8.2 fork upstream uses (+ its OpenEXR 2.5.5, Fedora has
  3.4.13) → both stay bundled.
- `libnoise`, `solvespace`, `wxinspector` are not packaged in Fedora 45
  on either arch → stay bundled.
- Everything else (Python 3.15, Boost, CGAL 6.2, Eigen 5.0.1, OpenCV,
  OCCT, Assimp, FFmpeg, uv, …) already comes from the system as before;
  no system package had to be installed for this update.

## [2.5.3-2] — 2026-11-30

> The build number was bumped from `-1` to `-2` before anything was published:
> the `-1` build was never produced — release `2.5.3-2` is the first 2.5.3
> package. Everything below applies to it.

### Changed
- Packaging verified against upstream **OrcaSlicer 2.5.3** (released
  2026-11-28): all seven patches apply cleanly to the 2.5.3 sources and no
  spec/workflow change is required — CI and COPR resolve the version from
  `releases/latest` and build it as `2.5.3-2`.
- Upstream diff 2.5.2 → 2.5.3 touches `deps/` only in the bundled `python3`
  (a Windows-specific winapi-audit patch); the bundled CPython is not used
  here — the package runs on the system Python — and no new third-party
  library or `find_package()` requirement appears anywhere else.
- **System Python 3.15:** the embedded interpreter now uses Fedora 45's
  default `python3` / `python3-devel` **3.15.2-1.fc45** instead of `python3.12`
  (BuildRequires `python3.12{,--devel}` → `python3-devel >= 3.15`). New patch
  `0007-python-version-from-cmake.patch` derives the `pythonX.Y` stdlib /
  executable names from the `find_package(Python3)` result
  (`ORCA_PYTHON_VERSION_SHORT`), removing the hardcoded `python3.12` in
  `PythonInterpreter.cpp`; the `%install` skeleton symlinks now point at
  `/usr/lib64/python3.15` and `/usr/bin/python3.15`.
- **System Python modules instead of bundling:** new `Requires: python3-numpy,
  python3-trimesh, python3-matplotlib, python3-shapely` for the shipped
  `resources/calib/temperature_tower/gen_belt_temp_tower.py`. The package still
  owns no `site-packages` of its own — everything comes from `dnf`.
- No other new `BuildRequires`: all requirements resolve against Fedora 45 at
  the required versions (CGAL 6.2.1, Eigen 5.0.1, Boost 1.90, OpenCV 4.13,
  OCCT 7.9.3, Assimp 6.0.5, LibDataChannel 0.23.1, FFmpeg 9.0, uv, Python
  3.15.2, …), so nothing had to be installed for the check.

**Bundled set — verified, cannot be reduced further:**

- **wxWidgets 3.3** is required by upstream `find_package(wxWidgets 3.3)`;
  Fedora 45 ships only wxGTK **3.2.11** → stays bundled.
- **TBB** must be static (`SLIC3R_STATIC=1`); Fedora's `tbb-devel` 2023.1.0 is
  shared-only (no static archives, no `tbb-static` package) → stays bundled
  (2021.5).
- **libnoise**, **SolveSpace/SLVS**, **wxInspector** are not packaged in Fedora
  at all → stay bundled.
- **OpenVDB**: upstream pins the `tamasmeszaros` 8.2 fork (plus its clang19
  patch). Fedora has `openvdb-devel` 13.1.0 — a different major version — so
  switching would need an API-compatibility validation build; left bundled
  together with **OpenEXR 2.5.5**, which exists only for that fork (Fedora
  ships 3.4.13).

## [2.5.2-1] — 2026-11-24

### Added
- **aarch64 support (Fedora 45):** the COPR project now enables the
  `fedora-45-aarch64` chroot, and GitHub Actions run a build matrix — `x86_64`
  on `ubuntu-latest` and `aarch64` on `ubuntu-24.04-arm` — with a separate
  `release` job that collects both architectures' RPMs before uploading them to
  the GitHub Release. Artifacts are uploaded per architecture
  (`orca-slicer-rpm-x86_64`, `orca-slicer-rpm-aarch64`).

### Changed
- Packaging release numbering reset: **2.5.1-7 → 2.5.2-1** (release counter
  restarts at 1 for the new upstream version).
- Scheduled CI/COPR builds now pick up upstream **OrcaSlicer 2.5.2**
  (both fetch `releases/latest` automatically). All six patches verified to
  apply cleanly to the 2.5.2 sources.
- `BuildRequires: libquadmath-devel` is now x86_64-only: the package does not
  exist in Fedora 45 on aarch64 (nothing provides it there), while on x86_64 it
  is required by `boost-devel`.
- The embedded-Python skeleton symlink uses `%{_libdir}` instead of a hardcoded
  `/usr/lib64` (same value on Fedora's 64-bit arches, but architecture-explicit).

### Fixed
- Version detection from the GitHub API no longer assumes pretty-printed JSON:
  the tag is extracted with `grep -oE '"tag_name"...'` (works for minified
  responses too) and validated as `X.Y[.Z]` before use. Without this, a minified
  response made `cut -d'"' -f4` return the release `url`
  (`https://api.github.com/.../releases/453424010`) instead of the tag, and the
  COPR aarch64 SRPM build (11387153) died in `wget` with exit code 8.
  Applied to `.copr/Makefile`, the CI workflow and the README instructions.

## [2.5.1-7] — 2026-11-15

### Changed
- Verified full build against upstream **OrcaSlicer 2.5.1** (scheduled CI builds
  always track the latest upstream release).
- Patch `0004-main-opencv-occt-system.patch` reworked to be version-agnostic:
  the OCCT `OpenCASCADE_DIR` hunk no longer depends on the exact surrounding
  context, so it applies cleanly to both 2.5.0 and 2.5.1.
- ZLIB now comes from the system (`zlib-ng-compat-devel`) instead of the
  bundled zlib (zlib-ng) build.

### Fixed
- Scheduled GitHub Action failure on 2026-11-15: `0004` hunk #2 failed to apply
  to the 2.5.1 source (upstream added a `WIN32`/`XML_STATIC` block before the
  OCCT section).

## [2.5.0-7] — 2026-11-08

### Changed
- Adapted packaging to **OrcaSlicer 2.5.0** and **Fedora 45** libraries.
- System libraries now used instead of bundled builds: Python 3.12, FFmpeg 9.0,
  Assimp 6.0.5, LibDataChannel 0.23.1, OCCT 7.9.3, Blosc 1.21.6, Boost 1.90
  (static), CGAL 6.2.1, OpenCV 4.13, uv (plus the pre-existing system set).
- Bundled only: wxWidgets 3.3, TBB (static), custom OpenVDB fork + OpenEXR 2.5.5,
  libnoise, SolveSpace/SLVS, wxInspector.
- CGAL now comes from the system (OrcaSlicer 2.5 requires `find_package(CGAL 6.2)`);
  the deps gate rejects system CGAL older than 6.2 and falls back to the bundled
  build otherwise.
- Removed `glew-devel` / OpenCSG (dropped upstream in 2.5.0).
- Parallelism moved into the `orca_jobs` RPM macro (default 2 for CI/COPR;
  local builds use `--define "orca_jobs 12"`).
- LTO disabled (`_lto_cflags`/`_lto_ldflags` set to empty): Fedora's auto-LTO
  exhausted `/tmp` during linking.
- Python stubgen module disabled (`ORCA_BUILD_PYTHON_STUBGEN_MODULE=OFF`): the
  static `boost_log` cannot be linked into a shared module.
- CI workflow: Fedora 45 container, `dnf builddep` instead of a duplicated
  dependency list, `RELEASE=7`.
- COPR Makefile: `RELEASE=7`.

### Added
- Embedded-Python skeleton under `/opt/OrcaSlicer/lib/python` using symlinks to
  the system Python 3.12 installation (`/usr/lib64/python3.12`,
  `/usr/bin/python3.12`) — no bundled CPython.
- Six patches (see `patches/`): system-library detection with CGAL ≥ 6.2 gate and
  `cmake/modules/FindBlosc.cmake`; conditional `DEPENDS` in bundled deps;
  system Python 3.12 (version range `3.12...3.13`) and Boost; system OpenCV/OCCT;
  guarded `install()`/`POST_BUILD` for bundled Python/FFmpeg; OCCT 7.9 / Boost.Asio
  1.90 compatibility shims.

### Fixed
- `Standard_Failure::what()` → `GetMessageString()` for OCCT 7.9.
- Missing `GC_MakeSegment2d.hxx` → `GCE2d_MakeSegment` on OCCT < 8.
- `boost::asio::ip::basic_resolver_iterator` → `basic_resolver_results::begin()`
  for Boost.Asio 1.90.
- `find_package(Python3 3.12)` (bare) replaced with the range `3.12...3.13`,
  since a bare `3.12` means "≥ 3.12" and would select python3.15.
- `opencv_world` → `${OpenCV_LIBRARIES}` (system OpenCV has no `opencv_world`).
- `OpenCASCADE_DIR` only pinned when the bundled OCCT config exists.
- `install()`/`POST_BUILD` libpython copy and FFmpeg `.so` installs guarded to
  run only when the bundled artifacts exist.

## [2.4.2-6] — 2026-08-09

### Added
- Initial RPM packaging of OrcaSlicer for Fedora (COPR).
- `deps/CMakeLists.txt`: maximum use of system `-devel` libraries (OpenSSL,
  libcurl, libpng, libjpeg-turbo, freetype, expat, zlib-ng, Eigen3, CGAL,
  cereal, GMP, MPFR, NLopt, Draco, Qhull, GLFW, OpenCV) with fallback to the
  bundled build when a package is missing.
- Bundled only: Boost, wxWidgets, OpenVDB, OCCT, OpenEXR, TBB, Blosc, GLEW,
  OpenCSG, libnoise.
- Installation into `/opt/OrcaSlicer` with desktop/icon integration.
