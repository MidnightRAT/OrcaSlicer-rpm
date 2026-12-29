# OrcaSlicer RPM

[English](README.md) | **Українська**

[![Build OrcaSlicer RPM](https://github.com/MidnightRAT/OrcaSlicer-rpm/actions/workflows/build-rpm.yml/badge.svg)](https://github.com/MidnightRAT/OrcaSlicer-rpm/actions/workflows/build-rpm.yml)
[![Latest Release](https://img.shields.io/github/v/release/MidnightRAT/OrcaSlicer-rpm)](https://github.com/MidnightRAT/OrcaSlicer-rpm/releases/latest)

RPM-пакування для [OrcaSlicer](https://github.com/OrcaSlicer/OrcaSlicer) — відкритого FDM-слайсера для 3D-принтерів, зібраного з **максимальним використанням системних бібліотек** із `-devel` пакетів Fedora.

## Donate

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/redeyesnightrat)

## Стратегія залежностей

Де це можливо, пакет використовує **системні бібліотеки** з `-devel` пакетів Fedora 45:

- Python 3.15 (вбудований інтерпретатор; `python3` за замовчуванням у Fedora 45), FFmpeg 9.0, Assimp 6.0.6, LibDataChannel 0.23,
  OCCT 7.9.3, Blosc, Boost 1.90 (статичний), CGAL 6.2.1, OpenCV 4.13, uv
- OpenSSL 4.0.4, libcurl, libpng, libjpeg-turbo, freetype, expat, zlib-ng (системний ZLIB)
- Eigen3 5.0.1, cereal (лише заголовки), GMP, MPFR, NLopt, Draco, Qhull, GLFW

> **CGAL.** Для OrcaSlicer 2.5 потрібен `find_package(CGAL 6.2)`, а Fedora 45 постачає
> рівно CGAL 6.2.1 — тож CGAL береться з системи. Патч для deps зберігає воротарну перевірку версії:
> системний CGAL, старіший за 6.2, відхиляється, і натомість використовується бандл-збірка
> CGAL 6.2.1 як запасний варіант.

Бундлюються лише ті бібліотеки, для яких не існує сумісної версії в дистрибутиві
(або які потребують власних патчів), через `deps/`:

- wxWidgets 3.3.2 (у Fedora 45 є лише wxGTK 3.2.11), TBB 2021.5 (статичний,
  Fedora постачає `tbb-devel` лише у shared-вигляді),
  OpenVDB (кастомний форк `tamasmeszaros`) + OpenEXR 2.5.5 для нього,
  libnoise, SolveSpace/SLVS, wxInspector

Логіка виявлення системних бібліотек живе у восьми патчах:

- `patches/0001-deps-system-libraries.patch` — `deps/CMakeLists.txt` перевіряє систему
  на наявність перелічених вище бібліотек у не-Flatpak Linux-збірках і пропускає їхню
  бандл-збірку для всього знайденого (плюс воротарна перевірка CGAL ≥ 6.2). Якщо пакет
  відсутній, граф **автоматично повертається до бандл-збірки**
  (запасний варіант, без жорсткої помилки). Також додає `cmake/modules/FindBlosc.cmake`,
  бо Fedora постачає лише підроблений конфіг `c-blosc-config.cmake`, а OpenVDB потребує
  таргет `Blosc::blosc`.
- `patches/0002-bundled-deps-guard-depends.patch` — бандл-проєкти `CGAL`/`Eigen`/
  `OpenVDB`/`MPFR` (external projects) залежать лише від тих таргетів `dep_*`, які
  реально існують; решта (Boost/Eigen/GMP/MPFR/Blosc) береться з системи, і їхні
  таргети пропускаються.
- `patches/0003-main-python-boost-system.patch` — основна збірка використовує
  Python 3.15 дистрибутива (версійний діапазон `3.15...3.16`, оскільки голе `3.15`
  означає «≥ 3.15» і вибрало б майбутній 3.16) і системний Boost
  (`Boost_NO_SYSTEM_PATHS FALSE`); `Python3_ROOT_DIR` фіксується лише тоді, коли
  розкладка бандл-CPython справді існує.
- `patches/0004-main-opencv-occt-system.patch` — у системного OpenCV Fedora немає
  таргета/бібліотеки `opencv_world` (яку створювала бандл-збірка), тож
  `src/libslic3r/CMakeLists.txt` лінкує `${OpenCV_LIBRARIES}` (core/imgproc/imgcodecs);
  `OpenCASCADE_DIR` фіксується лише тоді, коли бандл-конфіг OCCT присутній у префіксі
  deps. OCCT-ханк не залежить від версії і застосовується до OrcaSlicer 2.5.0–2.5.5.
- `patches/0005-src-python-ffmpeg-install-guards.patch` — `INSTALL_RPATH` отримує
  `$ORIGIN`, а POST_BUILD-копія libpython та `install()` для `.so` FFmpeg
  захищені так, що виконуються лише тоді, коли бандл Python/FFmpeg справді існує.
- `patches/0006-occt-7.9-boost-asio-compat.patch` — сумісність із OCCT 7.9 (Fedora):
  `Standard_Failure::what()` → `GetMessageString()`, відсутній `GC_MakeSegment2d.hxx`
  → `GCE2d_MakeSegment`; Boost.Asio 1.90:
  `basic_resolver_iterator` → `basic_resolver_results::begin()`.
  Також вимикає `ORCA_BUILD_PYTHON_STUBGEN_MODULE` (статичний boost_log не можна
  лінкувати в shared-модуль).
- `patches/0007-python-version-from-cmake.patch` — імена stdlib/виконуваного файла
  `pythonX.Y` у `PythonInterpreter.cpp` виводяться з версії інтерпретатора, знайденого
  `find_package(Python3)` (макрос `ORCA_PYTHON_VERSION_SHORT`), замість хардкоду
  `python3.12`, тож імена завжди відповідають залінкованому Python.
- `patches/0008-system-python-home.patch` — вбудований інтерпретатор використовує
  **системний префікс Python `/usr`** як свій home замість скелета під
  `/opt/OrcaSlicer/lib/python`: `valid_python_home()` приймає розкладки stdlib і під
  `lib/`, і під `lib64/`, `find_bundled_python_home()` на Linux першим перевіряє `/usr`,
  а перевірка `python_lib` обирає `lib64`, якщо він існує. За `PyConfig.home=/usr`
  CPython виводить свою stdlib зі свого скомпільованого `platlibdir` (`lib64` у Fedora →
  `/usr/lib64/python3.15`); раніше він шукав `lib64/python3.15` під скелетним home
  і падав із *"Could not find the standard library directory!"*.

> **Пастка з генератором збірки:** основна збірка має використовувати **одно-конфігураційний
> Ninja** (`-G Ninja` + `-DCMAKE_BUILD_TYPE=Release`), а **не** upstream-івський
> `Ninja Multi-Config`. Конфіги системних qhull/glfw у Fedora експортують imported-таргети
> лише з конфігурацією `NOCONFIG`; multi-config генератор падає на етапі перевірки
> configure з `IMPORTED_LOCATION not set`.

> **Пастка пакування (`stb_dxt`):** вбудована міні-бібліотека лише з заголовків
> `deps_src/stb_dxt/CMakeLists.txt` безумовно запускає `install()`, який кладе
> `include/stb_dxt/stb_dxt.h` та `lib/cmake/stb_dxt/stb_dxtTargets.cmake` у префікс
> встановлення. Це dev-артефакти лише для збірки, і вони **не پوششені** `%files`
> у spec, тож `rpmbuild` обривається на фазі пакування з
> *"installed (but not packaged) files"*. Секція `%install` видаляє
> `%{buildroot}/opt/OrcaSlicer/include` та `%{buildroot}/opt/OrcaSlicer/lib`
> перед пакуванням. Дерево `lib/` після цього не відтворюється — вбудований Python
> використовує системний префікс як home (див. нижче).

### Вбудований Python

GUI вбудовує CPython 3.15. Бандл-збірку CPython пропущено на користь системного
`python3` / `python3-devel` Fedora (версія дистрибутива за замовчуванням). Патч 0008
зорientовує `PythonInterpreter.cpp` на **системний префікс `/usr`** як home
інтерпретатора: `valid_python_home()` приймає stdlib і під `lib/`, і під `lib64/`,
`find_bundled_python_home()` першим на Linux перевіряє `/usr`, а перевірка stdlib
віддає перевагу `lib64`, якщо він присутній. За `PyConfig.home=/usr` CPython виводить
свою розкладку зі свого скомпільованого `platlibdir` (`lib64` у Fedora, однаково на
x86_64 і aarch64), тож знаходить `/usr/lib64/python3.15` (разом із `lib-dynload`
і системним `site-packages`) та виконуваний файл `/usr/bin/python3.15` — пакет
**не шипить** жодних файлів інтерпретатора і жодних сімлінків-скелетів під `/opt`.

Імена `python3.15` беруться з патча 0007 (`ORCA_PYTHON_VERSION_SHORT`), тож ідуть
за тим інтерпретатором, який вибере `find_package(Python3)`.

Python-пакети, встановлені з GUI, ідуть через системний `uv`
(`/usr/bin/uv`, зашитий через `-DORCA_BUNDLED_UV_EXECUTABLE`).

Жодні Python-модулі не бандляться: пакет не володіє власним `site-packages`.
Сторонні модулі, потрібні шипованому скрипту
`resources/calib/temperature_tower/gen_belt_temp_tower.py`, беруться з дистрибутива
і підтягуються як `Requires`: `python3-numpy`, `python3-trimesh`,
`python3-matplotlib`, `python3-shapely` (достатньо `sudo dnf install` — нічого не
вендориться).

> **Чому встановлення може потягнути `texlive` (~1 ГБ).** `python3-matplotlib` шипить
> `Recommends: texlive-dvipng`, а `dnf` за замовчуванням встановлює слабкі залежності.
> Дерево TeX у Fedora розбите на ~400 пакетів `texlive-*`, пов’язаних циклічними
> вимогами (`dblatex` ↔ `texlive-collection-*` ↔ `latexmk` ↔ `texlive-shtthesis`),
> тож один Recommend каскадом тягне все дерево — заміряно на
> **416 пакетів / 1,07 ГБ**. Тут TeX не потрібен жодним чином: шлях matplotlib із TeX
> (`usetex=True`) — лише для LaTeX-типізованих підписів, тоді як шиповані скрипти
> рендерять текст через `matplotlib.textpath.TextPath` (freetype/mathtext).
> Умовний `Requires: (texlive-dvipng if texlive-base)` означає, що matplotlib цілком
> щасливий без TeX, доки відсутній `texlive-base`. Перевірено чистим resolve у порожньому
> корені: `python3-matplotlib` → **295 пакетів / 497 MiB** зі слабкими залежностями
> проти **123 пакетів / 357 MiB** без них. Сам пакет не оголошує слабких залежностей,
> тож вимкнення їх нічого іншого не змінює — див. команду встановлення нижче.

## Встановлення

### З COPR (Fedora, рекомендовано)

```bash
sudo dnf copr enable chirikrat/OrcaSlicer-rpm

# Рекомендовано: --setopt=install_weak_deps=0 пропускає слабкі залежності, тож dnf
# НЕ потягне ~1 ГБ дерево texlive (див. примітку вище)
sudo dnf install orca-slicer --setopt=install_weak_deps=0
```

**Про `--setopt=install_weak_deps=0`:**

- без нього `dnf` встановлює кожен `Recommends:` кожної залежності, а тут це
  `python3-matplotlib`'s `Recommends: texlive-dvipng` → усе дерево TeX
  (~400 пакетів, ≈1 ГБ);
- сам `orca-slicer` не оголошує **жодних** слабких залежностей, тож опція нічого
  іншого не змінює — ви втрачаєте лише непотрібний каскад `texlive`;
- `python3-matplotlib` лишається повністю функціональним без TeX (шиповані скрипти
  ніколи не викликають LaTeX);
- опція також застосовується до оновлень: `sudo dnf update --setopt=install_weak_deps=0`;
- можете опустити її, якщо слабкі залежності потрібні саме вам, — встановлення
  працює в обох випадках.

**Вже встановлено і все одно отримано `texlive`?** Приберіть точку входу —
решту дерева TeX буде визнано осиротілою і прибрано в тій самій транзакції:

```bash
sudo dnf remove texlive-dvipng
```

Заміряний результат: **552 пакети / 1 GiB звільнено** (416 із них `texlive-*`).
`orca-slicer` і `python3-matplotlib` **не** видаляються — matplotlib жорстко вимагає
`texlive-dvipng` *лише доки* встановлений `texlive-base`
(`Requires: (texlive-dvipng if texlive-base)`), а ця умова зникає разом із деревом TeX.

(Сам `python3-matplotlib` не можна видалити, доки встановлений `orca-slicer`, —
пакет жорстко його вимагає.)

### З GitHub Release

Завантажте найновіший `orca-slicer-*.x86_64.rpm` (або `*.aarch64.rpm`) із
[Releases](https://github.com/MidnightRAT/OrcaSlicer-rpm/releases) і встановіть:

```bash
sudo dnf install orca-slicer-*.x86_64.rpm --setopt=install_weak_deps=0    # x86_64
sudo dnf install orca-slicer-*.aarch64.rpm --setopt=install_weak_deps=0   # aarch64
```

(`--setopt=install_weak_deps=0` необов’язковий — він пропускає описаний вище
каскад `texlive`; див. *З COPR*.)

### Збірка з вихідників

```bash
# Bootstrap-інструменти
sudo dnf install -y rpm-build rpmdevtools git git-lfs wget curl unzip

# Визначити версію та підготувати дерево rpmbuild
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

# Усі BuildRequires беруться з самого spec (єдине джерело правди)
sudo dnf builddep -y ~/rpmbuild/SPECS/orca-slicer.spec

# Збірка: паралелізм за замовчуванням 2 (CI/COPR, 7 ГБ RAM); на великій машині — 12
rpmbuild -ba --define "orca_jobs 12" ~/rpmbuild/SPECS/orca-slicer.spec
```

> `%build` завантажує і збирає бандл-частину `deps/` (потрібен доступ до мережі);
> збірка тривала. Системні бібліотеки розв’язуються на етапі configure з `-devel`
> пакетів, встановлених через `dnf builddep`.
>
> `rpmbuild -ba` створює **і** SRPM (`~/rpmbuild/SRPMS/*.src.rpm`), **і** бінарний
> RPM (`~/rpmbuild/RPMS/x86_64/*.x86_64.rpm`). Перевірте артефакти:
>
> ```bash
> rpmlint ~/rpmbuild/RPMS/x86_64/orca-slicer*.rpm   # 0 справжніх помилок
> rpm -qlp ~/rpmbuild/RPMS/x86_64/orca-slicer*.rpm  # перелік файлів
> ldd /opt/OrcaSlicer/bin/orca-slicer                # жодного "not found"
> /opt/OrcaSlicer/bin/orca-slicer --help             # smoke-тест
> ```
>
> > rpmlint повідомляє про помилки `dir-or-file-in-opt` за задумом — пакет
> > встановлюється в `/opt/OrcaSlicer`; решта знахідок
> > (`binary-or-shlib-defines-rpath` для навмисного `$ORIGIN` RUNPATH,
> > `files-duplicate`/`files-duplicated-waste`, `unstripped-binary-or-object`)
> > походить від upstream веб-активів і навмисного вибору без debug/без strip у spec.

## CI/CD

### GitHub Actions

**Weekly schedule немає**: новий upstream-реліз підхоплюється лише тоді,
коли пакування під нього оновлено в `main` (зміна `orca-slicer.spec` або
`patches/**`). Ручні запуски через `workflow_dispatch` лишаються доступними
(напр. щоб протестувати релізну гілку перед merge).

Автоматично на таких пушах у `main`:

1. Визначає найновішу версію OrcaSlicer з upstream `releases/latest`
2. Збирає src.rpm і RPM для **x86_64** (`ubuntu-latest`) та **aarch64**
   (`ubuntu-24.04-arm`) у контейнерах Fedora 45
   (`dnf builddep` встановлює все, що вимагає spec)
3. Джоб `release` завантажує RPM у GitHub Release
   (лише збірки з main; диспатчі гілок дають лише артефакти джобів)

### COPR

Автоматично збирається для Fedora 45 (**x86_64 і aarch64**) з найновішої гілки main:

- [Сторінка проєкту COPR](https://copr.fedorainfracloud.org/coprs/chirikrat/OrcaSlicer-rpm/)

**Примітка:** пуші в `main` запускають workflow лише тоді, коли змінюють
`orca-slicer.spec` або `patches/**`, — зміни лише README, файлів workflow,
`.copr/**` чи `CHANGELOG.md` окремо білд не стартують. У таких випадках
використовуйте `workflow_dispatch`.

## Структура проєкту

```
OrcaSlicer-rpm/
├── .copr/Makefile              # Скрипт збірки SRPM для COPR
├── .github/workflows/          # GitHub Actions workflow
├── orca-slicer.spec            # RPM spec (шаблон: @VERSION@ / @RELEASE@ = 1)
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

## Журнал змін

Повна історія релізів — у [CHANGELOG.uk.md](CHANGELOG.uk.md)
(англійська версія: [CHANGELOG.md](CHANGELOG.md)).

## Ліцензія

AGPL-3.0 (та сама, що й в OrcaSlicer)
