# План приёмочных тестов для SCA-изменений VulnScanC

**Дата:** 2026-11-03  
**Статус:** проект тестового плана для P0/P1. Не является реализацией.  
**Основание:** `docs/sca/recommendations/00_report.md`, `docs/sca/recommendations/01_edk2_evidence_model.md`, `docs/sca/recommendations/02_data_model_and_quality_gate.md`.

## 1. Стратегия

Тесты должны проверять не «красивый вывод», а **доказуемость SCA-результата**:

1. каждый компонент имеет источник версии/идентичности;
2. каждая уязвимость привязана к компоненту, а не к глобальному списку;
3. каждый snapshot воспроизводим;
4. quality gate объясняет, почему сборка прошла или упала;
5. SBOM/SARIF валидны по схемам.

Тестовый набор делится на:

- **unit** — парсеры, нормализация, confidence, дедупликация;
- **integration** — EDK2-фикстура → SBOM → policy → SARIF;
- **golden** — эталонные CycloneDX/SARIF/DOCX;
- **regression** — старые данные, старые snapshots, BDU aliases;
- **negative** — отсутствие build report, неинициализированный submodule, битые JSON/XML;
- **security** — JWT, CORS, timeout, TLS;
- **performance** — O(n) скан, время на фикстуре.

## 2. Фикстуры

### 2.1. EDK2

`backend/data/test_analyze_project`:

- `.gitmodules` — 14 submodule-записей;
- `CryptoPkg/Library/OpensslLib/OpensslLib.inf`, `OpensslLibCrypto.inf`, `TlsLib`, `IntrinsicLib`;
- `CryptoPkg/CryptRuntimeDxe/CryptRuntimeDxe.inf`;
- `BaseTools/Source/C/*` — host tools;
- `CryptoPkg/Library/OpensslLib/openssl` — vendored OpenSSL;
- `BaseTools/Source/C/BrotliCompress/brotli` — vendored brotli (host tool).

### 2.2. Build report/AsBuilt INF

Если в фикстуре нет build report, создать минимальный синтетический:

```ini
[LibraryClasses]
  ## @ LIB_INSTANCES
  # MdePkg/Library/BaseDebugLibSerialPort/BaseDebugLibSerialPort.inf
  # CryptoPkg/Library/OpensslLib/OpensslLib.inf
```

Build report — синтетический текстовый отчёт с `LIBRARY` и `MODULE` секциями (или использовать реальный build report из EDK2 CI, если доступен).

### 2.3. AMI/vendor

- Минимальный JSON/CSV манифест: `name`, `version`, `supplier`, `purl`/`cpe`.
- Бинарный фикстур: PE/EFI с секцией `.sbom` или строками версии; не выдавать версию без подтверждения.
- Negative: закрытый пакет без манифеста → `unresolved`.

### 2.4. OSV/BDU

- OSV: `score=0.1` (должен быть `unresolved`), `score=0.95` (accepted), `score=0.75` с `minimum_file_matches=2` (review/unresolved).
- BDU XML: запись с `CVE-2023-1234`, запись с несколькими CVE, запись без `identifiers` (AttributeError).
- BDU: несколько уязвимостей у одного компонента → `fetch="all"` возвращает все.

### 2.5. CycloneDX/SARIF

- CycloneDX 1.6 JSON Schema — валидация.
- SARIF 2.1.0 — валидация; проверить `ruleId`, `level`, `locations`, `suppressions`.

## 3. Unit-тесты

| ID | Что проверяется | Ожидание |
|---|---|---|
| U-01 | `parse_dsc` | `[Components]`, `[LibraryClasses]`, `[Pcds]` извлекаются |
| U-02 | `parse_inf` | `[Defines]`, `[LibraryClasses]`, `[Sources]` извлекаются |
| U-03 | `parse_asbuilt` | `## @ LIB_INSTANCES` → список library instances |
| U-04 | `parse_build_report` | `LIBRARY` mapping module → library instance |
| U-05 | `parse_gitmodules` | URL и path; `git submodule status` → commit |
| U-06 | `normalize_vuln` | `vuln_key`, aliases, CVE list |
| U-07 | `confidence` | score 0.1 → unresolved; 0.95 → accepted |
| U-08 | `dedup` | два компонента с одним OSV ID → две записи, не одна |
| U-09 | `bdu aliases` | CVE alias находит BDU; несколько CVE → все |
| U-10 | `snapshot hash` | одинаковый вход → одинаковый hash; разные `collected_at` → тот же hash |
| U-11 | `cyclonedx validate` | обязательные поля и PURL |
| U-12 | `sarif validate` | ruleId/level/locations |
| U-13 | `binary evidence` | строки версии не становятся версией без confidence |
| U-14 | `vendor manifest` | name/version/supplier/PURL |
| U-15 | `migration full_data` | Python repr → JSONB; `ast.literal_eval` fallback |

## 4. Integration-тесты

### 4.1. EDK2 → SBOM

1. Запустить резолвер на `test_analyze_project`.
2. Проверить:
   - компонент `openssl` с PURL `pkg:git/...` и версией/commit;
   - `CryptoPkg/Library/OpensslLib/OpensslLib.inf` — library instance, не отдельный компонент;
   - `BaseTools/Source/C/*` — `host_tool`, не в firmware SBOM;
   - граф `module → library_instance → repo`;
   - `declared` и `linked` различаются.
3. Экспортировать CycloneDX JSON.
4. Валидировать схему.
5. Проверить, что нет захардкоженных `bluez`/`lrzip`.

### 4.2. EDK2 → policy → SARIF

1. Взять snapshot EDK2.
2. Применить policy с `fail_on: Critical/High`.
3. Проверить exit code 1, если есть Critical/High.
4. Проверить SARIF: `ruleId`, `level`, `locations` (INF/path), `properties` (PURL, fixed_versions).
5. Проверить baseline: новый Critical → fail; существующий → pass.

### 4.3. BDU → SBOM

1. OSV-уязвимость с CVE-aliases.
2. BDU XML с несколькими CVE.
3. Проверить, что BDU-записи привязаны к компоненту и не дублируются.
4. Проверить `fetch="all"` (не терять вторую уязвимость).

### 4.4. AMI → SBOM

1. Вендорский манифест → компонент с версией/supplier/PURL.
2. Без манифеста → `unresolved`, не пропуск.
3. Бинарный фикстур → `binary` evidence, confidence ниже.
4. Проверить, что `unresolved` виден в policy result.

### 4.5. Snapshot → diff

1. Скан A → snapshot A.
2. Скан B с новой уязвимостью → snapshot B.
3. Проверить: snapshot A не изменился; diff показывает `new`; `content_hash` A ≠ B.
4. Повторить скан A → snapshot A2; `content_hash` A == A2.

## 5. Golden-тесты

| Артефакт | Эталон | Проверка |
|---|---|---|
| CycloneDX JSON | `tests/golden/edk2_sbom.json` | схема 1.6, PURL, граф, нет demo-данных |
| CycloneDX XML | `tests/golden/edk2_sbom.xml` | схема 1.6 |
| SARIF | `tests/golden/edk2.sarif` | 2.1.0, ruleId/level/locations |
| DOCX | `tests/golden/report.docx` | разделы SBOM/confidence/fix version/BDU |
| Policy result | `tests/golden/policy_result.json` | pass/fail, new/fixed/waived |

Golden-файлы обновлять только при осознанном изменении формата; иначе тест не защищает от регрессии.

## 6. Regression-тесты

1. **Старый snapshot:** `components` — строка ID; после миграции читается из `payload`; старый snapshot не меняется.
2. **Старый `full_data`:** Python repr → JSONB; API не падает.
3. **BDU без `identifiers`:** не падает; пропускается.
4. **BDU с несколькими CVE:** все aliases сохранены.
5. **Компонент с `score=0.1`:** `unresolved`, не `accepted`.
6. **Повторный скан:** компонент обновляется, уязвимости не дублируются.
7. **Два компонента с одним OSV ID:** обе записи сохранены.
8. **Неинициализированный submodule:** `unresolved`, не tag.
9. **Binary module без AsBuilt INF:** build report/binary evidence, не падение.
10. **BaseTools host tools:** не попадают в firmware SBOM.

## 7. Negative-тесты

| ID | Вход | Ожидание |
|---|---|---|
| N-01 | build report отсутствует | AsBuilt/DSC fallback; `declared` |
| N-02 | AsBuilt INF отсутствует | DSC fallback; `declared` |
| N-03 | `.gitmodules` без submodule status | `unresolved` |
| N-04 | битый BDU XML | понятная ошибка, не 500 без контекста |
| N-05 | битый CycloneDX import | список ValidationError |
| N-06 | `score=0.1` | `unresolved` |
| N-07 | binary evidence с одной строкой версии | не `accepted` без confidence |
| N-08 | policy с истёкшим waiver | waiver не действует |
| N-09 | policy без `fail_on` | invalid policy, exit 3 |
| N-10 | OSV timeout | retry, затем понятная ошибка |

## 8. Security-тесты

1. `/search_data`, `/save_hashes`, `/trigger_osv_scan`, `/binary`, `/reports`, `/bitbake` — без JWT → 401/403.
2. CORS: запрос с неразрешённым Origin → нет `Access-Control-Allow-Origin`.
3. `requests` — timeout; `verify=False` отсутствует в production-пути.
4. BDU TLS: сертификат проверяется; не отключать.
5. JSON-схема на входе: неизвестные поля → 400 или игнор, не 500.
6. Загрузка файла: размер/тип ограничены; path traversal не проходит.
7. Секреты: нет в репозитории/логах; admin bootstrap не `admin/admin`.

## 9. Performance-тесты

1. **O(n) скан:** `Hasher.scan` — один проход; время линейно от числа файлов.
2. **Кэш:** повторный скан того же дерева — меньше времени; хеши по `(path, mtime, size)`.
3. **EDK2-фикстура:** время скана не хуже текущего; с build report — без хеширования `Build/`.
4. **OSV batch:** число запросов меньше, чем число директорий; retry не дублируется.
5. **Память:** нет загрузки всего дерева в память; файлы читаются чанками.

## 10. Метрики качества

| Метрика | Цель | Как измерять |
|---|---|---|
| FP/FN на golden-корпусе | ≤ 50% (ориентир ГОСТ Р 71207-2024) | ручная разметка EDK2/AMI |
| Precision компонентов | ≥ 0.8 | сравнение с эталоном |
| Recall компонентов | ≥ 0.8 | сравнение с эталоном |
| Воспроизводимость snapshot | 100% | одинаковый `content_hash` |
| Время скана EDK2 | не хуже текущего | benchmark |
| SBOM valid | 100% | JSON Schema |
| SARIF valid | 100% | SARIF 2.1.0 |
| BDU aliases coverage | 100% CVE-aliases | тест-набор |
| Unresolved rate | измерить, не скрывать | отчёт |

Метрики — не «красивые цифры», а способ понять, где резолвер ошибается. Если unresolved rate высокий, это не обязательно плохо: лучше `unresolved`, чем фиктивная версия.

## 11. CI-пример (GitLab)

```yaml
vulnscan:
  stage: test
  script:
    - vulnscan scan --project "$CI_PROJECT_NAME" --policy .vulnscan/policy.yml \
        --sbom artifacts/sbom.cdx.json --sarif artifacts/vulnscan.sarif
  artifacts:
    paths:
      - artifacts/sbom.cdx.json
      - artifacts/vulnscan.sarif
    expire_in: 30 days
  allow_failure: false
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
```

Exit code 1 должен валить job; exit code 2 — отдельная ошибка инструмента, не «политика». Это важно, чтобы CI не путал «уязвимость» и «инструмент сломался».

## 12. Чек-лист приёмки

- [ ] CycloneDX 1.6 JSON/XML проходит валидацию.
- [ ] Каждый компонент имеет PURL или явный `unresolved`.
- [ ] EDK2-граф module → library instance → repo.
- [ ] BaseTools host tools не в firmware SBOM.
- [ ] OpenSSL не дублируется.
- [ ] BDU aliases и `fetch="all"`.
- [ ] `score < 0.7` → unresolved.
- [ ] Snapshot immutable; `content_hash` воспроизводим.
- [ ] Quality gate fail/break, baseline, waiver expiry.
- [ ] SARIF 2.1.0 валиден.
- [ ] AMI vendor manifest/unresolved.
- [ ] JWT/CORS/timeout/TLS.
- [ ] O(n) скан и кэш.
- [ ] Golden/regression/negative тесты проходят.
- [ ] Метрики FP/FN/precision/recall измерены.

## 13. Открытые вопросы

1. Есть ли доступ к реальному EDK2 build report в CI AMI/EDK2?
2. Есть ли golden-корпус с ручной разметкой EDK2/AMI?
3. Какой порог FP/FN считать приемлемым для проекта?
4. Нужен ли отдельный тестовый стенд для offline-режима?
5. Кто владеет golden-файлами и как обновлять их без потери регрессий?

## 14. Ссылки

- `docs/sca/compliance/01_requirement_matrix.md` — требования и статусы.
- `docs/sca/compliance/02_gaps_and_risks.md` — пробелы.
- `docs/sca/requirements/04_adjacent_gosts_71206_71207.md` — FP/FN ориентир.
- CycloneDX: https://cyclonedx.org/specification/overview/
- SARIF 2.1.0: https://docs.oasis-open.org/sarif/sarif/v2.1.0/sarif-v2.1.0.html
- EDK2 Build Specification: https://github.com/tianocore-docs/edk2-BuildSpecification
- OSV API: https://google.github.io/osv.dev/
