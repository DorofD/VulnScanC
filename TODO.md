# TODO — VulnScanC Audit Results

## Completed
- [x] Аудит документации — выявление несовпадений с фактическим кодом
- [x] Фаза 1: Обновить существующие файлы документации (web_ui.md, API docs, backend/AGENTS.md)
- [x] Фаза 2: Создать новые UI-инструкции (logs.md, binary.md, ai.md)
- [x] Фаза 3: Добавить API-документацию (save_hashes.md)

---

## In Progress

### Frontend API vs Backend роуты — несовпадения

#### 🔴 Критические ошибки (исправить обязательно)

1. **`frontend/src/services/apiAi.js` — неверный URL**
   - `apiChatGetInfo()` обращается к `/ai_chat`
   - Бэкенд: маршрут `/ai/summary` (blueprint `ai` с `url_prefix="/ai"`, route `/summary`)
   - Функция нигде не используется — либо исправить URL, либо удалить

2. **`frontend/src/services/apiAi.js` — дубликат функции**
   - `apiAiChatSendMessage1()` — точная копия `apiAiChatSendMessage()`
   - Нигде не используется, мусор в коде

3. **`frontend/src/services/apiComments.js` — чужеродная функция**
   - `apiChangeProject(id, name)` случайно находится в сервисе комментариев
   - Отправляет `{ action: 'change', project_id, project_name }` — несовпадение с бэкендом (ожидается `id`, `name`, `description`)
   - Корректная функция есть в `apiProjects.js` — нужно удалить дубликат из `apiComments.js`

4. **`frontend/src/services/apiSnapshots.js` — опечатка в URL**
   - Двойной `&&`: `?project_id=...&&project_type=...`
   - Должно быть: `?project_id=...&project_type=...`

#### 🟡 Пропущенный функционал бэкенда на фронтенде

5. **Нет фронтенда для Svacer**
   - Бэкенд: `GET /svacer` (action=get_projects, get_snapshots)
   - Фронтенд: нет компонента, нет сервиса, нет роута в App.jsx
   - UI-инструкция `docs/ui_instructions/svacer.md` существует, но не на что ссылаться

6. **Нет отчётов Svacer и Bitbake в `apiReports.js`**
   - Бэкенд поддерживает `report_type=svacer` и `report_type=bitbake`
   - Фронтенд: только `apiGetOsvReport`, `apiGetBduReport`, `apiGetDependencyTrackReport`
   - Нужны: `apiGetSvacerReport()`, `apiGetBitbakeReport()`

7. **`POST /search_data`, `/save_hashes`, `/trigger_osv_scan` не используются фронтендом**
   - Это нормально — эндпоинты предназначены для исполняемого модуля
   - Но стоит задокументировать в `frontend/docs/data_flow.md` что эти роуты не вызываются из UI

#### 🟠 Несоответствия (улучшения)

8. **`frontend/src/services/apiComponents.js` — лишнее поле `action`**
   - POST отправляет `{ action: 'change', component_id, new_status }`
   - Бэкенд игнорирует `action`, ожидает `component_id` + `new_status`
   - Не ломает работу, но лишний балласт

9. **`frontend/src/services/apiBitbake.js` — лишняя аутентификация**
   - Все вызовы через `authFetch` (добавляет Authorization header)
   - Бэкенд-роут `/bitbake` не имеет `@jwt_required()` — доступен без токена
   - Не ломает работу, но избыточно

10. **`frontend/src/services/authFetch.js` — токен в body Authorization header**
    - `headers['Authorization'] = token` — отправляет токен как plain string
    - Бэкенд использует `flask_jwt_extended` который ожидает `Bearer <token>`
    - Может вызывать проблемы с корректной парсинг токена (зависит от версии библиотеки)

---

## Plan

### Phase 1 — Fix critical bugs (code changes)
- [ ] P1.1: `apiAi.js` — исправить `/ai_chat` → `/ai/summary` или удалить `apiChatGetInfo`
- [ ] P1.2: `apiAi.js` — удалить `apiAiChatSendMessage1`
- [ ] P1.3: `apiComments.js` — удалить `apiChangeProject`
- [ ] P1.4: `apiSnapshots.js` — исправить `&&` → `&`

### Phase 2 — Missing frontend integrations (optional, lower priority)
- [ ] P2.1: Создать `frontend/src/services/apiSvacer.js`
- [ ] P2.2: Создать `frontend/src/components/Svacer/Svacer.jsx`
- [ ] P2.3: Добавить роут `/svacer` в `App.jsx`
- [ ] P2.4: Добавить `apiGetSvacerReport()` в `apiReports.js`
- [ ] P2.5: Добавить `apiGetBitbakeReport()` в `apiReports.js`

### Phase 3 — Improvements
- [ ] P3.1: `apiComponents.js` — убрать поле `action` из POST
- [ ] P3.2: `apiBitbake.js` — заменить `authFetch` на обычный `fetch` (или оставить как есть)
- [ ] P3.3: `authFetch.js` — проверить формат Authorization header (Bearer vs plain)

### Phase 4 — Security review
- [ ] P4.1: Роут `/binary` POST (build_binary) не защищён JWT — кто может триггерить сборку?
- [ ] P4.2: Роут `/search_data` не защищён JWT — приём данных от исполняемого модуля (нужна проверка что это безопасно)
