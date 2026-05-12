# Code Format Rules — PL/SQL

This document defines the formatting and style rules enforced by the Validator agent for PL/SQL code.  
Each rule has a unique **Rule ID** used in validation reports.

---

## PL/SQL Rules

### Naming Conventions

| Rule ID | Rule |
|---------|------|
| SQL-001 | All user-defined identifiers (variables, parameters, constants, cursors) must be **lowercase** |
| SQL-002 | Local variables must be prefixed with `v_` (e.g. `v_employee_id`) |
| SQL-003 | Parameters must be prefixed with `p_` (e.g. `p_department_id`) |
| SQL-004 | Constants must be prefixed with `c_` (e.g. `c_max_retries`) |
| SQL-005 | Package names must be prefixed with `pkg_` (e.g. `pkg_hr_utils`) |
| SQL-006 | Cursor names must be prefixed with `cur_` (e.g. `cur_employees`) |
| SQL-007 | Exception names must be prefixed with `ex_` (e.g. `ex_invalid_input`) |

### Keywords & Case

| Rule ID | Rule |
|---------|------|
| SQL-010 | All SQL and PL/SQL reserved keywords must be **UPPERCASE** (`SELECT`, `BEGIN`, `END`, `EXCEPTION`, `DECLARE`, `PROCEDURE`, `FUNCTION`, `PACKAGE`, etc.) |
| SQL-011 | Data types must be UPPERCASE (`VARCHAR2`, `NUMBER`, `DATE`, `BOOLEAN`) |
| SQL-012 | Built-in functions must be UPPERCASE (`NVL`, `TRIM`, `TO_DATE`, `SUBSTR`, etc.) |

### Header Comments

| Rule ID | Rule |
|---------|------|
| SQL-020 | Every stored object (procedure, function, package spec/body, trigger) must begin with a standard header block |
| SQL-021 | Header block must include: Object Name, Author, Creation Date, Description, and Change Log |
| SQL-022 | Change Log entries must include: date, author, ticket/reference, and summary of change |

### Structure & Formatting

| Rule ID | Rule |
|---------|------|
| SQL-030 | Maximum line length is **120 characters** |
| SQL-031 | Indentation must use **3 spaces** per level — no tabs |
| SQL-032 | Each SQL statement must end with `;` |
| SQL-033 | Each DDL object definition (CREATE OR REPLACE …) must end with `/` on its own line |
| SQL-034 | `BEGIN`, `END`, `EXCEPTION`, `DECLARE` must each appear on their own line |
| SQL-035 | No trailing whitespace on any line |
| SQL-036 | Files must not exceed **300 lines**; split large packages into separate body files |

### Exception Handling

| Rule ID | Rule |
|---------|------|
| SQL-040 | Every procedure and function body must include an `EXCEPTION` block |
| SQL-041 | The `EXCEPTION` block must contain a `WHEN OTHERS THEN` handler |
| SQL-042 | `WHEN OTHERS THEN` must log the error (e.g. call an error-logging procedure) and re-raise using `RAISE;` — swallowing exceptions is forbidden |
| SQL-043 | User-defined exceptions must use `PRAGMA EXCEPTION_INIT` to associate an Oracle error number |

### Cursor & Query Rules

| Rule ID | Rule |
|---------|------|
| SQL-050 | `SELECT *` is forbidden — always specify explicit column lists |
| SQL-051 | Cursors must use `%ROWTYPE` or a locally declared record type |
| SQL-052 | Implicit cursors (`SELECT … INTO`) must be wrapped in a `BEGIN … EXCEPTION WHEN NO_DATA_FOUND` block |
| SQL-053 | Cursor `FOR` loops are preferred over `OPEN / FETCH / CLOSE` patterns for simple iteration |

### Transaction Control

| Rule ID | Rule |
|---------|------|
| SQL-060 | `COMMIT` is forbidden inside stored procedures and functions — callers control transactions |
| SQL-061 | `ROLLBACK` is forbidden inside stored procedures and functions |
| SQL-062 | `SAVEPOINT` may only be used in procedures explicitly documented as autonomous transactions |
| SQL-063 | Autonomous transaction procedures must be marked with `PRAGMA AUTONOMOUS_TRANSACTION` and documented in the header |

### Hard-coding & Portability

| Rule ID | Rule |
|---------|------|
| SQL-070 | No hard-coded schema names — use `current_schema` or synonyms |
| SQL-071 | No hard-coded user IDs, environment names, or connection strings |
| SQL-072 | No magic numbers — define numeric literals as named constants with `c_` prefix |
| SQL-073 | Date literals must use `DATE 'YYYY-MM-DD'` or `TO_DATE` with an explicit format mask |

### NULL Handling

| Rule ID | Rule |
|---------|------|
| SQL-080 | Mandatory parameters must be validated with an explicit `IS NULL` guard at the top of the body |
| SQL-081 | Use `NVL` or `COALESCE` — do not rely on implicit NULL propagation in comparisons |
| SQL-082 | Never compare a value to NULL using `=` or `<>`; use `IS NULL` / `IS NOT NULL` |

---

## General Rules

| Rule ID | Rule |
|---------|------|
| GEN-001 | No debug `DBMS_OUTPUT.PUT_LINE` calls left in committed code (use a logging framework instead) |
| GEN-002 | TODO comments must include an owner and ticket reference: `-- TODO(owner): #123 - description` |
| GEN-003 | Commented-out code blocks must not be left in committed files |

---

## Severity Levels

| Level   | Meaning |
|---------|---------|
| ERROR   | Must be fixed before merge; blocks CI |
| WARNING | Should be fixed; does not block CI |
| INFO    | Informational; best-practice suggestion |

All rules above are **ERROR** level unless noted otherwise in a future revision.

---

## Adding New Rules

1. Choose the next available Rule ID in the appropriate section.
2. Add the rule to this table with a clear, one-sentence description.
3. Add a matching example to `samples/sample.sql` showing compliant code.
4. Update `instructions/validator-instructions.md` if the check category changes.
