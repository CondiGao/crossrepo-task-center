# Coding Conventions — Webinar Project (Example)

*This is a real-world example showing what conventions look like after several execution cycles.*

## General

- Use the project's existing linter/formatter configuration
- Do NOT refactor code unrelated to the task
- Do NOT introduce new dependencies unless the task explicitly requires them
- Do NOT commit

---

## webinar-service (Spring Boot Backend)

### Runtime
- Build: `jdk17 && mvn compile -q`

### Before Execution
```bash
find ~/Documents/code/origin-webinar-service/src -name "*Entity.java" -path "*/entity/*" | head -5 | xargs head -30
find ~/Documents/code/origin-webinar-service/src -name "*Controller.java" | head -5 | xargs head -40
find ~/Documents/code/origin-webinar-service/src -name "*Dao.java" | head -5 | xargs head -20
```

### Rules
- Entity use `@TableName` + `@TableId(type = IdType.AUTO)`
- Controller extends `AdminBaseController`, URL prefix auto-set by `UrlConst.ADMIN`
- All APIs return `ResponseDTO<T>`, success uses `ResponseDTO.ok(data)`, code=0 means success
- Pagination: Form extends `PageParam`, return `ResponseDTO<PageResult<T>>`
- **Use physical delete only** — no `is_deleted` flag, no `@TableLogic`, use `deleteBatchIds`/`deleteById`
- URL naming: `/{feature}/{action}` (e.g. `/webinar/queryPage`, `/webinar/add`)

---

## webinar-admin (Vue 3 Admin Dashboard)

### Runtime
- Start: `nvm use && npm run dev`

### Before Execution
```bash
head -40 ~/Documents/code/origin-webinar-admin/package.json
find ~/Documents/code/origin-webinar-admin/src -name "*api*.js" -o -name "*request*" | head -5
find ~/Documents/code/origin-webinar-admin/src -name "*list*.vue" | head -3 | xargs head -80
```

### Rules
- Form page width default 800, query field width default 150
- Author/copyright default `gaowenchao`
- Use `postRequest`/`getRequest` from `@/lib/axios`
- Error handling: `smartSentry.captureError(e)`
- Loading state: `SmartLoading.show()/hide()`
- Permission control: `v-privilege` directive
- Enum dropdowns: `DictSelect` component with `key-code` prop
- CSS class prefix: `smart-`

---

## webinar-h5 (H5 WeChat Frontend)

### Runtime
- Start: `nvm use && npm run dev`

### Before Execution
```bash
head -40 ~/Documents/code/origin-webinar-h5/package.json
find ~/Documents/code/origin-webinar-h5/src -name "*.vue" | head -5 | xargs head -60
```

### Rules
- **Do NOT use `van-nav-bar`**: WeChat webview provides its own native nav bar. Use inline `van-icon` for back buttons
- Page background: `#f5f6fa`
- Cards: `background: #fff; border-radius: 12px; padding: 16px; box-shadow: 0 1px 4px rgba(0,0,0,.03); margin-bottom: 10px;`
- Bottom fixed buttons: `position: fixed; bottom: 0;` with `env(safe-area-inset-bottom)`
- API calls: `http_get(url, params, isloading)` / `http_post(url, data, isloading)` from `@/utils/http`
- Token stored in cookie (`user_token`), auto-injected as `x-access-token`
- Track events with `window.track(event)`

---

## Git
- Do NOT commit
- Use `git diff --stat` for reporting
