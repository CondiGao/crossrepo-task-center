# CrossRepo Task Center — Multi-Service Collaboration Protocol

## Roles

- **Dispatcher**: An AI CLI instance running in the task center directory. Analyzes requirements, reads code, decomposes into tasks, summarizes results.
- **Worker**: An AI CLI instance running in a specific service's repo. Scans for tasks matching its service name, executes, reports.
- **Task Center**: This directory — the physical carrier of task queues and results.

## Task Lifecycle

```
queue/ → pending/ → results/
```

## Task File Format

```json
{
  "task_id": "task-YYYYMMDD-HHMMSS-SERVICE",
  "service": "service-name",
  "title": "Task title",
  "description": "Detailed description with execution boundaries, what NOT to do, reference modules, etc.",
  "priority": "normal",
  "dependencies": [],
  "context_files": [],
  "created_at": "",
  "status": "pending"
}
```

### Description Writing Rules

The `description` field is the contract between Dispatcher and Worker. It must contain:

1. **Specific class/table/URL names** — never vague like "add an API"
2. **Execution boundary** — exactly which files to create/modify
3. **What NOT to do** — prevent the Worker from touching unrelated code
4. **Reference module** — which existing module to use as a pattern

## Worker Behavior

1. Scan `queue/` for tasks matching `{service-name}` in task_id
2. `mv` claim to `pending/` (atomic, prevents double execution)
3. Read task JSON and all `context_files`
4. Execute strictly within the description's boundaries
5. Write to `results/{task_id}-result.md`
6. `rm` the task file from `pending/`
7. Continue scanning

## Error Handling

When blocked, write `pending/{task_id}-blocked.md`, keep the task file. Block reasons: CLI shutdown / awaiting authorization / external dependency not ready / ambiguous task / execution error.

## Result Format

```markdown
# Task Result: {task_id}
**Status**: [success / partial / failed]
**Completed at**:
**Executor**: {service_name}
## Change Summary
## Output Files
## Open Issues
## Notes for Dispatcher
```

## Environment

- Worker reads `context/coding-conventions.md` before first execution
- Worker checks runtime versions (Node, Java, Python, etc.) before starting
- Worker does NOT commit code

## Context Hygiene

- Task JSON and result Markdown stay lean
- Do NOT copy project source code into task center files
- API contracts and shared schemas go in `context/`

---

## Lessons Learned

1. **Execution boundaries go in the task itself**: `coding-conventions.md` is general; task-specific naming, injection points, and constraints must be in `description`
2. **Read code before decomposing tasks**: Use `find`/`grep` to understand existing patterns — naming, URL format, return structure
3. **Explicitly write "what NOT to do"**: Prevents Workers from creative overreach
4. **Dispatcher doesn't execute**: Dispatcher only decomposes and summarizes, never modifies business code directly
5. **Cross-project lessons should sync**: What works in one task center should propagate to others
