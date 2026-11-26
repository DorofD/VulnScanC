# EDK2/AMI: модель доказательств и резолвинг компонентов

**Дата:** 2026-11-03  
**Статус:** проект модели данных и алгоритма для P0-5/P0-6. Не является реализацией.  
**Основание:** `docs/sca/recommendations/00_report.md`, `docs/sca/landscape/01_sca_approaches.md`, EDK2 Build Specification, аудит `backend/data/test_analyze_project`.

## 1. Зачем нужен отдельный EDK2-резолвер

Для обычного C/C++ проекта достаточно манифеста или хеша директории. Для EDK2/AMI-прошивки этого недостаточно:

- зависимости описываются не пакетным менеджером, а **DSC/INF/DEC** и **build report**;
- часть кода — **upstream submodules** (OpenSSL, mbedTLS, libspdm, jansson, googletest, cmocka, oniguruma, brotli, libfdt, subhook, TPM, libtl);
- часть кода — **vendored** внутри пакетов (`CryptoPkg/Library/OpensslLib/openssl`);
- часть кода — **host tools** (`BaseTools/Source/C`), которые не входят в прошивку и не должны смешиваться с firmware-компонентами;
- часть кода — **закрытые пакеты AMI**, для которых нет исходников.

Поэтому EDK2-резолвер должен работать не с «директориями», а с **модулями, library instances и репозиториями**, и хранить для каждого звена источник доказательства.

## 2. Анатомия EDK2-проекта

### 2.1. DSC

Файл `.dsc` описывает платформу:

- `[Defines]` — `PLATFORM_NAME`, `PLATFORM_VERSION`, `SUPPORTED_ARCHITECTURES`, `IMAGE_ID`;
- `[Components]` — модули (INF), которые включаются в сборку;
- `[LibraryClasses]` — какие library instances используются для классов;
- `[Pcds*]` — PCD-настройки.

Для SCA DSC даёт **заявленный** состав платформы. Он не гарантирует, что все library instances реально слинкованы: окончательный список определяется build system.

### 2.2. INF

Файл `.inf` описывает модуль или library instance:

- `[Defines]` — `BASE_NAME`, `FILE_GUID`, `MODULE_TYPE`, `VERSION_STRING`;
- `[LibraryClasses]` — какие library classes нужны;
- `[Sources]` — исходники;
- `[Packages]` — DEC-пакеты;
- `[Pcd]`, `[Guids]`, `[Protocols]`.

Для SCA INF даёт **потребности модуля** в library classes, но не говорит, какой именно instance выбран. Это важно: `CryptLib` может быть `BaseCryptLib`, `PeiCryptLib`, `RuntimeCryptLib`, `SmmCryptLib` — разные компоненты.

### 2.3. DEC

`.dec` описывает пакет: `[Defines]`, `[Includes]`, `[LibraryClasses]`, `[Pcds]`, `[Guids]`, `[Protocols]`. Для SCA DEC полезен для сопоставления имён классов и пакетов, но не даёт версий.

### 2.4. AsBuilt INF

EDK2 Build Specification 8.7: build system генерирует AsBuilt INF для **каждого модуля, собранного из исходников**. В секции `[LibraryClasses]` перечисляются **все library instances, которые были слинкованы с модулем**, с Doxygen-тегом `@LIB_INSTANCES`:

```ini
[LibraryClasses]
  ## @ LIB_INSTANCES
  # MdePkg/Library/BaseDebugLibSerialPort/BaseDebugLibSerialPort.inf
```

Это ключевой источник: он показывает **фактически использованные** library instances, а не только заявленные. Ограничение: AsBuilt INF создаётся только для source modules; binary modules не получают AsBuilt INF (см. 8.7).

### 2.5. Build report

EDK2 Build Specification 13.1: Build Report Generation (BRG) — часть build process, отчёт о платформе после успешной сборки. Отчёт включает:

- **PCD Information** — полный platform configuration database;
- **LIBRARY Information** — library class/instance mapping, constructor/destructor;
- **DEPEX Information** — module dependency information;
- **BUILD Information** — toolchain tag, compiler/linker options;
- **FLASH Information** — firmware device/volume;
- **PREDICTION Information** — порядок диспетчеризации;
- **Module Information** — сведения о модуле, включая SHA1 hash `.efi`.

Build Specification 13.8.2: в module section перечислены все libraries, использованные модулем, с `Library INF Path`, `Class`, `C` (constructor), `D` (destructor), `Time`. Это **самый сильный** источник для графа.

Отчёт генерируется при использовании опции `-Y` (набор отчётов задаётся интегратором; например, `LIBRARY`, `DEPEX`, `MODULE`, `BUILD`; точные имена опций нужно уточнить в используемой версии EDK2). В отчёте SHA1 — это хеш `.efi` для сверки, а не хеш для SBOM; для SBOM использовать SHA-256/Streebog.

### 2.6. `.gitmodules` и submodules

EDK2 использует git submodules для сторонних библиотек. `.gitmodules` даёт URL и путь, а `git submodule status` — pinned commit. Это лучший источник версии для submodule-компонентов: commit важнее tag, потому что tag может быть пересобран/переписан.

В фикстуре `backend/data/test_analyze_project/.gitmodules` — 14 submodule-записей: `openssl`, `cmocka`, `oniguruma`, `brotli` (два), `jansson`, `googletest`, `subhook`, `libfdt`, `mipisyst`, `mbedtls`, `libspdm`, `TPM`, `libtl`. Это готовый тестовый набор для резолвера.

### 2.7. Generated Makefiles / AutoGen

Build system генерирует `AutoGen` и Makefiles. В Makefiles есть `LIBS`/`gen_libs` (пути library instances) и флаги компиляции. Это fallback evidence, если build report недоступен. Но Makefiles менее надёжны, чем build report: они могут быть перегенерированы, содержать временные пути и не всегда отражают фактическую линковку.

### 2.8. BaseTools vs firmware

`BaseTools/Source/C` — host tools (GenFfs, GenFw, VfrCompile, LzmaCompress и т.д.), которые собираются и выполняются на хосте, а не входят в прошивку. Их нельзя считать firmware-компонентами. Резолвер должен различать:

- **firmware modules** — `.inf` из DSC `[Components]`;
- **host tools** — `BaseTools/Source/C/*/Makefile`;
- **vendored libraries** — `CryptoPkg/Library/OpensslLib/openssl`, `BaseTools/Source/C/BrotliCompress/brotli`;
- **submodules** — `.gitmodules`.

Это критично: иначе SBOM будет содержать OpenSSL дважды (как submodule и как vendored) и хостовые tools, которых нет в образе.

## 3. Источники evidence и приоритет

| Приоритет | Источник | Что даёт | Ограничение | Тип evidence |
|---|---|---|---|---|
| 1 | Build report EDK2 (`-Y LIBRARY,DEPEX,MODULE`) | library class/instance mapping, module deps, module INF path, SHA1 `.efi` | требует сборки и флагов; формат версия-зависим | `linked` |
| 2 | AsBuilt INF (`## @ LIB_INSTANCES`) | фактически слинкованные library instances для source module | только source modules; нет для binary modules | `linked` |
| 3 | DSC `[Components]` + INF `[LibraryClasses]` | заявленные модули и классы | не гарантирует фактическую линковку | `declared` |
| 4 | `.gitmodules` + `git submodule status` | URL и pinned commit | не говорит, какой модуль использует библиотеку | `submodule` |
| 5 | OSV `determineversion` по хешам | upstream repo/version/commit и score | экспериментальный API; покрытие неполное | `hash_match` |
| 6 | Вендорский SBOM/манифест AMI | имя, версия, supplier, PURL/CPE | зависит от вендора; может отсутствовать | `vendor_manifest` |
| 7 | Бинарные evidence (PE/EFI, `.sbom`, uSWID/coSWID) | строки, секции, символы, SWID | версия только при подтверждении; ложные строки | `binary` |
| 8 | Generated Makefiles/AutoGen | `LIBS`, `gen_libs`, флаги | временные пути; менее надёжно | `build_artifact` |

**Правило:** если есть build report/AsBuilt INF, DSC/INF — только `declared`, а не `linked`. Не смешивать `declared` и `linked` в одном поле без пометки.

## 4. Алгоритм резолвинга EDK2

### 4.1. Шаги

1. **Определить корни.** Найти `.dsc` (или несколько), `.gitmodules`, `BaseTools`, `CryptoPkg`, `MdePkg` и т.д.
2. **Разделить классы кода.** Firmware modules (DSC `[Components]`), host tools (`BaseTools/Source/C`), vendored libraries, submodules.
3. **Собрать build evidence.** Найти build report (по `-Y`), AsBuilt INF, generated Makefiles. Если build report есть — приоритет 1.
4. **Построить module → library instance mapping.**
   - из build report `LIBRARY` (или `MODULE` library sub-section);
   - иначе из AsBuilt INF `@LIB_INSTANCES`;
   - иначе из DSC/INF `[LibraryClasses]` как `declared`.
5. **Сопоставить library instance с репозиторием.**
   - если library instance — submodule path, взять URL/commit из `.gitmodules` + `git submodule status`;
   - если library instance — vendored path, определить upstream по OSV `determineversion` или по известному mapping (OpenSSL, mbedTLS, brotli, jansson...);
   - если library instance — EDK2 internal (`MdePkg`, `MdeModulePkg`), пометить `edk2-internal`;
   - если library instance — закрытый вендорский пакет, искать vendor manifest.
6. **Создать компонент.** `purl`, `version`, `confidence`, `evidence`, `direct/transitive`.
7. **Построить граф.** `module → library_instance → repo`; `direct` для модулей из DSC, `transitive` для library instances, подтянутых другими библиотеками.
8. **Сохранить unresolved.** Если версия/репозиторий не подтверждены — компонент с `status: unresolved`, а не пропуск.

### 4.2. Псевдокод

```python
def resolve_edk2(root: Path, build_dir: Path) -> ResolvedGraph:
    dsc = parse_dsc(root)
    modules = dsc.components
    submodules = parse_gitmodules(root)
    build_report = parse_build_report(build_dir)  # optional
    asbuilt = parse_asbuilt_inf(build_dir)        # optional

    graph = ResolvedGraph()
    for module in modules:
        linked = (
            build_report.libraries_for(module)
            or asbuilt.libraries_for(module)
            or declared_libraries(module)
        )
        for lib in linked:
            repo = map_library_to_repo(lib, submodules, root)
            component = make_component(
                name=lib.name,
                version=repo.version or None,
                purl=repo.purl or f"pkg:generic/edk2/{lib.name}",
                confidence=confidence_for(lib.evidence_kind, repo),
                evidence=lib.evidence,
                direct=module in dsc.components,
            )
            graph.add_component(component)
            graph.add_edge(module, component, kind=lib.evidence_kind)
    return graph
```

### 4.3. Пример: `CryptoPkg/Library/OpensslLib/OpensslLib.inf`

- DSC содержит модуль, который использует `CryptLib` (или `TlsLib`).
- INF `OpensslLib.inf` — library instance для `CryptLib`; внутри `[Sources]` — OpenSSL.
- AsBuilt INF/build report показывает, что `OpensslLib.inf` слинкован с модулем.
- `.gitmodules` содержит `CryptoPkg/Library/OpensslLib/openssl` с pinned commit.
- Резолвер создаёт компонент `openssl` с версией из commit/tag и evidence `linked`.
- Если build report недоступен, компонент `openssl` всё равно создаётся из `.gitmodules`, но evidence `submodule`, confidence ниже.

### 4.4. Пример: `BaseTools/Source/C/BrotliCompress/brotli`

- Это host tool, не firmware.
- Резолвер должен пометить `host_tool` и **не включать** в firmware SBOM (или включать отдельной секцией `metadata.tools`).
- Если ошибочно включить, SBOM будет содержать компонент, которого нет в образе.

### 4.5. Пример: закрытый AMI-пакет

- Нет `.inf`, нет `.gitmodules`, нет исходников.
- Вендорский манифест: `name`, `version`, `supplier`, `purl`/`cpe`.
- Если манифеста нет — бинарные evidence: PE/EFI, строки версии, `.sbom`/uSWID/coSWID.
- Компонент создаётся с `provenance: vendor_manifest` или `binary`, confidence ниже; версия только если подтверждена.

## 5. Граф зависимостей

### 5.1. Узлы

| Тип узла | Пример | Поля |
|---|---|---|
| `platform` | `OvmfPkg/OvmfPkgX64.dsc` | name, arch, dsc_path |
| `module` | `CryptoPkg/CryptRuntimeDxe/CryptRuntimeDxe.inf` | inf_path, module_type, file_guid |
| `library_instance` | `CryptoPkg/Library/OpensslLib/OpensslLib.inf` | inf_path, class, library_class |
| `repo` | `https://github.com/openssl/openssl` | url, commit, tag, purl |
| `vendor_package` | `AMI BIOS package` | name, version, supplier, purl |

### 5.2. Рёбра

| `kind` | Значение | Источник |
|---|---|---|
| `declared` | модуль заявляет library class | DSC/INF |
| `linked` | модуль фактически слинкован с instance | build report/AsBuilt INF |
| `submodule` | repo подключён как submodule | `.gitmodules` |
| `vendor` | компонент из вендорского манифеста | vendor manifest |
| `binary` | компонент найден в бинарнике | binary evidence |

### 5.3. Direct/transitive

- `direct` — модуль включён в DSC `[Components]` и использует library instance напрямую.
- `transitive` — library instance подтянут другой library instance (например, `TlsLib` → `OpensslLib` → OpenSSL).
- Для SBOM CycloneDX `dependencies[]` — `module` → `library_instance`; `library_instance` → `repo`.
- Не выдавать `declared` за `linked`: в отчёте должно быть видно, что это заявленная зависимость.

## 6. PURL/CPE и идентификаторы

### 6.1. PURL

- Git submodule: `pkg:git/<host>/<owner>/<repo>@<commit>` (например, `pkg:git/github.com/openssl/openssl@e94fc26...`).
- Vendored upstream: тот же PURL, если upstream определён; иначе `pkg:generic/<name>@<version>`.
- EDK2 internal: `pkg:generic/edk2/<package>/<library>@<edk2-commit>` или `pkg:git/tianocore.org/edk2@<commit>`.
- AMI closed package: `pkg:generic/ami/<name>@<version>`; если есть SWID — `pkg:swid/<...>`.
- Не использовать `pkg:git/...` для локальной директории без upstream URL.

### 6.2. CPE

CPE — для сопоставления с NVD/БДУ. Для EDK2/OpenSSL: `cpe:2.3:a:openssl:openssl:<version>:*:*:*:*:*:*:*` (пример формата; конкретное значение зависит от версии). CPE не обязателен для CycloneDX, но полезен для БДУ/NVD.

### 6.3. Версия

- Для git submodule — commit (и tag, если есть).
- Для vendored upstream — версия из OSV `repo_info.version` или tag; если только commit — `version` может быть `commit:<sha>`.
- Для EDK2 internal — версия EDK2 (commit/tag), а не версия модуля.
- Для AMI — версия из вендорского манифеста; иначе `unresolved`.

## 7. Confidence

Рекомендуемая простая шкала (настраиваемая):

| Evidence | Base confidence | Комментарий |
|---|---:|---|
| build report `LIBRARY` | 0.95 | фактическая линковка |
| AsBuilt INF `@LIB_INSTANCES` | 0.90 | фактическая линковка source module |
| DSC/INF `[LibraryClasses]` | 0.60 | заявленная зависимость |
| `.gitmodules` + `git submodule status` | 0.80 | pinned commit, но не факт линковки |
| OSV `determineversion` score ≥ 0.9 | 0.85 | эвристика, не доказательство |
| OSV score 0.7–0.9 | 0.65 | эвристика с риском |
| vendor manifest | 0.70 | зависит от вендора |
| binary evidence | 0.40 | только при подтверждении |
| unresolved | 0.0 | нет версии |

Confidence компонента = min(base evidence, match confidence) с явной формулой в коде. Не складывать вероятности; не выдавать 0.95 для DSC-only.

## 8. JSON-пример компонента

```json
{
  "name": "openssl",
  "version": "3.0.7",
  "purl": "pkg:git/github.com/openssl/openssl@e94fc26ea2e57b139ed2dbe0f5cd2e86d6b91b1f",
  "cpe": "cpe:2.3:a:openssl:openssl:3.0.7:*:*:*:*:*:*:*",
  "supplier": {"name": "OpenSSL Foundation"},
  "confidence": 0.95,
  "evidence": {
    "kind": "edk2_build_report",
    "module": "CryptoPkg/CryptRuntimeDxe/CryptRuntimeDxe.inf",
    "library_class": "CryptLib",
    "library_instance": "CryptoPkg/Library/OpensslLib/OpensslLib.inf",
    "build_report_hash": "sha256:...",
    "source_commit": "e94fc26ea2e57b139ed2dbe0f5cd2e86d6b91b1f"
  },
  "properties": {
    "vulnscan:resolver": "edk2",
    "vulnscan:direct": "false",
    "vulnscan:evidence_kind": "linked"
  }
}
```

## 9. Ошибки и крайние случаи

1. **Build report отсутствует.** Использовать AsBuilt INF; если и его нет — DSC/INF `declared`. Не утверждать, что зависимость слинкована.
2. **Binary module.** AsBuilt INF не создаётся; использовать build report `MODULE` или binary evidence.
3. **Несколько DSC.** Один и тот же модуль может входить в несколько платформ; компонент должен быть привязан к платформе/сборке, а не только к проекту.
4. **Submodule не инициализирован.** `.gitmodules` есть, но `git submodule status` показывает `-` (не инициализирован). Версия неизвестна → `unresolved`, не выдумывать tag.
5. **Vendored + submodule дублирование.** OpenSSL может быть submodule и vendored; дедуплицировать по PURL/commit, а не по path.
6. **Host tools.** `BaseTools/Source/C` — не firmware; отдельная секция `metadata.tools`.
7. **EDK2 internal.** `MdePkg`, `MdeModulePkg`, `UefiCpuPkg` — внутренние компоненты; версия EDK2, не upstream-версия.
8. **Архитектуры.** Один модуль может иметь разные `[Sources]` для `IA32`/`X64`; компонент должен учитывать arch, иначе SBOM смешает разные сборки.
9. **PCD feature flags.** `[Pcd]` может включать/выключать код; build report `PCD` даёт фактическое состояние.
10. **Критические строки в бинарнике.** Версия в строке может быть ложной; binary evidence не должен автоматически становиться `version`.

## 10. Тестовый план для EDK2-фикстуры

Использовать `backend/data/test_analyze_project`:

1. **`.gitmodules`:** 14 submodule-записей; проверить, что резолвер создаёт компоненты для OpenSSL, mbedTLS, libspdm, jansson, googletest, cmocka, oniguruma, brotli, libfdt, subhook, TPM, libtl, mipisyst.
2. **DSC/INF:** проверить, что `CryptoPkg/Library/OpensslLib/OpensslLib.inf` и `OpensslLibCrypto.inf` не становятся «компонентами» сами по себе, а являются library instances.
3. **BaseTools:** проверить, что `BaseTools/Source/C/*` помечены `host_tool` и не попадают в firmware SBOM.
4. **Build report (если есть):** проверить `LIBRARY` mapping для `CryptRuntimeDxe`/`OpensslLib`.
5. **AsBuilt INF (если есть):** проверить `## @ LIB_INSTANCES` парсинг.
6. **Граф:** module → library instance → repo; `declared` и `linked` различаются.
7. **SBOM:** CycloneDX 1.6 JSON; PURL для submodules; `metadata.tools` для host tools.
8. **Negative tests:** отсутствие build report, неинициализированный submodule, binary module, дублирование OpenSSL.

## 11. AMI/closed packages

AMI-пакеты — отдельный путь:

1. **Vendor manifest** — если AMI предоставляет CSV/JSON/XML/CycloneDX/SPDX, импортировать и сопоставлять по имени/версии/PURL/CPE.
2. **Binary evidence** — PE/EFI, `.sbom`/uSWID/coSWID, строки версии, символы. Версия только при подтверждении.
3. **Supplier/provenance** — `supplier: AMI`, `provenance: vendor_manifest` или `binary`.
4. **Unresolved** — если версия не подтверждена, компонент остаётся в SBOM с `status: unresolved`; политика может требовать вендорский SBOM.
5. **Не хешировать исходники** — для закрытых пакетов их нет; хешировать бинарник (SHA-256/Streebog) для целостности.

## 12. Что должно быть в SBOM для EDK2/AMI

- `metadata.tools` — host tools (BaseTools) отдельно;
- `components[]` — firmware modules, library instances, repos, vendor packages;
- `dependencies[]` — module → library instance → repo;
- `properties` — `edk2:module_inf`, `edk2:library_class`, `edk2:evidence_kind`, `edk2:arch`, `ami:supplier`, `vulnscan:confidence`;
- `hashes` — SHA-256/Streebog для артефактов;
- `licenses` — из upstream/vendor, если известно.

## 13. Критерии приёмки

- Для фикстуры EDK2 строится граф module → library instance → repo.
- OpenSSL не дублируется как «директория» и «компонент»; один компонент с PURL.
- BaseTools host tools не попадают в firmware SBOM.
- Для каждого компонента есть `evidence_kind` и `confidence`.
- Для компонента без версии — `unresolved`, а не фиктивная версия.
- CycloneDX 1.6 JSON проходит валидацию.
- Negative tests: отсутствие build report, binary module, неинициализированный submodule.

## 14. Открытые вопросы

1. Какая версия EDK2 и какие `-Y` опции доступны в CI AMI/EDK2?
2. Есть ли build report в типичной сборке, или нужен отдельный шаг?
3. Как AMI поставляет закрытые пакеты: SBOM, CSV, SWID, подписанные манифесты?
4. Нужен ли `pkg:swid` для AMI или достаточно `pkg:generic`?
5. Нужен ли SPDX в дополнение к CycloneDX?
6. Как учитывать несколько архитектур/платформ в одном SBOM?

## 15. Ссылки

- EDK2 Build Specification, 8.7 Generated AsBuilt INF Files: https://github.com/tianocore-docs/edk2-BuildSpecification
- EDK2 Build Specification, 13.1 Build Report Generation Options: https://github.com/tianocore-docs/edk2-BuildSpecification
- EDK2 Build Specification, 13.8 Module Section: https://github.com/tianocore-docs/edk2-BuildSpecification
- EDK2 Build Specification, 8.5 Auto-generated Makefiles: https://github.com/tianocore-docs/edk2-BuildSpecification
- Package URL: https://www.packageurl.org/docs/purl/introduction
- CycloneDX: https://cyclonedx.org/specification/overview/
- SBOM4EDK2: https://github.com/MatchPoint/SBOM4EDK2
- VEX4EDK2: https://github.com/MatchPoint/VEX4EDK2
- OSV API: https://google.github.io/osv.dev/
