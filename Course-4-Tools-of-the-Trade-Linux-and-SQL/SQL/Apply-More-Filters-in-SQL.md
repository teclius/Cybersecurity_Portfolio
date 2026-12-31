# Practical Lab: Apply More Filters in SQL

**Programme:** Google Cybersecurity Professional Certificate  
**Course:** Tools of the Trade: Linux and SQL (Course 4)  
**Platform:** Google Skills / Qwiklabs  
**Activity:** Apply more filters in SQL  
**Database:** MariaDB — `organization`  
**Completion status shown in the supplied activity overview:** **4/4 tasks complete**

## Objective

Apply comparison and range operators to login-attempt records. The lab focuses on filtering by date, time, and numeric event IDs to narrow down records that may be relevant to a security investigation.

## Database table

The queries use the `log_in_attempts` table, which includes:

| Column | Purpose |
|---|---|
| `event_id` | Numeric identifier for a login event |
| `username` | Account associated with the event |
| `login_date` | Date of the login attempt |
| `login_time` | Time of the login attempt |
| `country` | Country value recorded for the attempt |
| `ip_address` | Source IP address recorded for the attempt |
| `success` | Result flag: 1 for success, 0 for failure |

## Task 1 — Filter login attempts by date

### Find attempts after 9 May 2022

The first query's result is partly cut off at the beginning of the supplied terminal transcript, but the visible output ends with **125 rows**. The lab's first date-filtering step uses the greater-than operator:

```sql
SELECT *
FROM log_in_attempts
WHERE login_date > '2022-05-09';
```

The `>` operator excludes 9 May itself and returns dates later than 9 May.

### Include 9 May in the date filter

The next query is fully visible in the supplied transcript:

```sql
SELECT *
FROM log_in_attempts
WHERE login_date >= '2022-05-09';
```

**Result:** 165 rows returned.

The `>=` operator includes 9 May as well as later dates. This broadens the search compared with the exclusive `>` filter.

## Task 2 — Filter login attempts within a date range

Query used:

```sql
SELECT *
FROM log_in_attempts
WHERE login_date BETWEEN '2022-05-09' AND '2022-05-11';
```

**Result:** 123 rows returned.

The `BETWEEN` operator includes both boundary dates. This query retrieves records dated 9, 10, or 11 May 2022.

## Task 3 — Investigate login attempts by time

### Find attempts before 07:00

Query used:

```sql
SELECT *
FROM log_in_attempts
WHERE login_time < '07:00:00';
```

**Result:** 67 rows returned.

The less-than operator identifies attempts made before 07:00, regardless of the date.

### Narrow the time window to 06:00–07:00

Query used:

```sql
SELECT *
FROM log_in_attempts
WHERE login_time BETWEEN '06:00:00' AND '07:00:00';
```

**Result:** 15 rows returned.

This narrows the review to attempts within the specified one-hour interval. As with date values, `BETWEEN` includes its boundary values.

**Security relevance:** Login attempts outside an organisation's normal work hours may warrant review. However, a time by itself is not proof of malicious activity; the analyst should correlate it with the account owner, expected work schedule, source IP, device, location, and success or failure status.

## Task 4 — Investigate login attempts by event ID

The task requests only the event ID, username, and login date fields.

### Retrieve event IDs greater than or equal to 100

Query used:

```sql
SELECT event_id, username, login_date
FROM log_in_attempts
WHERE event_id >= 100;
```

**Result:** 101 rows returned.

The `>=` operator includes event ID 100 and every greater value. The third row returned has username `jreckley` and login date `2022-05-09`.

### Narrow the event IDs to 100–150

Query used:

```sql
SELECT event_id, username, login_date
FROM log_in_attempts
WHERE event_id BETWEEN 100 AND 150;
```

**Result:** 51 rows returned.

The seventh row returned has username `tmitchel`. The range includes event IDs 100 and 150.

## Results summary

| Filter | SQL operator | Rows returned |
|---|---|---:|
| Date later than 2022-05-09 | `>` | 125 |
| Date on or after 2022-05-09 | `>=` | 165 |
| Date from 2022-05-09 through 2022-05-11 | `BETWEEN` | 123 |
| Time before 07:00:00 | `<` | 67 |
| Time from 06:00:00 through 07:00:00 | `BETWEEN` | 15 |
| Event ID 100 or higher | `>=` | 101 |
| Event ID from 100 through 150 | `BETWEEN` | 51 |

**Transcript note:** The uploaded terminal transcript begins with the tail of the first date-query result, so the first query statement itself is not visible in the file. The 125-row result is visible, and the corresponding first-step filter is documented from the lab's date-comparison exercise. All subsequent queries and row counts are visible in the supplied transcript.

## SQL operators practised

| Operator | Meaning | Example |
|---|---|---|
| `>` | Greater than; excludes the boundary value | `login_date > '2022-05-09'` |
| `>=` | Greater than or equal to; includes the boundary value | `event_id >= 100` |
| `<` | Less than; excludes the boundary value | `login_time < '07:00:00'` |
| `BETWEEN ... AND ...` | Filters inclusively between two boundaries | `event_id BETWEEN 100 AND 150` |

## Cybersecurity relevance

These filters help an analyst reduce a large event dataset to a manageable set of records for triage:

- **Date filtering** can isolate activity around the period of a reported incident.
- **Time filtering** can identify authentication attempts outside normal work hours for further review.
- **Event ID filtering** can narrow a dataset to a known range of records.
- **Selecting only necessary columns** makes results easier to inspect and avoids retrieving unrelated fields.

The queries do not independently establish that a login is suspicious or that an account is compromised. Any finding should be validated with additional evidence, such as source IP reputation, device identity, user confirmation, normal activity patterns, and authentication outcomes.

## Evidence and completion

- The supplied Google Skills activity overview shows **4/4** tasks complete and the **Conclusion** screen.
- The supplied MariaDB transcript shows the date, time, and event-ID filters and their returned row counts.
## Screenshot evidence

![Google Skills Apply More Filters in SQL completion evidence showing 4/4 and the final task confirmation](evidence/apply-more-filters-in-sql-completed.png)

[Open the completion screenshot](evidence/apply-more-filters-in-sql-completed.png).

The supplied screenshot crop shows the Conclusion screen, the **4/4** completion indicator, and successful completion of the event-ID filtering task.

This is an introductory training exercise using a sample organisation database, not a production security investigation.
