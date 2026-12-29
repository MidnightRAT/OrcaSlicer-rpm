# Журнал змін

[English](CHANGELOG.md) | **Українська**

Усі помітні зміни пакування OrcaSlicer RPM у цьому проєкті задокументовано тут.
Формат базується на [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Documentation
- **Чому встановлення `orca-slicer` тягне `texlive` (~1 ГБ)** — пояснено в
  README. `Requires: python3-matplotlib` несе слабку залежність matplotlib
  `Recommends: texlive-dvipng`, а `dnf` за замовчуванням встановлює слабкі залежності;
  дерево TeX у Fedora (~400 пакетів `texlive-*`, циклічно пов’язаних) тоді слідує
  одним махом — заміряно локально на 416 пакетів / 1,07 ГБ
  (видалення `texlive-dvipng` звільняє 552 пакети / 1 GiB). TeX **не** потрібен:
  matplotlib використовує його лише для `usetex=True`, тоді як шиповані скрипти
  рендерять текст через `matplotlib.textpath.TextPath`, а умовна залежність
  `Requires: (texlive-dvipng if texlive-base)` лишається незадоволеною, доки
  `texlive-base` відсутній. Рекомендоване встановлення:
  `sudo dnf install orca-slicer --setopt=install_weak_deps=0`
  (сам matplotlib: 295 пакетів / 497 MiB зі слабкими залежностями проти
  123 пакетів / 357 MiB без них; сам `orca-slicer` не оголошує слабких залежностей).
  Spec залишено як є навмисно — жорсткий `Requires` зберігає роботу шипованого
  скрипта без додаткових дій.
- Розділ встановлення з COPR тепер докладно розписує опцію
  `--setopt=install_weak_deps=0` (що вона робить, що також застосовується до
  `dnf update`, що пакет не має власних слабких залежностей) і дає команду
  прибирання для встановлення, яке вже потягло TeX: `sudo dnf remove texlive-dvipng` —
  перевірено, що це звільняє **552 пакети / 1 GiB** (416 із них `texlive-*`),
  зберігаючи встановленими `orca-slicer` і `python3-matplotlib`.

### Changed
- **GitHub Actions більше не запускається за тижневим розкладом.** Автоматичний
  тригер `push` звужено до пушів у `main`, які змінюють `orca-slicer.spec`
  або `patches/**` (раніше: будь-який пуш у `main`, крім змін README/`.copr/**`,
  плюс тижневий cron, що перезбирав останній upstream-реліз). Ручні запуски
  `workflow_dispatch` лишаються доступними, напр. щоб протестувати релізну гілку
  перед merge. Новий upstream-реліз OrcaSlicer тепер підхоплюється лише тоді,
  коли оновлення пакування потрапляє в `main` як зміна spec/патчів.

### Added
- **Українські переклади документації**: додано `README.uk.md` і
  `CHANGELOG.uk.md` поруч з англійськими оригіналами (які лишаються основними
  версіями). Англійські файли посилаються на українські і навпаки; обидві
  мовні версії синхронізовано зі станом пакування 2.5.5-1.

## [2.5.5-1] — 2026-12-28

### Changed
- Пакування оновлено під upstream **OrcaSlicer 2.5.5** (реліз 2026-12-27,
  maintenance update поверх 2.5.4): усі вісім патчів перевірено на чисте
  й послідовне застосування до вихідників 2.5.5 (перевірено накладанням, по порядку,
  на розпакований тарбол — лише офсети, перебазування патчів не потрібне).
  Upstream diff 2.5.4 → 2.5.5 (60 комітів / 1080 файлів, переважно профілі та
  i18n) не чіпляє ані `deps/`, ані пінів бандлів; у
  `src/libslic3r/CMakeLists.txt` він лише додає заголовки `DropOldestQueue.hpp` /
  `FramePacer.hpp`, а в `PythonInterpreter.cpp` — Windows-шим `process_exiting()`
  далеко від патчів 0007/0008, — тож нових вимог `find_package()`, `BuildRequires`
  чи шипованого Python-скрипта немає.
- Лічильник релізу скинуто: **2.5.4-2 → 2.5.5-1** (workflow, `.copr/Makefile`
  і приклад збірки в README тепер підставляють `@RELEASE@` зі значенням `1`), як на
  `release/2.5.4` джоб `release` на GitHub і COPR лишаються main-only, тож
  білд цієї гілки через `workflow_dispatch` дає лише артефакти x86_64/aarch64.

**Повторна перевірка оновлень Fedora 45 — усе задовольняється, аудит бандлу без змін:**

- Поточні updates F45 проти коментарів spec із часу 2.5.4: `openssl-devel`
  **4.0.4** (було 3.5.x — стрибок major-версії є головним ризиком, його покриває
  повний CI-білд), `libcurl` 8.21.0, `python3-devel` 3.15.3,
  `assimp` 6.0.6, `ffmpeg-free` 9.0.3, `freetype` 2.14.3, `libpng` 1.6.59,
  `uv` 0.13.14. Ключові версії незмінні: CGAL 6.2.1, Eigen 5.0.1,
  Boost 1.90, OCCT 7.9.3, OpenCV 4.13. Зміни `BuildRequires` не потрібні.
- Fedora 45 (x86_64 і aarch64): `wxGTK-devel` досі лише **3.2.11**, тоді як
  upstream вимагає wxWidgets 3.3 → бандлиться.
- `tbb-devel` постачає лише shared-бібліотеки (немає `tbb-static` на жодній
  архітектурі), тоді як `SLIC3R_STATIC=1` потребує статичного TBB → бандлиться (2021.5).
- `openvdb-devel` 13.1.0 — це інша major-версія, ніж закріплений форк
  `tamasmeszaros` 8.2 (+ OpenEXR 2.5.5, у Fedora є 3.4.13) → бандляться.
- `libnoise`, `solvespace`, `wxinspector` не пакуються на жодній архітектурі
  → лишаються бандлями.

## [2.5.4-2] — 2026-12-20

### Fixed
- **Вбудований Python: "Could not find the standard library directory!"** на
  старті. Першопричина: RPM шипив скелетний home
  `/opt/OrcaSlicer/lib/python` із `lib/python3.15`, симлінченим на системну stdlib,
  що задовольняло перевірку upstream `valid_python_home()`
  (`<home>/lib/pythonX.Y/encodings`), але CPython, ініціалізований із цим скелетом
  як `PyConfig.home`, виводить шлях своєї stdlib зі свого скомпільованого
  `platlibdir` (`lib64` у Fedora) і шукав `/opt/OrcaSlicer/lib/python/lib64/python3.15`,
  якого не існувало (ручним workaround був рукописний симлінк `lib64 -> lib`).
- **Новий патч `0008-system-python-home.patch`**: вбудований інтерпретатор
  тепер використовує **системний префікс Python `/usr`** як свій home.
  `valid_python_home()` приймає stdlib і під `lib/`, і під `lib64/`,
  `find_bundled_python_home()` першим на Linux перевіряє `/usr`, а перевірка
  `python_lib` віддає перевагу `lib64`, якщо він існує. За `PyConfig.home=/usr`
  CPython знаходить `/usr/lib64/python3.15` (разом із
  `lib-dynload` і системним `site-packages`) та `/usr/bin/python3.15`
  нативно — жодних скелетних симлінків під `/opt` більше не шипиться, тож
  пакування взагалі не створює `/opt/OrcaSlicer/lib/python`
  (і `%files` прибирає запис `lib/`).
- Лічильник релізу піднято **2.5.4-1 → 2.5.4-2**, щоб встановлені системи отримали
  виправлення як звичайне оновлення dnf (workflow, `.copr/Makefile`, README і
  журнал змін у spec оновлено відповідно). Набір бандлів і всі BuildRequires
  незмінні; локальної збірки досі немає — перевірено застосуванням патчів
  на дерево 2.5.4 і CI-білдами для x86_64/aarch64.

## [2.5.4-1] — 2026-12-19

### Changed
- Пакування оновлено під upstream **OrcaSlicer 2.5.4** (реліз 2026-12-14,
  maintenance update поверх 2.5.3): усі сім патчів перевірено на чисте застосування
  до вихідників 2.5.4 (перевірено накладанням на розпакований тарбол —
  без локальної збірки, згідно з практикою пакування; CI збирає обидві архітектури).
  Нові патчі, `BuildRequires` чи зміни spec не потрібні, окрім цього запису.
- Upstream diff 2.5.3 → 2.5.4 (100 комітів / 505 файлів) не чіпляє ані
  `deps/`, ані головних / `src/` / `src/libslic3r` файлів `CMakeLists.txt`,
  які змінюють патчі; єдині перетини — `deps_src/imgui/imgui_widgets.cpp`
  і далекі ханки в `src/slic3r/plugin/PythonInterpreter.cpp` (~1144/1192,
  далеко від ханка патча `0007` на ~177) — тож нових сторонніх бібліотек
  чи вимог `find_package()` не виникає, і патчі лишаються байт-у-байт тими самими.
- Лічильник релізу скинуто: **2.5.3-2 → 2.5.4-1** (workflow, `.copr/Makefile`
  і приклад збірки в README тепер підставляють `@RELEASE@` зі значенням `1`).
- CI: джоб `release` тепер захищено умовою `refs/heads/main`, тож білд гілки
  за `workflow_dispatch` на `release/2.5.4` дає лише артефакти x86_64/aarch64
  і не публікує передчасний GitHub Release; реліз створюється пушем у `main`
  після merge (COPR так само збирається з `main`).

**Набір бандлів — переаудит, зменшити далі неможливо:**

- Fedora 45 (перевірено для x86_64 і aarch64): `wxGTK-devel` досі лише
  **3.2.11**, тоді як upstream вимагає wxWidgets 3.3 → бандлиться.
- `tbb-devel` 2023.2.0 постачає лише shared-бібліотеки (немає файлів `.a`,
  немає пакета `tbb-static` на жодній архітектурі), тоді як `SLIC3R_STATIC=1`
  потребує статичного TBB → бандлиться (2021.5).
- `openvdb-devel` 13.1.0 — інша major-версія, ніж закріплений форк `tamasmeszaros`
  8.2, який використовує upstream (+ його OpenEXR 2.5.5, у Fedora є
  3.4.13) → обидва лишаються бандлями.
- `libnoise`, `solvespace`, `wxinspector` не пакуються у Fedora 45
  на жодній архітектурі → лишаються бандлями.
- Усе інше (Python 3.15, Boost, CGAL 6.2, Eigen 5.0.1, OpenCV,
  OCCT, Assimp, FFmpeg, uv, …) уже береться з системи, як і раніше;
  жодного системного пакета встановлювати для цього оновлення не довелося.

## [2.5.3-2] — 2026-11-30

> Номер збірки піднято з `-1` до `-2` до першої публікації:
> збірки 2.5.3-1 не було — реліз `2.5.3-2` є першим пакетом 2.5.3.
> Усе наведене нижче стосується його.

### Changed
- Пакування перевірено проти upstream **OrcaSlicer 2.5.3** (реліз
  2026-11-28): усі сім патчів чисто застосовуються до вихідників 2.5.3,
  і жодної зміни spec/workflow не потрібно — CI та COPR беруть версію з
  `releases/latest` і збирають її як `2.5.3-2`.
- Upstream diff 2.5.2 → 2.5.3 чіпляє `deps/`, лише в бандл-частині `python3`
  (Windows-патч winapi-аудиту); бандл-CPython тут не використовується
  — пакет працює на системному Python, — і жодна нова стороння бібліотека
  чи вимога `find_package()` ніде більше не з’являється.
- **Системний Python 3.15:** вбудований інтерпретатор тепер використовує
  `python3` / `python3-devel` Fedora 45 **3.15.2-1.fc45** за замовчуванням
  замість `python3.12` (BuildRequires `python3.12{,--devel}` → `python3-devel >= 3.15`).
  Новий патч `0007-python-version-from-cmake.patch` виводить імена stdlib /
  виконуваного файла `pythonX.Y` із результату `find_package(Python3)`
  (`ORCA_PYTHON_VERSION_SHORT`), прибираючи хардкод `python3.12` у
  `PythonInterpreter.cpp`; сімлінки скелета в `%install` тепер вказують на
  `/usr/lib64/python3.15` та `/usr/bin/python3.15`.
- **Системні Python-модулі замість бандлінгу:** нові `Requires: python3-numpy,
  python3-trimesh, python3-matplotlib, python3-shapely` для шипованого
  `resources/calib/temperature_tower/gen_belt_temp_tower.py`. Пакет досі
  не володіє власним `site-packages` — усе з `dnf`.
- Жодних інших нових `BuildRequires`: усі вимоги задовольняються Fedora 45
  на потрібних версіях (CGAL 6.2.1, Eigen 5.0.1, Boost 1.90, OpenCV 4.13,
  OCCT 7.9.3, Assimp 6.0.5, LibDataChannel 0.23.1, FFmpeg 9.0, uv, Python
  3.15.2, …), тож нічого встановлювати для перевірки не довелося.

**Набір бандлів — перевірено, зменшити далі неможливо:**

- **wxWidgets 3.3** вимагається upstream-івським `find_package(wxWidgets 3.3)`;
  Fedora 45 постачає лише wxGTK **3.2.11** → лишається бандлом.
- **TBB** мусить бути статичним (`SLIC3R_STATIC=1`); `tbb-devel` Fedora 2023.1.0
  — лише shared (немає статичних архівів, немає пакета `tbb-static`) → лишається
  бандлом (2021.5).
- **libnoise**, **SolveSpace/SLVS**, **wxInspector** взагалі не пакуються
  у Fedora → лишаються бандлями.
- **OpenVDB**: upstream закріплює форк `tamasmeszaros` 8.2 (плюс його clang19-патч).
  У Fedora є `openvdb-devel` 13.1.0 — інша major-версія, — тож перехід вимагав би
  білду валідації API-сумісності; залишено бандлом разом із **OpenEXR 2.5.5**,
  який існує лише для того форку (у Fedora є 3.4.13).

## [2.5.2-1] — 2026-11-24

### Added
- **Підтримка aarch64 (Fedora 45):** у COPR-проєкті ввімкнено chroot
  `fedora-45-aarch64`, а GitHub Actions запускають матрицю збірок — `x86_64`
  на `ubuntu-latest` і `aarch64` на `ubuntu-24.04-arm`, — з окремим
  джобом `release`, що збирає RPM обох архітектур перед завантаженням їх
  у GitHub Release. Артефакти завантажуються поархітектурно
  (`orca-slicer-rpm-x86_64`, `orca-slicer-rpm-aarch64`).

### Changed
- Нумерацію пакувальної збірки скинуто: **2.5.1-7 → 2.5.2-1** (лічильник релізу
  перезапускається з 1 для нової upstream-версії).
- Заплановані CI/COPR-збірки тепер підхоплюють upstream **OrcaSlicer 2.5.2**
  (обидві автоматично беруть `releases/latest`). Усі шість патчів перевірено
  на чисте застосування до вихідників 2.5.2.
- `BuildRequires: libquadmath-devel` тепер лише для x86_64: пакета не існує
  у Fedora 45 на aarch64 (на цій архітектурі нічого його не надає), тоді як
  на x86_64 його вимагає `boost-devel`.
- Сімлінк скелета системного Python використовує `%{_libdir}` замість хардкоду
  `/usr/lib64` (те саме значення на 64-бітних архітектурах Fedora, але архітектурно
  явно).

### Fixed
- Визначення версії з GitHub API більше не припускає pretty-printed JSON:
  тег тепер витягується через `grep -oE '"tag_name"...'` (працює і для мініфікованих
  відповідей) і валідується як `X.Y[.Z]` перед використанням. Без цього мініфікована
  відповідь змушувала `cut -d'"' -f4` повертати `url` релізу
  (`https://api.github.com/.../releases/453424010`) замість тегу, і SRPM-білд aarch64
  у COPR (11387153) помирав у `wget` із кодом виходу 8. Застосовано до
  `.copr/Makefile`, CI-workflow і інструкцій у README.

## [2.5.1-7] — 2026-11-15

### Changed
- Перевірено повну збірку проти upstream **OrcaSlicer 2.5.1** (заплановані
  CI-білди завжди стежать за останнім upstream-релізом).
- Патч `0004-main-opencv-occt-system.patch` перероблено так, щоб він не залежав
  від версії: OCCT-ханк `OpenCASCADE_DIR` більше не залежить від точного
  навколишнього контексту, тож чисто застосовується і до 2.5.0, і до 2.5.1.
- ZLIB тепер береться з системи (`zlib-ng-compat-devel`) замість бандл-збірки
  zlib (zlib-ng).

### Fixed
- Падіння запланованого GitHub Action 2026-11-15: ханк #2 патча `0004`
  не застосувався до вихідників 2.5.1 (upstream додав блок `WIN32`/`XML_STATIC`
  перед секцією OCCT).

## [2.5.0-7] — 2026-11-08

### Changed
- Адаптація пакування під **OrcaSlicer 2.5.0** та бібліотеки Fedora 45.
- Системні бібліотеки тепер використовуються замість бандл-збірок: Python 3.12,
  FFmpeg 9.0, Assimp 6.0.5, LibDataChannel 0.23.1, OCCT 7.9.3, Blosc 1.21.6,
  Boost 1.90 (статичний), CGAL 6.2.1, OpenCV 4.13, uv (плюс попередній системний набір).
- Бандлиться лише: wxWidgets 3.3, TBB (статичний), кастомний форк OpenVDB + OpenEXR 2.5.5,
  libnoise, SolveSpace/SLVS, wxInspector.
- CGAL тепер береться з системи (OrcaSlicer 2.5 вимагає `find_package(CGAL 6.2)`);
  ворота відхиляють системний CGAL, старіший за 6.2, і інакше роблять фолбек
  на бандл-збірку.
- Прибрано `glew-devel` / OpenCSG: GLEW і OpenCSG видалено в upstream 2.5.0.
- Паралелізм винесено в RPM-макрос `orca_jobs` (за замовчуванням 2 для CI/COPR;
  локально — `--define "orca_jobs 12"`).
- LTO вимкнено (`_lto_cflags`/`_lto_ldflags` задано порожніми): Fedora auto-LTO
  вичерпував `/tmp` під час лінкування.
- Python stubgen-модуль вимкнено (`ORCA_BUILD_PYTHON_STUBGEN_MODULE=OFF`):
  статичний boost_log не лінкується в shared-модуль.
- CI-workflow: контейнер fedora:45, `dnf builddep` замість дубльованого списку
  залежностей, `RELEASE=7`.
- `.copr/Makefile`: `RELEASE=7`.

### Added
- Скелет вбудованого Python під `/opt/OrcaSlicer/lib/python` із симлінками на
  системну інсталяцію Python 3.12 (`/usr/lib64/python3.12`,
  `/usr/bin/python3.12`) — без бандл-CPython.
- Шість патчів (див. `patches/`): виявлення системних бібліотек із воротами CGAL ≥ 6.2
  і `cmake/modules/FindBlosc.cmake`; умовні `DEPENDS` у бандл-deps;
  системні Python 3.12 (версійний діапазон `3.12...3.13`) і Boost;
  системні OpenCV/OCCT; захищені `install()`/`POST_BUILD` для бандл Python/FFmpeg;
  шими сумісності з OCCT 7.9 / Boost.Asio 1.90.

### Fixed
- `Standard_Failure::what()` → `GetMessageString()` для OCCT 7.9.
- Відсутній `GC_MakeSegment2d.hxx` → `GCE2d_MakeSegment` на OCCT < 8.
- `boost::asio::ip::basic_resolver_iterator` → `basic_resolver_results::begin()`
  для Boost.Asio 1.90.
- `find_package(Python3 3.12)` (голе) замінено діапазоном `3.12...3.13`,
  оскільки голе `3.12` означає «≥ 3.12» і вибрало б python3.15.
- `opencv_world` → `${OpenCV_LIBRARIES}` (у системного OpenCV немає `opencv_world`).
- `OpenCASCADE_DIR` фіксується, лише коли існує бандл-конфіг OCCT.
- `install()`/`POST_BUILD` копіювання libpython і встановлення `.so` FFmpeg
  захищено, щоб вони виконувалися лише коли бандл-артефакти існують.

## [2.4.2-6] — 2026-08-09

### Added
- Початкове RPM-пакування OrcaSlicer для Fedora (COPR).
- `deps/CMakeLists.txt`: максимальне використання системних `-devel` бібліотек
  (OpenSSL, libcurl, libpng, libjpeg-turbo, freetype, expat, zlib-ng,
  Eigen3, CGAL, cereal, GMP, MPFR, NLopt, Draco, Qhull, GLFW, OpenCV)
  із поверненням до бандл-фолбеку, коли пакета немає.
- Бандлиться лише: Boost, wxWidgets, OpenVDB, OCCT, OpenEXR, TBB, Blosc,
  GLEW, OpenCSG, libnoise.
- Встановлення в `/opt/OrcaSlicer` із desktop/icon-інтеграцією.
