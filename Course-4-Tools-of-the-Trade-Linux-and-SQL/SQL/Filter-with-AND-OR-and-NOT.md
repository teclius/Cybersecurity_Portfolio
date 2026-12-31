# Practical Lab: Filter with AND, OR, and NOT

**Programme:** Google Cybersecurity Professional Certificate  
**Course:** Tools of the Trade: Linux and SQL (Course 4)  
**Platform:** Google Skills / Qwiklabs  
**Activity:** Filter with AND, OR, and NOT  
**Database:** MariaDB — `organization`  
**Completion status:** **6/6 tasks complete** (as shown in the activity progress supplied for this lab)

## Objective

Use SQL logical operators to combine multiple conditions and exclude records that do not match an investigation requirement. The activity uses the `log_in_attempts` and `employees` tables.

## Task 1 — Retrieve failed login attempts after business hours

**Investigation question:** Which unsuccessful login attempts occurred after 18:00?

```sql
SELECT *
FROM log_in_attempts
WHERE login_time > '18:00:00' AND success = 0;
```

**Result:** 19 rows returned.

**What this does:** The `AND` operator requires both conditions to be true: the login time must be later than 18:00, and the attempt must have failed (`success = 0`).

**Security relevance:** This can help an analyst triage failed sign-in attempts outside normal office hours. A failed attempt alone does not prove malicious activity; review the account, source IP, device, frequency, and surrounding events before drawing a conclusion.

## Task 2 — Retrieve login attempts on two specific dates

**Investigation question:** Which login attempts occurred on 8 May or 9 May 2022?

```sql
SELECT *
FROM log_in_attempts
WHERE login_date = '2022-05-09'
   OR login_date = '2022-05-08';
```

**Result:** 75 rows returned.

**What this does:** The `OR` operator returns a row when either date condition is true. This is useful when investigating activity across more than one date.

**Troubleshooting note:** An initial attempt included an unintended `~` before `SELECT` and produced a MariaDB syntax error (1064). Removing the extra character and rerunning the query returned the expected 75 rows.

## Task 3 — Retrieve login attempts outside Mexico

**Investigation question:** Which attempts have a country value that does not begin with `MEX`?

```sql
SELECT *
FROM log_in_attempts
WHERE NOT country LIKE 'MEX%';
```

**Result:** 144 rows returned.

**What this does:** `LIKE 'MEX%'` matches values beginning with `MEX`, including the dataset's `MEX` and `MEXICO` values. `NOT` excludes those matching records.

**Security relevance:** Geographic filtering can help narrow an investigation to activity outside a specified country. Country fields and geolocation are indicators, not proof of a user's physical location; VPNs, proxies, mobile networks, and inaccurate IP geolocation can affect results.

## Task 4 — Retrieve Marketing employees in the East building

**Investigation question:** Which Marketing employees are assigned to offices in the East building?

```sql
SELECT *
FROM employees
WHERE department = 'Marketing'
  AND office LIKE 'East%';
```

**Result:** 7 rows returned.  
**First username returned:** `elarson`.

**What this does:** `AND` requires the employee to belong to Marketing and have an office value beginning with `East`. The `%` wildcard matches the remainder of the office string, such as the room number.

**Security relevance:** Department and location filters can identify a specific group of users or devices for a planned security update, notice, or access review.

## Task 5 — Retrieve employees in Finance or Sales

**Investigation question:** Which employees belong to either Finance or Sales?

```sql
SELECT *
FROM employees
WHERE department = 'Finance'
   OR department = 'Sales';
```

**Result:** 71 rows returned.  
**First Sales username in the returned result:** `lrodriqu`.

**What this does:** `OR` includes records that match either department condition. Both complete conditions are stated explicitly because each one tests the `department` column against a different value.

## Task 6 — Retrieve employees who are not in Information Technology

**Investigation question:** Which employees belong to any department other than Information Technology?

```sql
SELECT *
FROM employees
WHERE NOT department = 'Information Technology';
```

**Result:** 161 rows returned.

**What this does:** `NOT` reverses the department comparison and excludes employees whose department is Information Technology.

**Security relevance:** Exclusion filters help define the correct population for a change or review when one department has already been handled.

## Results summary

| Task | Filter purpose | Operator(s) | Rows returned |
|---|---|---|---:|
| 1 | Failed attempts after 18:00 | `AND` | 19 |
| 2 | Attempts on 8 or 9 May 2022 | `OR` | 75 |
| 3 | Attempts outside Mexico | `NOT`, `LIKE` | 144 |
| 4 | Marketing employees in East offices | `AND`, `LIKE` | 7 |
| 5 | Finance or Sales employees | `OR` | 71 |
| 6 | Employees outside Information Technology | `NOT` | 161 |

## Key concepts practised

- **AND:** all specified conditions must be true.
- **OR:** at least one specified condition must be true.
- **NOT:** excludes or reverses a condition.
- **LIKE and %:** matches text patterns, including values with different suffixes.
- **Combining filters:** narrows a dataset to records relevant to a specific task or investigation.

### Important SQL logic note

When combining `AND` and `OR` in one query, use parentheses to make the intended logic explicit. SQL evaluates `AND` before `OR` when parentheses do not specify another order. For example:

```sql
WHERE (department = 'Finance' OR department = 'Sales')
  AND office LIKE 'East%';
```

This example would return only Finance or Sales employees whose office begins with East. It is an additional illustration of logical grouping, not a query recorded as part of this lab.

## Security analyst takeaways

This exercise demonstrates how logical operators help turn broad datasets into focused investigative results. In a real environment, an analyst should correlate filtered records with other evidence—such as identity-provider logs, endpoint telemetry, device ownership, source IP reputation, and known working patterns—before escalating or making a security determination.

The database used in this activity is a training dataset. These results document completion of an introductory exercise and should not be presented as a production incident investigation.

## Evidence

- The activity progress supplied for this lab shows **6/6** tasks complete.
- The SQL output transcript records the queries and result counts above.
- **Google Skills completion screenshot (externally hosted):** [Open the 6/6 completion screenshot on Google Drive](https://drive.google.com/file/d/1CoY9q-_y5TZRQmJ8Hgp448kD3PSX7bu5/view?usp=sharing).
- The screenshot is linked from Google Drive and has **not** been copied into this GitHub repository.
