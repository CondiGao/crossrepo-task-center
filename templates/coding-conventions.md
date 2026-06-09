# Coding Conventions — {Project Name}

*This file accumulates hard-won rules over time. Edit it after every execution cycle.*

## General

- Use the project's existing linter/formatter configuration
- Do NOT refactor code unrelated to the task
- Do NOT introduce new dependencies unless the task explicitly requires them
- Do NOT commit code

---

## {Service 1}: Backend (Java / Spring Boot)

### Runtime
- Build: `jdk17 && mvn compile -q`

### Before Execution
Always check the actual code style first:
```bash
find {repo_path}/src -name "*Entity.java" -path "*/entity/*" | head -5 | xargs head -30
find {repo_path}/src -name "*Controller.java" | head -5 | xargs head -40
find {repo_path}/src -name "*Dao.java" | head -5 | xargs head -20
```
Copy naming conventions, annotation style, URL format, and response wrapper from these files.

### Rules
- [Add project-specific rules here]
- Example: Use physical delete (DELETE), not soft delete (is_deleted flag)
- Example: Controller extends BaseController, all APIs return ResultDTO<T>

---

## {Service 2}: Admin Frontend (Vue / React)

### Runtime
- Start: `nvm use && npm run dev`

### Before Execution
```bash
head -40 {repo_path}/package.json
find {repo_path}/src -name "*api*" | head -5
find {repo_path}/src -name "*.vue" -path "*/list/*" | head -3 | xargs head -80
```
Confirm framework version, UI library, HTTP wrapper, and list page template.

### Rules
- [Add project-specific rules here]
- Example: Form width default 800, query field width default 150

---

## {Service 3}: H5 Frontend (Vue / React Mobile)

### Runtime
- Start: `nvm use && npm run dev`

### Before Execution
```bash
head -40 {repo_path}/package.json
find {repo_path}/src -name "*.vue" | head -5 | xargs head -60
```
Confirm Vue/React version, UI library (Vant/Antd-Mobile), routing, and API wrapper.

### Rules
- [Add project-specific rules here]

---

## Git
- Do NOT commit
- Use `git diff --stat` for reporting

---

*Add rules as you discover them. This file is the project's muscle memory.*
