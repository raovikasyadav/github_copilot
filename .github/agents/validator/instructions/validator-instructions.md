# Validator Agent — Step-by-Step Instructions

These instructions define the exact process the Validator agent follows when validating a PL/SQL file.

---

## Step 1 — Load Format Rules

Read the full contents of `.github/agents/validator/docs/code-format.md`.  
Parse each rule and its Rule ID (e.g. `SQL-001`).

---

## Step 2 — Load the Reference Sample

Read the appropriate sample file from `.github/agents/validator/samples/`:

| Language | Sample File        |
|----------|--------------------|
| PL/SQL   | `sample.sql`       |

Use the sample as a concrete example of compliant PL/SQL code.

---

## Step 3 — Read the Target File

Read the PL/SQL file submitted by the user (`.sql`, `.pks`, `.pkb`, `.prc`, `.fnc`, `.trg`).  
Identify the object type: package spec, package body, standalone procedure, function, trigger, or anonymous block.

---

## Step 4 — Run Checks

For each rule in the format doc, scan the target file line by line.

| Check Category      | What to Look For |
|---------------------|------------------|
| Naming              | Lowercase identifiers; `v_` prefix for variables, `p_` for parameters, `c_` for constants, `pkg_` for packages |
| Header Comment      | Every object must start with a standard header block (author, date, description, change log) |
| Exception Handling  | Every procedure/function body must have a `WHEN OTHERS` handler that logs and re-raises |
| PRAGMA              | `PRAGMA EXCEPTION_INIT` must be used for named user-defined exceptions |
| NULL checks         | Parameters that must not be NULL should be validated with explicit `IS NULL` guards |
| Cursor usage        | Cursors must use `%ROWTYPE` or explicit column lists — `SELECT *` is forbidden |
| Hard-coding         | No hard-coded user IDs, schema names, or environment-specific literals |
| Line Length         | No line exceeds 120 characters |
| Keywords            | All SQL and PL/SQL keywords must be UPPERCASE (`SELECT`, `BEGIN`, `EXCEPTION`, etc.) |
| Identifiers         | All user-defined identifiers must be lowercase |
| Termination         | Each statement must end with `;`; each object definition must end with `/` on its own line |
| COMMIT/ROLLBACK     | `COMMIT` and `ROLLBACK` are forbidden inside stored procedures/functions (transaction control belongs to the caller) |

---

## Step 5 — Compile the Report

For every violation found, record:
- **File path**
- **Line number**
- **Rule ID** (from `code-format.md`)
- **Short description** of the violation
- **Suggested fix** (one line)

---

## Step 6 — Output the Report

Use the output format defined in `validator.agent.md`:

```
Validation Report
=================
File: <path>
Status: PASS | FAIL

Issues Found:
- Line <n>: [RULE-ID] <description> → Suggested fix: <fix>

Summary: <x> issue(s) found.
```

- If zero issues → `Status: PASS`
- If one or more issues → `Status: FAIL`

---

## Escalation

If the target file is in a language not covered by the current samples or format doc, report:

> "No validation rules found for `<language>`. Add a sample and rules to the validator assets."
