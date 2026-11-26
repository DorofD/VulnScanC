# Модель данных, дедупликация, матчинг и quality gate

**Дата:** 2026-11-03  
**Статус:** проект изменений P0-2/P0-3/P0-4. Не является реализацией.  
**Основание:** `docs/sca/recommendations/00_report.md`, аудит `backend/app/services/search_data/search_data.py`, `backend/app/pg_repository/db_model.py`, `backend/app/services/fstec/bdu_fstec.py`.

## 1. Проблема в текущей модели

Сейчас SCA-данные в VulnScanC имеют четыре дефекта, которые ломают доказательность:

1. **Уязвимость хранится как `str(vuln)`.** Это Python repr, а не JSON. Чтение через `ast.literal_eval` — хрупкий обход, который не переживёт изменения схемы OSV.
2. **Дедупликация глобальная по `osv_id`.** `search_data.py` собирает `osv_vuln_ids` из уже существующих уязвимостей и проверяет `vuln['id'] not in osv_vuln_ids`. Если один и тот же OSV-ID относится к двум компонентам, второй компонент не получит уязвимость. Это не дедупликация, а потеря данных.
3. **Компоненты при повторном скане не обновляются.** Если путь уже есть, новые `version/address/tag/score` не сохраняются. SBOM будет содержать старую версию.
4. **Snapshot — строка ID, читаемая из текущих таблиц.** Старый отчёт меняется после нового скана; snapshot не immutable.

Эти дефекты нельзя исправить «косметикой»: нужна миграция и разделение слоёв.

## 2. Целевая схема

### 2.1. `components`

```sql
ALTER TABLE components ADD COLUMN IF NOT EXISTS purl TEXT;
ALTER TABLE components ADD COLUMN IF NOT EXISTS cpe TEXT;
ALTER TABLE components ADD COLUMN IF NOT EXISTS supplier JSONB;
ALTER TABLE components ADD COLUMN IF NOT EXISTS confidence DOUBLE PRECISION;
ALTER TABLE components ADD COLUMN IF NOT EXISTS evidence JSONB;
ALTER TABLE components ADD COLUMN IF NOT EXISTS direct BOOLEAN DEFAULT TRUE;
ALTER TABLE components ADD COLUMN IF NOT EXISTS component_key TEXT;
ALTER TABLE components ADD COLUMN IF NOT EXISTS status TEXT DEFAULT 'none';

CREATE UNIQUE INDEX IF NOT EXISTS components_project_path_uniq
  ON components (project_id, path);

CREATE UNIQUE INDEX IF NOT EXISTS components_project_key_uniq
  ON components (project_id, component_key)
  WHERE component_key IS NOT NULL;
```

`component_key` — нормализованный ключ: `purl` или `module:<inf-path>` для EDK2 internal. `path` остаётся для совместимости, но не должен быть единственным идентификатором.

### 2.2. `vulnerabilities`

```sql
ALTER TABLE vulnerabilities ADD COLUMN IF NOT EXISTS vuln_key TEXT;
ALTER TABLE vulnerabilities ADD COLUMN IF NOT EXISTS aliases JSONB DEFAULT '[]'::jsonb;
ALTER TABLE vulnerabilities ADD COLUMN IF NOT EXISTS severity JSONB;
ALTER TABLE vulnerabilities ADD COLUMN IF NOT EXISTS fixed_versions JSONB DEFAULT '[]'::jsonb;
ALTER TABLE vulnerabilities ADD COLUMN IF NOT EXISTS source TEXT;
ALTER TABLE vulnerabilities ADD COLUMN IF NOT EXISTS match_evidence JSONB;
ALTER TABLE vulnerabilities ALTER COLUMN full_data TYPE JSONB USING NULL;

CREATE UNIQUE INDEX IF NOT EXISTS vulnerabilities_component_key_uniq
  ON vulnerabilities (component_id, vuln_key);
```

`full_data` нужно заполнить из старого текста. **Нельзя** делать `USING full_data::jsonb`: `str(dict)` даёт Python repr с одинарными кавычками, а не JSON. Миграция должна быть в Python:

```python
import ast, json
raw = row['full_data']
parsed = ast.literal_eval(raw) if isinstance(raw, str) else raw
json_value = json.dumps(parsed, ensure_ascii=False, sort_keys=True)
```

### 2.3. `bdu_vulnerabilities`

```sql
ALTER TABLE bdu_vulnerabilities ADD COLUMN IF NOT EXISTS aliases JSONB DEFAULT '[]'::jsonb;
ALTER TABLE bdu_vulnerabilities ADD COLUMN IF NOT EXISTS fixed_versions JSONB DEFAULT '[]'::jsonb;
CREATE UNIQUE INDEX IF NOT EXISTS bdu_component_bdu_uniq
  ON bdu_vulnerabilities (component_id, bdu_id);
```

Исправить `DDBDUVulnerabilities.get_bdu_vulnerabilities_by_component`: сейчас `fetch="one"`, но метод должен возвращать список (`fetch="all"`). Иначе `get_component_bdu_vulns` теряет все БДУ-уязвимости, кроме первой.

### 2.4. `snapshots`

```sql
ALTER TABLE snapshots ADD COLUMN IF NOT EXISTS schema_version TEXT;
ALTER TABLE snapshots ADD COLUMN IF NOT EXISTS content_hash TEXT;
ALTER TABLE snapshots ADD COLUMN IF NOT EXISTS payload JSONB;
ALTER TABLE snapshots ADD COLUMN IF NOT EXISTS tool_version TEXT;
ALTER TABLE snapshots ADD COLUMN IF NOT EXISTS source_commit TEXT;
ALTER TABLE snapshots ADD COLUMN IF NOT EXISTS build_report_hash TEXT;
```

`payload` — полный нормализованный снимок:

```json
{
  "schema_version": "1.0",
  "tool_version": "vulnscan-c/0.5.0",
  "source_commit": "abc123",
  "components": [...],
  "vulnerabilities": [...],
  "bdu_vulnerabilities": [...],
  "graph": {"nodes": [], "edges": []},
  "policy_result": {...},
  "metadata": {"osv_db_version": "...", "bdu_version": "..."}
}
```

`content_hash` — SHA-256 от канонического JSON (сортировка ключей, стабильная сортировка компонентов). В hash **не включать** `collected_at`/`scan_time`, иначе одинаковый вход даст разный hash. Время скана хранить отдельно в `datetime`.

### 2.5. `component_edges`

```sql
CREATE TABLE IF NOT EXISTS component_edges (
  id BIGSERIAL PRIMARY KEY,
  snapshot_id BIGINT NOT NULL REFERENCES snapshots(id) ON DELETE CASCADE,
  from_component_id BIGINT NOT NULL REFERENCES components(id) ON DELETE CASCADE,
  to_component_id BIGINT NOT NULL REFERENCES components(id) ON DELETE CASCADE,
  kind TEXT NOT NULL, -- declared | linked | submodule | vendor | binary
  evidence JSONB,
  UNIQUE (snapshot_id, from_component_id, to_component_id, kind)
);
```

Граф должен быть частью snapshot, а не «живой» таблицей, иначе старый snapshot нельзя воспроизвести.

## 3. Алгоритм дедупликации

### 3.1. Компоненты

1. Нормализовать `component_key`: `purl` (без qualifiers, если они не влияют на идентичность) или `module:<inf-path>`.
2. Upsert по `(project_id, component_key)`; если `component_key` нет — по `(project_id, path)`.
3. При повторном скане обновлять `version`, `address`, `tag`, `score`, `purl`, `confidence`, `evidence`, `direct`.
4. Не удалять компонент, если он не найден в новом скане; помечать `status: missing` или `stale`, чтобы snapshot мог показать исчезновение.

### 3.2. Уязвимости

```python
def normalize_vuln(vuln: dict) -> tuple[str, list[str]]:
    aliases = set(vuln.get("aliases") or [])
    aliases.add(vuln.get("id", ""))
    aliases = {a for a in aliases if a}
    cves = sorted(a for a in aliases if a.startswith("CVE-"))
    key = vuln.get("id") or (cves[0] if cves else "UNKNOWN")
    return key, sorted(aliases)
```

1. `vuln_key` — OSV ID, если есть; иначе первый CVE; иначе GHSA/BDU.
2. Upsert по `(component_id, vuln_key)`.
3. Не использовать глобальный `osv_vuln_ids`; список должен быть локальным для компонента.
4. При обновлении уязвимости сохранять `aliases`, `severity`, `fixed_versions`, `match_evidence`.

### 3.3. БДУ

1. Для каждой OSV-уязвимости собрать все CVE-aliases.
2. Для каждого CVE искать BDU-записи по `identifiers/identifier[@type='CVE']`.
3. Дедуплицировать по `(component_id, bdu_id)`.
4. Хранить `cve_id` как основной CVE, но `aliases` — все CVE, которые сматчились.
5. Если BDU-запись ссылается на несколько CVE, создать связь для каждого CVE, но не дублировать `bdu_id` для компонента.

## 4. Матчинг и confidence

### 4.1. Порог

Текущий `search_match` выбирает максимум `score` без порога. Это принимает `score=0.1` как компонент. Нужна политика:

| Условие | Решение |
|---|---|
| `score >= 0.9` | `accepted`, high confidence |
| `0.7 <= score < 0.9` и `minimum_file_matches >= 3` и `estimated_diff_files <= 10` | `accepted`, medium confidence |
| `0.7 <= score < 0.9` без условий | `review`, не включать в SBOM как доказанный компонент |
| `score < 0.7` | `unresolved`, не компонент с версией |

Порог должен быть конфигурируемым (`MATCH_MIN_SCORE`, `MATCH_MIN_FILES`, `MATCH_MAX_DIFF`), потому что разные проекты имеют разный размер и структуру.

### 4.2. Evidence матча

Для каждого матча хранить:

```json
{
  "query_type": "commit",
  "commit": "e94fc26...",
  "repo_address": "https://github.com/openssl/openssl",
  "score": 0.95,
  "minimum_file_matches": 508,
  "estimated_diff_files": 9,
  "resolver": "osv_determineversion",
  "osv_query_id": "..."
}
```

Это позволяет объяснить, почему компонент принят, и отличить `commit`-матч от `version`-матча.

### 4.3. Version ranges и fix version

1. Для `commit` query OSV возвращает `affected` ranges; проверить, что commit попадает в диапазон.
2. Для `version` query — проверить semver/range; не сравнивать строки.
3. `fixed_versions` — из `affected.ranges[].events[].fixed`; если нет — `unknown`.
4. В отчёте: `vulnerable: true/false`, `fixed_versions`, `recommended_action`.
5. Не выдавать «версия уязвима» только по `score`; нужна проверка диапазона.

### 4.4. CVSS

`calculate_severities()` уже поддерживает CVSS3/CVSS4. Нормализовать в `severity`:

```json
{
  "cvss": {"version": "3.1", "vector": "...", "base": 9.8},
  "calculated": {"base_severity": "CRITICAL", "temporal_severity": "CRITICAL"},
  "bdu": {"severity": "Критический"}
}
```

Не смешивать BDU severity и CVSS в одном поле; хранить оба.

## 5. Quality gate

### 5.1. Политика

```yaml
version: 1
fail_on:
  severity: ["Critical", "High"]
  kev: true
  epss_min: 0.1
  unresolved: false
waivers:
  - id: "CVE-2023-1234"
    component: "openssl"
    reason: "not reachable in this build"
    expires: "2026-12-31"
    approver: "security-team"
baseline:
  enabled: true
  include_fixed: false
```

### 5.2. Exit codes

| Code | Значение |
|---:|---|
| 0 | pass |
| 1 | policy fail (Critical/High/KEV/EPSS) |
| 2 | tool error (OSV/BDU/parse) |
| 3 | invalid policy/config |
| 4 | unresolved components required by policy |

### 5.3. Baseline diff

Сравнить текущий snapshot с предыдущим:

- `new` — уязвимость появилась;
- `fixed` — уязвимость исчезла;
- `existing` — была и осталась;
- `waived` — покрыта waiver;
- `unresolved` — компонент без версии.

Quality gate должен блокировать **new** Critical/High, а не все существующие. Иначе первый скан большого проекта всегда падает.

### 5.4. Waiver

- Хранить `id`, `component`, `reason`, `expires`, `approver`, `created_at`.
- Проверять expiry; истёкший waiver не действует.
- Waiver не должен скрывать `unresolved`; он должен явно ссылаться на уязвимость/компонент.
- Аудит: кто утвердил, когда, на какой snapshot.

## 6. SARIF 2.1.0

SARIF — машинный формат для CI/code scanning. Маппинг:

| SARIF поле | Значение |
|---|---|
| `runs[].tool.driver.name` | `VulnScanC` |
| `runs[].results[].ruleId` | `vuln_key` или `BDU-...` |
| `runs[].results[].level` | `error` для Critical/High, `warning` для Medium, `note` для Low |
| `runs[].results[].message` | name + fixed version + BDU ID |
| `runs[].results[].locations[]` | `components.path` или `module_inf` |
| `runs[].results[].properties` | `purl`, `confidence`, `fixed_versions`, `evidence_kind` |
| `runs[].results[].suppressions[]` | waiver с `kind: inSource`, `status: accepted` |

SARIF должен генерироваться из snapshot, а не из текущих таблиц. Это важно для воспроизводимости.

## 7. API-контракты

### 7.1. SBOM

- `GET /api/projects/<id>/sbom?format=json|xml&snapshot_id=<id>` — экспорт.
- `POST /api/sbom/import` — импорт CycloneDX/SPDX; возвращает нормализованные компоненты и ошибки.
- `POST /api/sbom/validate` — валидация по схеме.
- `GET /api/projects/<id>/sbom/export?format=cyclonedx-json` — CLI/CI.

### 7.2. Граф

- `GET /api/projects/<id>/graph?snapshot_id=<id>` — nodes/edges.
- `GET /api/projects/<id>/graph?direct=true` — только прямые.

### 7.3. Политика

- `POST /api/projects/<id>/policy/evaluate` — body: `snapshot_id`, `policy`; возвращает `pass/fail`, `new`, `fixed`, `waived`.
- `GET /api/projects/<id>/policy/result?snapshot_id=<id>`.
- `POST /api/waivers` / `DELETE /api/waivers/<id>` — с JWT и аудитом.

### 7.4. Безопасность API

- Все mutation endpoints — JWT.
- CORS allowlist.
- Валидация JSON-схемы на входе (`search_data`, `save_hashes`, `sbom/import`).
- Ограничение размера загружаемого файла.
- Таймауты на внешние запросы.

## 8. Миграция и rollout

### 8.1. Этапы

1. **Additive migration.** Добавить колонки/индексы, не удаляя старые.
2. **Backfill.** В Python-скрипте распарсить `full_data` и заполнить JSONB; для старых строк без JSON — `{"legacy_repr": "..."}`.
3. **Dual-write.** Новый код пишет и старое `full_data`, и новое `full_data_json` (или сразу JSONB с временным сохранением текста).
4. **Switch reads.** Читать JSONB; старый `ast.literal_eval` — только fallback.
5. **Cleanup.** После проверки удалить/переименовать старые поля.

### 8.2. Тесты миграции

- Старый snapshot с `components` как строка ID → после миграции читается из `payload`.
- `full_data` с Python repr → JSONB; API не падает.
- Два одинаковых скана → одинаковый `content_hash`.
- BDU с несколькими CVE → все aliases сохранены.
- Компонент с `score=0.1` → `unresolved`, не `accepted`.

## 9. Критерии приёмки

- `full_data` — JSONB; чтение без `ast.literal_eval`.
- Уникальные индексы `components(project_id, path)`, `vulnerabilities(component_id, vuln_key)`, `bdu(component_id, bdu_id)`.
- Повторный скан обновляет компонент, не дублирует уязвимости.
- Snapshot immutable: старый snapshot не меняется после нового скана.
- `content_hash` одинаков для одинакового входа.
- `score < 0.7` → `unresolved`.
- BDU матчится по aliases.
- Quality gate: Critical/High fail; waiver expiry; SARIF 2.1.0 valid.
- Baseline diff: new/fixed/existing/waived.

## 10. Открытые вопросы

1. Какой порог `score` для проекта: 0.7 или 0.8?
2. Нужен ли `review`-статус для матчей 0.7–0.9, или сразу `unresolved`?
3. Как утверждать waivers: отдельная роль или security-team?
4. Нужен ли baseline по всем компонентам или только по уязвимостям?
5. Хранить ли старый `full_data` текстом для совместимости или сразу JSONB?
6. Нужен ли `component_edges` в отдельной таблице или достаточно JSONB в snapshot?

## 11. Ссылки

- `docs/sca/compliance/02_gaps_and_risks.md` — приоритизированные пробелы.
- `docs/sca/requirements/02_kapo_draft.md` — требования к ППК.
- `docs/sca/landscape/02_vulnerability_databases.md` — OSV/NVD/KEV/EPSS/БДУ.
- CycloneDX: https://cyclonedx.org/specification/overview/
- SARIF 2.1.0: https://docs.oasis-open.org/sarif/sarif/v2.1.0/sarif-v2.1.0.html
- OSV API: https://google.github.io/osv.dev/
- BDU ФСТЭК: https://bdu.fstec.ru/
