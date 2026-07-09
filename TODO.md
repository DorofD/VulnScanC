# TODO — VulnScanC Audit Results

## Completed
- [x] Аудит документации — выявление несовпадений с фактическим кодом
- [x] Фаза 1: Обновить существующие файлы документации (web_ui.md, API docs, backend/AGENTS.md)
- [x] Фаза 2: Создать новые UI-инструкции (logs.md, binary.md, ai.md)
- [x] Фаза 3: Добавить API-документацию (save_hashes.md)
- [x] P1.1: `apiAi.js` — исправить `/ai_chat` → `/ai/summary`
- [x] P1.2: `apiAi.js` — удалить `apiAiChatSendMessage1`
- [x] P1.3: `apiComments.js` — удалить `apiChangeProject`
- [x] P1.4: `apiSnapshots.js` — исправить `&&` → `&`
- [x] Удаление роута `/docs/ui_instructions/svacer` из `App.jsx`
- [x] Удаление файла `public/docs/ui_instructions/svacer.md`
- [x] Удаление упоминаний Svacer из `public/README.md`
- [x] Удаление упоминаний Svacer из `public/docs/web_ui.md`

---

## Backlog

### 🟡 Пропущенный функционал бэкенда на фронтенде

1. **Нет отчётов Bitbake в `apiReports.js`**
   - Бэкенд поддерживает `report_type=bitbake`
   - Фронтенд: нет `apiGetBitbakeReport()`

2. **`POST /search_data`, `/save_hashes`, `/trigger_osv_scan` не используются фронтендом**
   - Это нормально — эндпоинты предназначены для исполняемого модуля

### 🟠 Несоответствия (улучшения)

3. **`frontend/src/services/apiComponents.js` — лишнее поле `action`**
   - POST отправляет `{ action: 'change', component_id, new_status }`
   - Бэкенд игнорирует `action`, ожидает `component_id` + `new_status`

4. **`frontend/src/services/apiBitbake.js` — лишняя аутентификация**
   - Все вызовы через `authFetch` (добавляет Authorization header)
   - Бэкенд-роут `/bitbake` не имеет `@jwt_required()` — доступен без токена

5. **`frontend/src/services/authFetch.js` — токен без Bearer префикса**
   - `headers['Authorization'] = token` — отправляет токен как plain string
   - Бэкенд использует `flask_jwt_extended` который ожидает `Bearer <token>`

### 🔵 Security review

- [ ] P4.1: Роут `/binary` POST (build_binary) не защищён JWT — кто может триггерить сборку?
- [ ] P4.2: Роут `/search_data` не защищён JWT — приём данных от исполняемого модуля
