# Osysharp.AuditLog — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `AuditLogBy(…)` → `AuditLogLine.Who(…)`
  - `AuditLogLineOf(…)` → `AuditLogLine.OfChange(…)`
  - `AuditLogLines(…)` → `AuditLogLine.Changes(…)`
  - `AuditLogSince(…)` → `AuditLogLine.PeriodStart(…)`
  - `AuditLogTake()` → `AuditLogLine.Most()`
- How a line says a value, a field and a type is private to `AuditLogLine` now: nothing outside the kit called it.
- No longer public, so a project cannot call them: `AuditLogBareType(…)`, `AuditLogIsId(…)`, `AuditLogValue(…)`, `AuditLogWords(…)`. They are the package's own now.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.AuditLog@1;`, then the calls above.
