# Practical Lab: Filter a SQL Query

**Programme:** Google Cybersecurity Professional Certificate  
**Course:** Tools of the Trade: Linux and SQL (Course 4)  
**Platform:** Google Skills / Qwiklabs  
**Activity:** Filter a SQL query  
**Database:** MariaDB — `organization`  
**Completion status shown in the supplied activity overview:** **4/4 tasks complete**

## Objective

Use SQL filters to retrieve targeted information about organisation machines, operating systems, employees, departments, and office locations. The activity practises the `WHERE` clause, exact-match filtering with `=`, and pattern matching with `LIKE` and the `%` wildcard.

## Database orientation

The lab recommends inspecting the table definitions before querying:

```sql
DESCRIBE machines;
DESCRIBE employees;
```

`DESCRIBE` displays a table's column names, data types, and related metadata. The supplied terminal transcript starts with the first SELECT query and does not show the DESCRIBE commands, so they are included here as orientation commands from the lab instructions rather than recorded terminal executions.

## Task 1 — List all organisation machines

Query used:

```sql
SELECT device_id, operating_system
FROM machines;
```

**Result:** 200 rows returned.

This query retrieves only the `device_id` and `operating_system` columns rather than every field in the `machines` table.

## Task 2 — Retrieve machines running OS 2

Query used:

```sql
SELECT device_id, operating_system
FROM machines
WHERE operating_system = 'OS 2';
```

**Result:** 80 rows returned.

The `WHERE` clause filters the machine records to only those whose `operating_system` value exactly matches the string `OS 2`.

**Security relevance:** This is the type of targeted inventory query an analyst can use to identify devices requiring a particular update or review. The operating-system label alone does not establish that a device is vulnerable; it must be checked against the organisation's patch and support requirements.

## Task 3 — List employees in specific departments

### Finance department

Query used:

```sql
SELECT *
FROM employees
WHERE department = 'finance';
```

**Result:** 38 rows returned. The first employee ID was **1003**.

The query uses `SELECT *` to return all employee fields, with the `WHERE` clause restricting results to Finance employees. MariaDB in this lab returned the department value as `Finance` despite the lowercase search string `'finance'`.

### Sales department

Query used:

```sql
SELECT *
FROM employees
WHERE department = 'sales';
```

**Result:** 33 employees returned.

The query was modified by changing the department value from `finance` to `sales`.

**Security relevance:** Filtering by department can help locate staff affected by department-specific notices, access reviews, or policy changes. Use only the employee fields needed for the task, and handle personnel data according to organisational privacy rules.

## Task 4 — Identify employee machines and office locations

### Identify the employee in South-109

Query used:

```sql
SELECT *
FROM employees
WHERE office = 'South-109';
```

The query returned one matching employee:

| Employee ID | Username | Department | Office |
|---:|---|---|---|
| 1010 | `jlansky` | Finance | South-109 |

The employee who uses the computer associated with office **South-109** is **jlansky**.

### Retrieve employees in the South building

Query used in the supplied terminal transcript:

```sql
SELECT *
FROM employees
WHERE office LIKE 'south%';
```

**Result:** 41 rows returned. The first row was employee **sgilmore**, whose department is **Finance**.

The lab instructions give `'South%'` as the illustrative pattern. The terminal transcript uses lowercase `'south%'` and MariaDB returns the matching `South-` office values in this environment.

The `LIKE` operator performs pattern matching. The `%` wildcard represents zero or more characters, so `'South%'` matches values beginning with `South`, such as `South-109` and `South-210`.

## Results summary

| Task | Query objective | Result |
|---|---|---:|
| 1 | List machine IDs and operating systems | 200 machines |
| 2 | Find machines running OS 2 | 80 machines |
| 3 | Find Finance employees | 38 employees |
| 3 | Find Sales employees | 33 employees |
| 4 | Find employee in South-109 | `jlansky` |
| 4 | Find employees in South building | 41 employees |
| 4 | Department of first South-building result | Finance |

## SQL concepts practised

| SQL element | Purpose |
|---|---|
| `SELECT` | Chooses which columns to retrieve |
| `*` | Selects all columns from a table |
| `FROM` | Specifies the source table |
| `WHERE` | Filters rows based on a condition |
| `=` | Checks for an exact value match |
| `LIKE` | Matches text against a pattern |
| `%` | Wildcard for zero or more characters |
| `DESCRIBE` | Displays a table's structure |

## Cybersecurity relevance

Filtering is important when working with large operational and security datasets. Rather than reviewing every record, an analyst can narrow a query to the devices, employees, departments, or locations relevant to an investigation or operational task.

In this lab, SQL filtering supports:
- identifying devices by operating-system version for update planning;
- retrieving employees in departments affected by a security or privacy notice;
- finding the employee associated with a specific office or device issue;
- listing all staff in a building to support targeted communication or investigation.

These query results provide leads for follow-up, not proof of a security incident. Analysts should validate asset ownership and relevant context before taking action.

## Evidence and accuracy

- The supplied Google Skills activity overview shows **4/4** tasks complete.
- The terminal transcript records all four task queries and their outputs.
- The terminal transcript shows the Finance query returning 38 rows, Sales returning 33, the South-109 lookup returning `jlansky`, and the South-building filter returning 41 rows.
## Screenshot evidence

![Google Skills Filter a SQL Query lab showing 4/4 completion](evidence/filter-sql-query-completed.webp)

[Open the completion screenshot](evidence/filter-sql-query-completed.webp).

The screenshot confirms the activity title, the **4/4** progress indicator, and the successful completion message for identifying the employee in South-109 and retrieving the South-building employee records.

This is an introductory training lab using a sample organisation database, not a production employee or asset investigation.
