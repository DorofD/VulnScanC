# Как усилить VulnScanC как SCA-инструмент для C/C++ (EDK2/AMI)

**Дата:** 2026-11-03  
**Статус:** рекомендации по развитию. Не является планом обязательных работ и не является заключением о сертификации.  
**Объект:** VulnScanC (Flask backend, React frontend, PostgreSQL/pgvector, PyInstaller-модуль).  
**Основание:** `docs/sca/compliance/01_requirement_matrix.md`, `docs/sca/compliance/02_gaps_and_risks.md`, `docs/sca/landscape/*`, `docs/sca/requirements/*`, аудит кодовой базы.

> **Важно:** это документ анализа и проектирования. Он не меняет код. Все предлагаемые изменения ниже — рекомендации; каждую из них нужно реализовывать отдельным изменением с тестами и миграцией.

## 1. Краткое резюме

VulnScanC уже делает полезную и трудно воспроизводимую вещь: находит **vendored/submodule-компоненты C/C++ по хешам исходников**, определяет upstream-версию через OSV `determineversion`, ищет уязвимости по commit и сопоставляет CVE с БДУ ФСТЭК. Для EDK2/AMI-проектов это ниша с высокой ценностью: в прошивке зависимости часто не описаны пакетными менеджерами, а лежат в `CryptoPkg/Library/OpensslLib/openssl`, `BaseTools`, `MdePkg`, сторонних submodules и закрытых вендорских пакетах.

Но как **инструмент композиционного анализа** VulnScanC сейчас не имеет трёх вещей, без которых SCA-результат не является доказательным:

1. **ППК/SBOM как первого артефакта.** `sbom_generator.py` — демонстрационный файл с захардкоженными данными, в пайплайне не вызывается.
2. **Графа зависимостей и доказательства происхождения.** Компонент — это директория; нет связи «модуль EDK2 → library instance → upstream-репозиторий → уязвимость», нет различения прямых/транзитивных зависимостей и источников доказательства.
3. **Политики качества.** CI-запуск есть, но quality gate, baseline-диффа, SARIF-результатов и fail/break по severity нет.

**Главная рекомендация:** не превращать VulnScanC в универсальный SCA. Усилить именно нишу — **evidence-first резолвинг C/C++ компонентов в прошивочных проектах EDK2/AMI** — и сделать из него три слоя:

- **Evidence Collector** — собирает факты: файлы, git-сабмодули, DSC/INF, AsBuilt INF, build report EDK2, бинарные артефакты, вендорские манифесты.
- **Resolver** — преобразует факты в компоненты с версией, PURL/CPE, confidence и provenance; не выдумывает версии.
- **Risk Assessor** — сопоставляет компоненты с OSV/БДУ/KEV/EPSS, строит граф, VEX, quality gate и артефакты CycloneDX/SARIF/DOCX.

Это даёт не «универсальность», а **доказуемость**: для каждого компонента можно показать, откуда взята версия, почему матч принят, какие уязвимости применены и почему сборка прошла или не прошла.

### 1.1. Приоритеты P0

| ID | Изменение | Зачем | Ожидаемый результат |
|---|---|---|---|
| P0-1 | Рабочий SBOM/CycloneDX | Проект ГОСТ КАПО, раздел 9; ГОСТ Р 56939-2024 5.16.3.2 | Валидный CycloneDX JSON/XML, PURL, версии, хеши, provenance |
| P0-2 | Целостность данных и дедупликация | Сейчас `str(vuln)`, глобальная дедупликация по `osv_id`, snapshot не immutable | JSONB, уникальные ключи, upsert, воспроизводимые snapshots |
| P0-3 | Confidence и нормализация уязвимостей | Порог `score` отсутствует; БДУ ищется только по точному CVE | Порог матча, aliases, version ranges, fix version, provenance |
| P0-4 | Quality gate + SARIF + CLI | Нет fail/break, baseline, waiver | Политика, exit codes, SARIF 2.1.0, CI-интеграция |
| P0-5 | EDK2 resolver | Сборка EDK2 — главный источник зависимостей в нише | Граф module → library instance → repo; AsBuilt INF и build report |
| P0-6 | AMI/closed-package evidence | Закрытые пакеты AMI нельзя анализировать по исходникам | Вендорский SBOM/манифест + бинарные evidence + `unresolved` |

### 1.2. Что это даст по матрице соответствия

Сейчас: **1 ✅ / 16 🟡 / 21 ⬜** из 38 SCA-релевантных требований. P0 не «закроет всё», но должен перевести в ✅ или существенно продвинуть 8–10 требований: ППК/CycloneDX, граф зависимостей, рекомендации fix version, quality gate, VEX-предпосылки, воспроизводимость, дедупликацию и матчинг. Точную оценку нужно давать после реализации и проверки артефактов, а не авансом.

## 2. Принципы, которые нельзя терять

1. **Evidence over guessing.** Компонент без версии — это `unresolved` компонент, а не «примерная версия». В SBOM должно быть видно, что версия не подтверждена.
2. **Разделение идентичности и уязвимости.** Сначала нормализованный компонент (PURL/CPE/версия), затем уязвимость (OSV ID/CVE/BDU ID), затем связь. Сейчас эти слои смешаны в `search_data.py`.
3. **Воспроизводимость.** Повторный скан того же commit + того же build report должен давать тот же snapshot hash. Snapshot — immutable JSONB, а не строка ID, читаемая из текущих таблиц.
4. **Прозрачность матча.** Для каждого матча хранить `score`, `minimum_file_matches`, `estimated_diff_files`, `query_type` (`commit`/`version`), `resolver`, `source`. Без этого нельзя объяснить ложное срабатывание.
5. **Fail-closed политика.** Если quality gate не может достоверно оценить компонент, он не должен молча пропускать Critical/High. Он должен либо пометить `unresolved`, либо остановить сборку по политике.
6. **Сохранение ручного триажа.** `none/confirmed/denied`, комментарии и DOCX-отчёты — сильная сторона. Их нельзя ломать при переходе к SBOM.
7. **Offline-first.** Для ГОСТ/ФСТЭК-среды нужна работа без внешних API: локальный OSV-снимок, BDU XML, NVD/KEV/EPSS кэш. Внешний OSV — опциональный режим.

## 3. Что уже есть и что сохранить

### 3.1. Сильные стороны

- **Поиск vendored-компонентов по хешам файлов.** `Hasher.hash_directory()` + OSV `determineversion` — ядро, которое стоит сохранить и ускорить, а не выбрасывать.
- **Commit-based поиск уязвимостей.** `VulnFinder.search_vulnerabilities()` использует `repo_info.commit` и OSV `/v1/query` — это правильный подход для C/C++, где версия неоднозначна.
- **CVSS3/CVSS4.** `calculate_severities()` уже поддерживает оба поколения; это нужно перенести в нормализованный слой уязвимостей.
- **БДУ ФСТЭК.** Загрузка XML и сопоставление по CVE — уникальная российская часть; её нужно усилить, а не заменить.
- **Ручной триаж и отчёты.** Статусы, комментарии, DOCX — основа для аудита и ГОСТ-артефактов.
- **Bitbake/Yocto.** Отдельный сценарий с `license.manifest`, `.cve`, слоями — сохранить как второй resolver.
- **UI и AI/RAG.** Не трогать ради SCA-ядра; использовать для объяснения результатов, а не как источник истины.

### 3.2. Ключевые ограничения текущего кода

| Область | Факт в коде | Следствие |
|---|---|---|
| SBOM | `backend/app/services/dependencies/sbom_generator.py` — захардкоженные `data`, `print`, не вызывается | Нет ППК; CycloneDX не является артефактом |
| Дедупликация | `search_data.py`: `osv_vuln_ids` — глобальный список; проверка `vuln['id'] not in osv_vuln_ids` | Одна и та же OSV-ID у второго компонента теряется; дубли/пропуски |
| Хранение уязвимости | `search_data.py`: `full_data: str(vuln)`, чтение через `ast.literal_eval` | Нельзя фильтровать/индексировать; ломается при эволюции схемы OSV |
| Snapshot | `snapshots.components` — строка ID; чтение из текущих таблиц | Старый отчёт меняется после нового скана; snapshot не immutable |
| Компонент | `components` без `purl`, `cpe`, `supplier`, `confidence`, `evidence`; уникальность только по path в коде, не в БД | Нельзя экспортировать CycloneDX и объяснить provenance |
| Матчинг | `search_match`: выбирается максимум `score` без порога; `score >= 0` | Принимается матч `0.1`; ложноположительные компоненты |
| БДУ | `find_vulns_by_cve_id`: точное сравнение одного CVE; `get_bdu_vulnerabilities_by_component` — `fetch="one"` при списке | Пропуск CVE-aliases; теряются все БДУ-уязвимости кроме первой |
| BDU код | `update_vulns` определён дважды; `requests.get(verify=False)` без timeout | Дублирование логики, небезопасный TLS, зависания |
| Производительность | `search_all_matches` обходит все директории и для каждой вызывает `hash_directory`, которая снова обходит поддерево | Квадратичная сложность; для EDK2-дерева это критично |
| CI | Нет quality gate, baseline, SARIF-экспорта; scheduled-запуск — не gate | Не выполняет 8.1.9 проекта ГОСТ КАПО |
| Безопасность | Часть `/search_data`, `/save_hashes`, `/binary` без JWT; CORS без allowlist; `verify=False` | Не production-ready для доверенного SCA |

## 4. Целевая архитектура

### 4.1. Поток данных

```
Source tree / git / EDK2 build / binary / vendor manifest
        │
        ▼
Evidence Collector  ──►  Evidence Store (JSONB)
        │
        ▼
Component Resolver  ──►  Component Identity (PURL/CPE/version/confidence)
        │
        ▼
Vulnerability Resolver ──► OSV / BDU / KEV / EPSS / CWE / fix version
        │
        ▼
Graph Builder ──► Dependency Graph (nodes/edges, direct/transitive)
        │
        ▼
Policy Engine ──► Quality Gate / VEX / Waivers / Baseline diff
        │
        ▼
Artifact Builder ──► CycloneDX / SARIF / JSON / DOCX / SPDX (optional)
```

Ключевое изменение: **резолвер не должен сам ходить в OSV за версией**. Он сначала собирает evidence, затем вызывает OSV, затем сохраняет результат с provenance. Это позволяет кэшировать, тестировать и работать офлайн.

### 4.2. Модули и ответственность

| Модуль | Ответственность | Не должен делать |
|---|---|---|
| `app/services/evidence/` | Сбор фактов: файлы, git, EDK2 build report, AsBuilt INF, binary, vendor manifest | Не выбирать версию и не ходить в OSV |
| `app/services/edk2/` | Парсинг DSC/INF/DEC/AsBuilt INF/build report, построение EDK2-графа | Не искать CVE |
| `app/services/resolver/` | Преобразование evidence в компонент: PURL, версия, confidence, provenance | Не смешивать разные evidence без приоритета |
| `app/services/matching/` | OSV commit/version query, aliases, version ranges, BDU mapping, fix version | Не строить SBOM |
| `app/services/policy/` | Quality gate, baseline, waivers, VEX, severity thresholds | Не менять историю snapshots |
| `app/services/sbom/` | CycloneDX export/import, schema validation, PURL/CPE/hashes | Не читать OSV напрямую |
| `app/services/graph/` | Узлы/рёбра, direct/transitive, graph API | Не хранить уязвимости как строку |
| `app/services/snapshots/` | Immutable snapshot JSONB, hash, schema_version | Не читать текущие таблицы для старого snapshot |
| `app/services/artifacts/` | SARIF, JSON, DOCX, SPDX | Не принимать решения о политике |

### 4.3. Модель evidence

Рекомендуемая структура (JSONB, не обязательно жёсткая таблица):

```json
{
  "kind": "edk2_build_report",
  "source": "build/DEBUG_.../BuildReport.txt",
  "collected_at": "2026-11-03T12:00:00Z",
  "confidence": 0.95,
  "payload": {
    "module": "CryptoPkg/Library/OpensslLib/OpensslLib.inf",
    "library_class": "CryptLib",
    "library_instance": "CryptoPkg/Library/OpensslLib/OpensslLib.inf",
    "repo": "https://github.com/openssl/openssl",
    "commit": "e94fc26ea2e57b139ed2dbe0f5cd2e86d6b91b1f",
    "build_report_hash": "sha256:..."
  }
}
```

Приоритет evidence для версии:

1. **Build report EDK2** (`-Y LIBRARY,DEPEX,MODULE`) — фактически слинкованные library instances.
2. **AsBuilt INF** (`@LIB_INSTANCES`) — фактически использованные library instances для модуля.
3. **DSC/INF/DEC** — заявленные library classes и компоненты.
4. **`.gitmodules` + `git submodule status`** — pinned commit и URL.
5. **OSV `determineversion` по хешам** — upstream-версия и commit.
6. **Вендорский SBOM/манифест** — версия и supplier для закрытых пакетов.
7. **Бинарные evidence** — строки/символы/секции `.sbom`/uSWID/coSWID; версия только если подтверждена.

Если evidence конфликтуют, хранить все и выбирать по приоритету, а не перезаписывать молча.

### 4.4. Модель данных (целевая)

Минимальные изменения, которые дают SBOM и воспроизводимость:

```sql
-- components
ALTER TABLE components ADD COLUMN purl TEXT;
ALTER TABLE components ADD COLUMN cpe TEXT;
ALTER TABLE components ADD COLUMN supplier JSONB;
ALTER TABLE components ADD COLUMN confidence DOUBLE PRECISION;
ALTER TABLE components ADD COLUMN evidence JSONB;
ALTER TABLE components ADD COLUMN direct BOOLEAN DEFAULT TRUE;
ALTER TABLE components ADD COLUMN status TEXT DEFAULT 'none';
CREATE UNIQUE INDEX components_project_path_uniq ON components (project_id, path);

-- vulnerabilities
ALTER TABLE vulnerabilities ADD COLUMN vuln_key TEXT;
ALTER TABLE vulnerabilities ADD COLUMN aliases JSONB DEFAULT '[]';
ALTER TABLE vulnerabilities ADD COLUMN severity JSONB;
ALTER TABLE vulnerabilities ADD COLUMN fixed_versions JSONB DEFAULT '[]';
ALTER TABLE vulnerabilities ALTER COLUMN full_data TYPE JSONB USING full_data::jsonb;
CREATE UNIQUE INDEX vulnerabilities_component_key_uniq
  ON vulnerabilities (component_id, vuln_key);

-- bdu_vulnerabilities
CREATE UNIQUE INDEX bdu_component_bdu_uniq
  ON bdu_vulnerabilities (component_id, bdu_id);

-- snapshots
ALTER TABLE snapshots ADD COLUMN schema_version TEXT;
ALTER TABLE snapshots ADD COLUMN content_hash TEXT;
ALTER TABLE snapshots ADD COLUMN payload JSONB;
```

`components.path` как уникальный ключ — временная мера. Для EDK2 лучше ввести `component_key` (`purl` или `module:<inf-path>`), потому что один upstream-репозиторий может встречаться в нескольких местах дерева.

### 4.5. Разделение слоёв в коде

Сейчас `SearchDataService.save_search_data()` делает всё: находит проект, добавляет компоненты, дедуплицирует уязвимости, создаёт snapshot. Это нужно разложить:

- `ComponentIngestService` — upsert компонентов и evidence.
- `VulnerabilityIngestService` — upsert уязвимостей по `(component_id, vuln_key)`.
- `SnapshotService` — строит immutable payload из нормализованных данных.
- `PolicyService` — оценивает snapshot по политике.
- `ArtifactService` — экспортирует CycloneDX/SARIF/DOCX.

Это не «красота ради красоты»: без разделения невозможно сделать baseline-дифф и quality gate, потому что они должны работать с snapshot, а не с текущими таблицами.

## 5. P0-изменения (обязательно)

### P0-1. Рабочий SBOM/CycloneDX

**Проблема:** `sbom_generator.py` — демонстрация, не функция. В `requirements.txt` есть `cyclonedx-python-lib`, но пайплайн её не использует. Нет API/CLI экспорта/импорта, нет PURL/CPE, нет валидации.

**Что сделать:**

1. Создать `app/services/sbom/sbom_service.py` с функциями:
   - `build_bom(snapshot) -> Bom`;
   - `export_json(bom) -> str`;
   - `export_xml(bom) -> str`;
   - `validate(bom) -> list[ValidationError]`;
   - `import_bom(path) -> NormalizedComponents`.
2. Использовать **CycloneDX 1.6 JSON** как основной формат (ECMA-424). 1.7 — опционально, если нужна совместимость с CodeScoring/новыми полями. Не смешивать версии в одном артефакте.
3. Обязательные поля Приложения А проекта ГОСТ КАПО:
   - `bomFormat`: `CycloneDX`;
   - `specVersion`: `1.6`;
   - `version`: `1`;
   - `metadata`: timestamp, tools, component (сам проект);
   - `components[]`: `type`, `name`, `version`, `purl`, `cpe` (если есть), `hashes`, `supplier`, `licenses`, `properties`.
4. Для каждого компонента:
   - `purl`: `pkg:git/<host>/<owner>/<repo>@<commit>` для git/submodule; `pkg:generic/<vendor>/<name>@<version>` для закрытых вендорских пакетов; `pkg:swid/...` — если есть SWID.
   - `version`: только подтверждённая версия; иначе `unresolved` в `properties` и `version` не выдумывать.
   - `hashes`: SHA-256 (и, если требуется ГОСТ, Streebog 256/512) для файлов/артефактов; MD5 не использовать как «хеш целостности», но можно хранить как `osv_file_hash` отдельно.
   - `properties`: `vulnscan:evidence`, `vulnscan:confidence`, `vulnscan:resolver`, `vulnscan:module_inf`, `vulnscan:library_class`, `vulnscan:vendor`, `vulnscan:direct`.
5. `dependencies[]` — граф: `ref` → `dependsOn`; для EDK2 — module → library instance → repo.
6. API:
   - `GET /api/projects/<id>/sbom?format=json|xml&snapshot_id=...`;
   - `POST /api/sbom/import` (multipart или JSON);
   - `GET /api/projects/<id>/sbom/validate`.
7. CLI: `--sbom <path>` и `--sbom-format cyclonedx-json|cyclonedx-xml`.
8. Тесты: валидация по JSON Schema CycloneDX 1.6; golden-файл для EDK2-фикстуры; проверка, что ни один компонент не имеет пустой `version` без `unresolved`.

**Критерий приёмки:** для `backend/data/test_analyze_project` генерируется CycloneDX 1.6 JSON, который проходит валидацию, содержит PURL и граф; в нём нет захардкоженных `bluez`/`lrzip`; для компонентов без версии стоит `unresolved`, а не фиктивная версия.

**Не делать:** генерировать SBOM из `str(vuln)` или из демо-данных; помещать в SBOM уязвимости как «компоненты».

### P0-2. Целостность данных, дедупликация и snapshots

**Проблема:** уязвимости хранятся как `str(vuln)`; дедупликация глобальная по `osv_id`; компоненты при повторном скане не обновляются; snapshot — строка ID, читаемая из текущих таблиц; нет уникальных ограничений.

**Что сделать:**

1. Перевести `vulnerabilities.full_data` в `JSONB`; добавить `vuln_key`, `aliases`, `severity`, `fixed_versions`, `source`.
2. Уникальность:
   - `components (project_id, path)` — сейчас в коде, но не в БД;
   - `vulnerabilities (component_id, vuln_key)`;
   - `bdu_vulnerabilities (component_id, bdu_id)`.
3. Upsert компонентов: при повторном скане обновлять `version`, `address`, `tag`, `score`, `purl`, `confidence`, `evidence`, а не пропускать путь.
4. Дедупликация уязвимостей — по паре `(component_id, vuln_key)`, где `vuln_key` — канонический OSV ID или CVE после нормализации aliases. Не по глобальному списку `osv_vuln_ids`.
5. Snapshot: сохранять полный нормализованный payload (`components`, `vulnerabilities`, `bdu`, `graph`, `policy_result`, `tool_version`, `schema_version`) и `content_hash`. Чтение snapshot — только из `payload`, не из текущих таблиц.
6. Исправить `DDBDUVulnerabilities.get_bdu_vulnerabilities_by_component`: `fetch="one"` → `fetch="all"`.
7. Убрать дублирование `update_vulns` в `FSTEC` (метод определён дважды).
8. Миграция: отдельный `backend/migrations/` (или расширение `db_model.py`) + backfill `full_data` из строк; тест на старые данные.

**Критерий приёмки:** два одинаковых скана подряд дают одинаковый `content_hash`; количество уязвимостей не растёт; старый snapshot не меняется после нового скана; `full_data` читается без `ast.literal_eval`.

### P0-3. Confidence, aliases и version ranges

**Проблема:** выбирается максимальный `score` без порога; `0.1` может стать компонентом; OSV ID не нормализуются; БДУ ищется только по точному CVE; нет проверки диапазонов и fix version.

**Что сделать:**

1. Ввести политику матча:
   - `score >= 0.7` — основной порог (настраиваемый);
   - `minimum_file_matches >= 3` и `estimated_diff_files <= 10` — дополнительные условия для `score` 0.7–0.85;
   - `score >= 0.9` — высокий confidence;
   - ниже порога — `unresolved`, не компонент с верностью.
2. Хранить `match_evidence`: `score`, `minimum_file_matches`, `estimated_diff_files`, `query_type`, `commit`, `repo_address`, `resolver`.
3. Нормализовать идентификаторы:
   - `vuln_key`: OSV ID, если есть; иначе CVE; иначе GHSA/BDU.
   - `aliases`: все CVE/GHSA/OSV/BDU из `vuln.aliases` и `vuln.id`.
   - Для БДУ: искать по **всем** CVE-aliases, а не по одному точному `osv_id`.
4. Проверять `affected` ranges OSV:
   - `commit` query — первичный для C/C++;
   - `version` query — резервный, если версия подтверждена;
   - `fixed` версии — сохранять в `fixed_versions` и показывать в отчёте.
5. Для `determineversion` — не считать `score` вероятностью; это эвристика. В UI/отчёте писать «confidence», а не «версия доказана».
6. Тесты: `score=0.1` не принимается; CVE alias `CVE-2023-1234` находит БДУ; два компонента с одним OSV ID получают по одной уязвимости каждый.

**Критерий приёмки:** в SBOM нет компонентов с `score < 0.7` без явного `unresolved`; БДУ-матчинг покрывает aliases; в отчёте есть `fixed_versions` или `unknown`.

### P0-4. Quality gate, SARIF и CLI

**Проблема:** CI-запуск есть, но нет fail/break по severity, baseline-диффа, waiver, SARIF-экспорта. Scheduled-запуск с таймаутом — не quality gate.

**Что сделать:**

1. Политика `.vulnscan/policy.yml`:
   ```yaml
   version: 1
   fail_on:
     severity: ["Critical", "High"]
     kev: true
     epss_min: 0.1
   waivers:
     - id: "CVE-2023-1234"
       component: "openssl"
       reason: "not reachable in this build"
       expires: "2026-12-31"
   baseline:
     enabled: true
   ```
2. CLI:
   - `vulnscan scan --project <name> --policy <file> --sbom <path> --sarif <path>`;
   - exit codes: `0` — pass, `1` — policy fail, `2` — tool error, `3` — invalid policy.
3. Baseline diff: сравнить с предыдущим snapshot; показывать `new`, `fixed`, `existing`, `waived`.
4. SARIF 2.1.0:
   - `ruleId` = `vuln_key`/BDU ID;
   - `level` = severity;
   - `locations` = component path/INF;
   - `properties` = `purl`, `fixed_versions`, `confidence`, `evidence`.
5. CI-интеграция: GitLab job с `allow_failure: false`, артефакт SBOM, SARIF upload, понятный комментарий в MR.
6. Не блокировать сборку на `unresolved`, если политика этого не требует; но `unresolved` должен быть виден как отдельная категория.

**Критерий приёмки:** сборка с Critical/High падает; waiver с истёкшей датой не действует; SARIF проходит валидацию; baseline показывает только новые уязвимости.

### P0-5. EDK2 resolver

**Проблема:** сейчас компонент — директория, а не модуль/библиотека. Для EDK2 это даёт ложные «компоненты» на каждом уровне дерева и не даёт граф.

**Что сделать:**

1. Новый модуль `app/services/edk2/`:
   - `dsc_parser.py` — `[Components]`, `[LibraryClasses]`, `[Pcds*]`;
   - `inf_parser.py` — `[Defines]`, `[LibraryClasses]`, `[Sources]`, `[Packages]`;
   - `asbuilt_parser.py` — `@LIB_INSTANCES` и `@LIBS` из AsBuilt INF;
   - `build_report_parser.py` — `-Y LIBRARY,DEPEX,MODULE` (см. `01_edk2_evidence_model.md`);
   - `git_submodule_parser.py` — `.gitmodules`, `git submodule status`;
   - `edk2_resolver.py` — приоритет evidence и построение графа.
2. Использовать build report EDK2 как основной источник:
   - `LIBRARY` — library class/instance mapping;
   - `DEPEX` — module dependency information;
   - `MODULE` — module summary, INF path, SHA1 hash (для сверки, не для SBOM-хеша);
   - `BUILD` — toolchain/compile flags.
3. AsBuilt INF — вторичный источник, если build report недоступен.
4. DSC/INF/DEC — заявленные зависимости; помечать `declared`, а не `linked`.
5. `.gitmodules` — pinned commit; не заменять версию на tag, если commit есть.
6. Строить граф:
   - `module` (INF) → `library_instance` (INF) → `repo` (git submodule/upstream);
   - `direct` = module из DSC; `transitive` = library instance, подтянутый другой библиотекой.
7. Для EDK2-специфичных компонентов (`MdePkg`, `MdeModulePkg`, `CryptoPkg`, `NetworkPkg`, `SecurityPkg`, `UefiCpuPkg`, `OvmfPkg`) — отдельная метка `edk2-internal`, чтобы не смешивать с сторонними библиотеками.
8. Для `test_analyze_project` использовать 14 submodules из `.gitmodules` как фикстуру.

**Критерий приёмки:** для фикстуры строится граф module → library instance → repo; каждый компонент имеет `evidence_kind`; нет компонента «директория `CryptoPkg/Library/OpensslLib/openssl/crypto`» без связи с `openssl`.

### P0-6. AMI/closed-package evidence

**Проблема:** закрытые пакеты AMI нельзя анализировать по исходникам; хеширование исходников не работает; версия может быть известна только из вендорского манифеста или бинарных метаданных.

**Что сделать:**

1. Добавить `app/adapters/vendor_evidence.py`:
   - импорт CSV/JSON/XML/CSV-подобных манифестов AMI;
   - импорт CycloneDX/SPDX от вендора;
   - сопоставление по имени/версии/PURL/CPE.
2. Добавить `app/adapters/binary_evidence.py`:
   - PE/EFI-артефакты: секции, строки, символы, `.sbom`/uSWID/coSWID;
   - не определять версию по одному строковому совпадению без confidence;
   - SHA-256/Streebog для бинарника.
3. Для закрытых компонентов:
   - `supplier`: AMI / vendor;
   - `provenance`: `vendor_manifest` или `binary_evidence`;
   - `confidence`: ниже, чем для git/EDK2;
   - `version`: только если подтверждена; иначе `unresolved`.
4. В SBOM: `pkg:generic/ami/<name>@<version>` (или `pkg:swid/...`), `supplier`, `properties`.
5. В quality gate: `unresolved` закрытые компоненты — отдельная категория; политика может требовать вендорский SBOM для них.

**Критерий приёмки:** закрытый пакет с вендорским манифестом попадает в SBOM с версией и supplier; без манифеста — как `unresolved`, но не исчезает из отчёта; бинарные evidence не выдаются за доказанную версию.

## 6. P1-изменения (следующий этап)

### 6.1. Граф зависимостей

- Таблицы `component_edges (from_component_id, to_component_id, kind, evidence_id)`.
- `kind`: `declared`, `linked`, `submodule`, `vendor`, `binary`.
- API `GET /api/projects/<id>/graph?snapshot_id=...`.
- UI: граф module → library → repo; фильтр direct/transitive.
- Экспорт в CycloneDX `dependencies[]`.

### 6.2. VEX/reachability

- VEX-артефакт CycloneDX 1.6 `vulnerabilities` с `analysis` (`not_affected`, `affected`, `under_investigation`) и `justification`.
- Для C/C++ reachability — эвристика: build report DEPEX + module/library mapping + наличие символов/функций в бинарнике. Не выдавать за доказательство без тестов.
- Хранить `vex` отдельно от `vulnerabilities`, чтобы не смешивать «уязвимость есть» и «уязвимость применима».

### 6.3. Обогащение уязвимостей

- KEV, EPSS, CWE, CVSS, BDU severity.
- Кэш с TTL и offline-режим.
- Не полагаться только на NVD: с учётом ограничений обогащения NVD (см. `docs/sca/landscape/02_vulnerability_databases.md`) нужен собственный слой нормализации и несколько источников.
- Для БДУ — хранить `bdu_id`, `cve_aliases`, `status`, `severity`, `description`.

### 6.4. Лицензии и SPDX

- `licenses` уже есть; добавить `spdx_id`, `policy`, `allowed/denied`.
- SBOM `licenses[]`; SPDX-экспорт — опционально, если нужен для заказчика.
- Лицензионная политика — отдельный gate, не смешивать с уязвимостями.

### 6.5. Безопасность и эксплуатация

- JWT на все mutation endpoints (`/search_data`, `/save_hashes`, `/trigger_osv_scan`, `/binary`, `/reports`, `/bitbake`).
- CORS allowlist; `JWT_COOKIE_CSRF_PROTECT = True` или явное решение; локальный пароль — не в открытом виде; admin bootstrap — не `admin/admin`.
- `requests` с timeout, retry, `verify=True`; BDU TLS — проверить сертификат, не отключать.
- Секреты — из env/secret store, не из репозитория.
- Rate limit на OSV/BDU; очередь задач.

### 6.6. Производительность

- Использовать `searcher_new.py` (`Hasher.scan`) как O(n) обход: один проход, хеши файлов, агрегирование директорий.
- Кэш хешей по `(path, mtime, size)`; инкрементальный скан.
- Батчинг OSV-запросов, параллелизм с ограничением, очередь (Redis/RQ/Celery).
- Не отправлять в OSV пустые/слишком большие директории; ограничить размер файла и количество файлов.
- Для EDK2 — не хешировать `Build/` и `AutoGen` как исходники; использовать build report.

### 6.7. Воспроизводимость и аудит

- `snapshot.content_hash` = SHA-256 от канонического JSON payload.
- `tool_version`, `schema_version`, `source_commit`, `build_report_hash`, `osv_db_version`, `bdu_version`.
- Audit log: кто, когда, какой snapshot, какая политика, какие waivers.
- Экспорт «доказательного пакета»: SBOM + SARIF + policy result + evidence summary + DOCX.

### 6.8. Offline/air-gapped режим

- Локальный OSV-снимок (или выгрузка OSV в PostgreSQL) и BDU XML.
- Конфиг `VULNSCAN_OFFLINE=1`; при отсутствии локальных данных — `unresolved`, а не тихий пропуск.
- Проверка, что ни один внешний запрос не идёт в offline-режиме.

## 7. P2-изменения (после P0/P1)

- **UI:** SBOM-просмотр, граф, policy result, baseline diff, evidence panel, vendor/unresolved badge.
- **Отчёты:** JSON/CSV/SARIF/CycloneDX/SPDX; DOCX — сохранить, добавить разделы «методика», «confidence», «fix version», «BDU».
- **AI/RAG:** использовать для объяснения и триажа, но с цитированием evidence; не принимать решения о наличии уязвимости.
- **Streebog:** ГОСТ-хеши для SBOM/артефактов; SHA-256 — для совместимости.
- **Compromised constructs / functional borrowing:** третий уровень КАПО — анализ функций/фрагментов; отдельный research-трек, не P0.
- **Notifications:** уведомления о новых Critical/High с привязкой к snapshot и policy.
- **Multi-project dashboard:** сравнение проектов по SBOM/графу, а не только по количеству уязвимостей.

## 8. Карта изменений по файлам

### 8.1. Новые модули

| Путь | Назначение |
|---|---|
| `backend/app/services/evidence/collector.py` | Оркестрация сбора evidence |
| `backend/app/services/evidence/models.py` | Dataclasses/JSON-схемы evidence |
| `backend/app/services/edk2/dsc_parser.py` | Парсинг DSC |
| `backend/app/services/edk2/inf_parser.py` | Парсинг INF/DEC |
| `backend/app/services/edk2/asbuilt_parser.py` | Парсинг AsBuilt INF |
| `backend/app/services/edk2/build_report_parser.py` | Парсинг build report EDK2 |
| `backend/app/services/edk2/git_submodule_parser.py` | `.gitmodules`/submodule status |
| `backend/app/services/edk2/resolver.py` | EDK2 → компоненты и граф |
| `backend/app/services/resolver/component_resolver.py` | Evidence → PURL/CPE/version/confidence |
| `backend/app/services/matching/vuln_resolver.py` | OSV/BDU/aliases/version ranges |
| `backend/app/services/matching/confidence.py` | Порог и confidence policy |
| `backend/app/services/sbom/sbom_service.py` | CycloneDX export/import/validate |
| `backend/app/services/policy/policy_engine.py` | Quality gate, baseline, waivers |
| `backend/app/services/graph/graph_service.py` | Узлы/рёбра, direct/transitive |
| `backend/app/services/snapshots/snapshot_service.py` | Immutable payload и content_hash |
| `backend/app/adapters/vendor_evidence.py` | AMI/вендорские манифесты |
| `backend/app/adapters/binary_evidence.py` | PE/EFI/uSWID/coSWID |
| `backend/app/routes/sbom.py` | API SBOM |
| `backend/app/routes/graph.py` | API графа |
| `backend/app/routes/policy.py` | API policy/baseline/waiver |

### 8.2. Изменяемые файлы

| Путь | Что изменить |
|---|---|
| `backend/app/services/dependencies/sbom_generator.py` | Удалить/заменить; не использовать в пайплайне |
| `backend/app/services/search_data/search_data.py` | Разложить на ingest/snapshot; убрать `str(vuln)`, глобальную дедупликацию |
| `backend/app/services/dependencies/searcher.py` | Порог score, evidence, использовать O(n) scan |
| `backend/app/services/dependencies/searcher_new.py` | Сделать основным; добавить кэш/батчинг |
| `backend/app/services/osv_scanner/osv_scanner.py` | Убрать дублирование retry; использовать `OsvSearcher` |
| `backend/app/services/vulnerabilities/vuln_finder.py` | Нормализация aliases, version ranges, fix version |
| `backend/app/adapters/hasher.py` | MD5 оставить для OSV; добавить SHA-256/Streebog для SBOM |
| `backend/app/adapters/osv_client.py` | Timeout, retry, session, batch; не терять `score` |
| `backend/app/services/fstec/bdu_fstec.py` | Убрать дублирование, `fetch="all"`, aliases, timeout/TLS |
| `backend/app/pg_repository/db_model.py` | Миграции/индексы/JSONB |
| `backend/app/pg_repository/queries/components.py` | Upsert, purl/cpe/evidence |
| `backend/app/pg_repository/queries/vulnerabilities.py` | Upsert по `(component_id, vuln_key)`, JSONB |
| `backend/app/pg_repository/queries/bdu_vulnerabilities.py` | `fetch="all"`, unique, aliases |
| `backend/app/pg_repository/queries/snapshots.py` | Чтение payload, не текущих таблиц |
| `backend/app/routes/search_data.py` | JWT, валидация схемы, идемпотентность |
| `backend/app/routes/save_hashes.py` | JWT, очередь, статус задачи |
| `backend/app/routes/binary.py` | JWT, безопасная выдача файла |
| `backend/app/services/reports/docx_generator.py` | Разделы SBOM/confidence/fix version/BDU |
| `backend/app/services/sarif/sarif_handler.py` | SARIF 2.1.0 экспорт SCA-результатов |

### 8.3. Frontend

| Компонент | Изменение |
|---|---|
| `src/components/Components` | PURL/CPE/confidence/evidence badge, unresolved |
| `src/components/DependencyTrack` | Граф и direct/transitive |
| `src/components/BduFstec` | Aliases, BDU status, severity |
| `src/components/Snapshots` | Immutable payload, baseline diff |
| `src/components/Sarif` | Экспорт SCA-результатов, не только загрузка |
| `src/components/Projects` | SBOM export/import, policy result |

## 9. Дорожная карта

| Этап | Длительность (оценка) | Содержание | Выход |
|---|---:|---|---|
| **0. Инвентаризация и миграция** | 1–2 недели | JSONB, уникальные ключи, upsert, snapshot payload, тесты | P0-2 готов; старые данные не ломаются |
| **1. SBOM и матчинг** | 2–4 недели | P0-1, P0-3; CycloneDX, aliases, score threshold | SBOM проходит валидацию; БДУ по aliases |
| **2. EDK2 и quality gate** | 2–4 недели | P0-5, P0-4; build report/AsBuilt INF, policy, SARIF | Граф EDK2; CI fail/break |
| **3. AMI и closed packages** | 2–3 недели | P0-6; vendor manifest, binary evidence | Закрытые пакеты в SBOM/unresolved |
| **4. P1-усиление** | 4–8 недель | Граф, VEX, KEV/EPSS, безопасность, производительность, offline | Production-ready SCA-процесс |

Оценки — инженерные, не календарные; зависят от доступности EDK2 build report, AMI-манифестов и тестовых фикстур.

## 10. Критерии приёмки и метрики

### 10.1. Функциональные

- CycloneDX 1.6 JSON/XML проходит валидацию; каждый компонент имеет `purl` или явный `unresolved`.
- Граф EDK2: module → library instance → repo; для `test_analyze_project` нет «директорий-компонентов» без связи.
- БДУ-матчинг по aliases; `fixed_versions` заполняется или явно `unknown`.
- Quality gate: Critical/High fail; waiver с истёкшей датой не действует; SARIF 2.1.0 валиден.
- Snapshot: два одинаковых скана → одинаковый `content_hash`; старый snapshot immutable.
- AMI: вендорский манифест → SBOM; без манифеста → `unresolved`, не пропуск.

### 10.2. Качество

- FP/FN на golden-корпусе: измерить до/после; ориентир — FP/FN ≤ 50% (как в ГОСТ Р 71207-2024 для SAST, но здесь как ориентир, а не формальное требование).
- Precision/recall по компонентам: не менее 0.8 на корпусе EDK2/AMI, если есть разметка.
- Время скана: O(n) по файлам; для фикстуры EDK2 — не хуже текущего, лучше при кэше.
- Воспроизводимость: 100% одинаковых snapshot hash на одинаковом входе.

### 10.3. Безопасность

- Ни один mutation endpoint не доступен без JWT.
- Нет `verify=False` в production-пути; все внешние запросы с timeout.
- CORS allowlist; секреты не в репозитории; admin bootstrap не `admin/admin`.
- SARIF/SBOM не содержат секретов и паролей.

### 10.4. Тесты

- Unit: парсеры DSC/INF/AsBuilt/build report; нормализация aliases; confidence policy.
- Integration: EDK2-фикстура → SBOM → policy → SARIF.
- Golden: CycloneDX JSON, SARIF, DOCX.
- Regression: старый snapshot после нового скана; BDU aliases; дедупликация.
- Fuzz: парсеры XML/JSON (BDU, CycloneDX, vendor manifest) — `defusedxml` уже есть.

## 11. Риски и компромиссы

| Риск | Вероятность | Влияние | Митигация |
|---|---|---|---|
| OSV `determineversion` экспериментальный и покрывает не все C/C++ | Высокая | Ложные/пропущенные компоненты | Порог score, `unresolved`, commit query, несколько evidence |
| EDK2 build report требует сборки и специфических флагов | Средняя | Нет графа без сборки | AsBuilt INF/DSC как fallback; явно помечать `declared` |
| AMI не предоставляет SBOM/манифест | Средняя | Закрытые пакеты не идентифицируются | Binary evidence + `unresolved`; запрос вендорского манифеста |
| CycloneDX 1.6/1.7 и PURL для EDK2 | Средняя | Ошибки схемы | Валидация, golden-тесты, 1.6 default |
| Quality gate блокирует сборку из-за ложных срабатываний | Средняя | Простой CI | Baseline, waivers, `unresolved` отдельно, порог confidence |
| Миграция JSONB ломает старые данные | Средняя | Потеря истории | Backfill, тест на старых snapshot, feature flag |
| Offline-режим требует локальных баз | Высокая | Невозможность работы в закрытом контуре | OSV/BDU/NVD/KEV/EPSS кэш, `VULNSCAN_OFFLINE` |
| Производительность EDK2-дерева | Высокая | Долгий скан | O(n) scan, кэш, build report вместо хеширования Build/ |

## 12. Открытые вопросы (нужны решения)

1. **EDK2 build report:** какой набор `-Y` опций и версия EDK2 поддерживаются? Есть ли build report в типичном CI-пайплайне AMI/EDK2?
2. **AMI:** какие артефакты вендор реально предоставляет — SBOM, CSV, SWID, подписанные манифесты? Есть ли доступ к ним в закрытом контуре?
3. **CycloneDX:** 1.6 или 1.7? Нужен ли Ext-формат под ФСТЭК (как у CodeScoring)?
4. **PURL для EDK2:** использовать `pkg:git/...` для submodules и `pkg:generic/...` для in-tree модулей? Нужен ли `pkg:swid` для AMI?
5. **Policy:** какие пороги fail (Critical/High, KEV, EPSS)? Кто утверждает waivers и на какой срок?
6. **Offline:** требуется ли полный offline-режим; какие источники должны быть локальными?
7. **Хеши:** SHA-256 достаточно или нужен Streebog 256/512 для ГОСТ-артефактов?
8. **SPDX:** нужен ли SPDX-экспорт в дополнение к CycloneDX?
9. **Уровень 3 КАПО:** нужен ли анализ функций/фрагментов (functional borrowing) в этом проекте, или это отдельный research-трек?

## 13. Ссылки и провенанс

- `docs/sca/compliance/01_requirement_matrix.md` — матрица требований.
- `docs/sca/compliance/02_gaps_and_risks.md` — приоритизированные пробелы.
- `docs/sca/requirements/01_gost_56939_2024.md` — ГОСТ Р 56939-2024.
- `docs/sca/requirements/02_kapo_draft.md` — проект ГОСТ КАПО, раздел 9 и Приложение А.
- `docs/sca/requirements/03_fstec_methodology_2026.md` — методика ФСТЭК; не источник CycloneDX.
- `docs/sca/landscape/01_sca_approaches.md` — подходы к SCA для C/C++.
- `docs/sca/landscape/02_vulnerability_databases.md` — OSV/NVD/KEV/EPSS/БДУ.
- `docs/sca/landscape/04_russian_market.md` — CodeScoring/AppSec.Track, ФСТЭК-CycloneDX.
- EDK2 Build Specification, разделы 13.1 и 13.8: https://github.com/tianocore-docs/edk2-BuildSpecification
- EDK2 Build Specification, раздел 8 (DSC/INF): https://github.com/tianocore-docs/edk2-BuildSpecification
- CycloneDX 1.6: https://cyclonedx.org/specification/overview/
- Package URL: https://www.packageurl.org/docs/purl/introduction
- SBOM4EDK2 / VEX4EDK2: https://github.com/MatchPoint/SBOM4EDK2, https://github.com/MatchPoint/VEX4EDK2
- OSV API: https://google.github.io/osv.dev/
- BDU ФСТЭК: https://bdu.fstec.ru/

## 14. Итог

VulnScanC не нужно становиться «ещё одним универсальным SCA». Ему нужно стать **доказательным SCA для C/C++ прошивочных проектов**: собирать evidence из EDK2 build report/AsBuilt INF/git submodules/вендорских манифестов, строить нормализованный граф, выдавать CycloneDX/SARIF и применять политику. Это сохраняет нишу, усиливает её и делает результаты пригодными для ГОСТ/ФСТЭК-аудита.

Ближайший практический шаг — **P0-2 + P0-1**: миграция данных и рабочий CycloneDX. Без этого остальные улучшения будут строиться на непроверенных данных и не дадут воспроизводимого артефакта.
