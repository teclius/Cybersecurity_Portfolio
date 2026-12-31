# Cybersecurity Portfolio

My professional cybersecurity learning journey, practical labs, security audits, and projects.

## Professional Statement

I am a detail-oriented IT and systems professional with experience in IT support, technical troubleshooting, data management, and user access administration. Guided by integrity, accountability, and a strong commitment to data confidentiality, I am passionate about protecting information systems, identifying security vulnerabilities, and understanding how organisations defend against evolving cyber threats. Currently advancing my skills in Linux, SQL, Python, and security tools through the Google Cybersecurity Professional Certificate, I aim to combine my IT experience with these growing capabilities to help organisations strengthen their security posture, protect sensitive information, and maintain secure and reliable digital infrastructure.

## Learning Progress

**Current position: Course 4 of 9 — currently studying**

- **Course 1 — Foundations of Cybersecurity:** Completed.
  - [View Coursera certificate](https://coursera.org/share/584f8d0c98e41880c2213cd284639f96)
- **Course 2 — Play It Safe: Manage Security Risks:** Completed.
  - [View Coursera certificate](https://coursera.org/share/5cb5f03d65d71fb2d3fbe30baeb831b5)
- **Course 4 — Tools of the Trade: Linux and SQL:** Currently studying.

## Featured Projects and Practical Labs

### Course 2: Botium Toys Security Audit

A Coursera case study documenting audit scope, risks, controls, compliance checklist results, and proposed security recommendations.

[Open Botium Toys Security Audit](Course-2-Play-It-Safe-Manage-Security-Risks/Botium-Toys-Security-Audit/README.md)

### Course 4: Manage Files with Linux Commands

A Google Skills practical lab covering Bash navigation and file/directory operations, including `pwd`, `ls`, `mkdir`, `rmdir`, `cd`, and `mv`, as well as file creation and editing with Nano.

[Open Linux file-management lab notes](Course-4-Tools-of-the-Trade-Linux-and-SQL/Linux/Manage-Files-with-Linux-Commands.md)

### Course 4: Manage Authorization in Linux

A completed Google Skills lab involving Linux file and directory permissions, hidden-file permissions, and applying least-privilege access with `chmod`.

[Open Linux authorization lab notes](Course-4-Tools-of-the-Trade-Linux-and-SQL/Linux/Manage-Authorization.md)

### Course 4: Add and Manage Users with Linux Commands

A completed Google Skills lab covering user creation, primary and supplementary group assignment, file ownership changes, and account/group deletion.

[Open Linux user-management lab notes](Course-4-Tools-of-the-Trade-Linux-and-SQL/Linux/Manage-Users-with-Linux-Commands.md)

### Course 4: Get Help in the Command Line

A completed Google Skills practical lab covering Linux manual pages and command discovery with `whatis`, `man`, and `apropos`, alongside exploration of common utilities such as `head`, `rm`, `rmdir`, `useradd`, and `groupadd`.

[Open command-line help lab notes](Course-4-Tools-of-the-Trade-Linux-and-SQL/Linux/Get-Help-in-the-Command-Line.md)

### Course 4: Perform a SQL Query

A completed Google Skills practical lab using MariaDB and SQL `SELECT`, `FROM`, and `ORDER BY` statements to inspect employee device patch information and investigate login-attempt activity.

[Open SQL query lab notes](Course-4-Tools-of-the-Trade-Linux-and-SQL/SQL/Perform-a-SQL-Query.md)

### Course 4: Filter a SQL Query

A completed Google Skills practical lab using MariaDB `WHERE` filters and `LIKE` pattern matching to identify devices by operating system, employees by department, and staff associated with a particular office or building.

[Open SQL filtering lab notes](Course-4-Tools-of-the-Trade-Linux-and-SQL/SQL/Filter-a-SQL-Query.md)

### Course 4: Apply More Filters in SQL

A completed Google Skills practical lab using SQL comparison operators and `BETWEEN` to filter login-attempt records by date, time, and numeric event ID.

[Open SQL date, time, and numeric filtering lab notes](Course-4-Tools-of-the-Trade-Linux-and-SQL/SQL/Apply-More-Filters-in-SQL.md)

### Course 4: Filter with AND, OR, and NOT

A completed Google Skills practical lab using SQL logical operators to investigate after-hours failed logins, review activity across specified dates, exclude Mexico-origin country values, and filter employees by department and office.

[Open SQL logical-operator lab notes](Course-4-Tools-of-the-Trade-Linux-and-SQL/SQL/Filter-with-AND-OR-and-NOT.md)

## Skills and Knowledge Documented

### Course 1 — Foundations of Cybersecurity
- Cybersecurity fundamentals
- Threat, risk, and vulnerability awareness
- Introductory understanding of SIEM monitoring
- Security policies and access-control concepts
- Multi-factor authentication concepts
- Data confidentiality

### Course 2 — Play It Safe: Manage Security Risks
- Security audit fundamentals
- Risk identification and assessment
- Security control assessment
- Asset management concepts
- Compliance-awareness concepts (PCI DSS, GDPR, and SOC)
- Security recommendations and documentation

### Course 4 — Tools of the Trade: Linux and SQL
- Linux Bash command-line fundamentals
- Navigating the Linux file system
- Creating and removing directories
- Moving and removing files
- Creating and editing text files with Nano
- Inspecting Linux file and directory permissions with `ls -la`
- Changing user, group, and other permissions with `chmod`
- Hidden-file permissions and directory execute/traverse access
- Applying the principle of least privilege
- Creating and modifying Linux user accounts with `useradd` and `usermod`
- Managing primary and supplementary groups
- Changing file ownership with `chown`
- Deleting user accounts and groups with `userdel` and `groupdel`
- Finding command documentation with `whatis`, `man`, and `apropos`
- Reading command options and usage syntax from manual pages
- Searching for commands by purpose
- Using `head` to inspect the beginning of files and understanding `rm` versus `rmdir`
- Retrieving database records with SQL `SELECT` and `FROM`
- Selecting specific columns and retrieving all columns with `*`
- Sorting login records with `ORDER BY` on one or multiple columns
- Reviewing device patch dates and login-attempt locations, timestamps, and success status
- Filtering machine inventories and employee records with `WHERE`
- Matching exact values with `=` and text patterns with `LIKE` and `%`
- Retrieving department- and office-specific employee records
- Filtering login-attempt records by date, time, and numeric event ID
- Using comparison operators (`>`, `>=`, `<`) and inclusive `BETWEEN` ranges
- Combining SQL conditions with `AND`, `OR`, and `NOT`
- Filtering login attempts by time, date, and country pattern
- Using `LIKE` with wildcards to match office names and country values
- Filtering employee records by department and office location
- Applying Boolean logic to focus security investigations and operational updates

These are learning outcomes and foundational knowledge documented through coursework and practical labs. They should not be interpreted as proof of advanced proficiency or hands-on experience beyond the activities recorded.

## Repository Structure

```text
Cybersecurity_Portfolio/
├── README.md
├── Course-1-Foundations-of-Cybersecurity/
│   └── skills-and-learning-summary.md
├── Course-2-Play-It-Safe-Manage-Security-Risks/
│   └── Botium-Toys-Security-Audit/
│       ├── README.md
│       ├── audit-scope-and-goals.md
│       ├── risk-assessment.md
│       ├── controls-assessment.md
│       ├── compliance-assessment.md
│       └── recommendations.md
└── Course-4-Tools-of-the-Trade-Linux-and-SQL/
    ├── Linux/
        ├── Manage-Files-with-Linux-Commands.md
        ├── Manage-Authorization.md
        ├── Manage-Users-with-Linux-Commands.md
        ├── Get-Help-in-the-Command-Line.md
        └── evidence/
            └── README.md
    └── SQL/
        ├── Perform-a-SQL-Query.md
        ├── Filter-a-SQL-Query.md
        ├── Apply-More-Filters-in-SQL.md
        ├── Filter-with-AND-OR-and-NOT.md
        └── evidence/
            └── README.md
```

## About This Portfolio

This repository is a work in progress. It will be updated as I complete additional courses, practical labs, and projects in the Google Cybersecurity Professional Certificate.

Only work completed or reviewed will be marked as completed. Proposed actions will be labelled as recommendations, and hands-on skills will be described accurately.