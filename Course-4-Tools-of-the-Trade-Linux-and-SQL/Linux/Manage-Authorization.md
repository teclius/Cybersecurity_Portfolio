# Practical Lab: Manage Authorization in Linux

**Programme:** Google Cybersecurity Professional Certificate  
**Course:** Tools of the Trade: Linux and SQL (Course 4)  
**Platform:** Google Skills / Qwiklabs  
**Activity:** Manage authorization  
**Environment:** Linux Bash shell  
**Completion status:** Completed — Google Skills displayed **4/4** activities complete.  
**Completion date shown in lab environment:** 30 December 2026

## Objective

Review file and directory permissions in `/home/researcher2/projects`, identify permissions that grant unnecessary access, and apply least-privilege access settings with Linux `chmod` commands.

The lab account was `researcher2`, a member of the `research_team` group.

## Initial inspection

    pwd
    ls
    cd projects
    ls -la

The `ls -la` command lists ordinary and hidden files, including permission strings, owners, and group owners. The hidden file was `.project_x.txt`, and the group owner shown for the project files was `research_team`.

## Permission changes performed

### 1. Remove write access for other users on `project_k.txt`

    chmod o-w project_k.txt

This removes write permission from the `other` class while leaving user and group permissions unchanged.

Expected final mode: `-rw-rw-r--` (octal `664`).

### 2. Restrict group access to `project_m.txt`

    chmod g-r project_m.txt

The initial group permission was read-only, with no group write permission. Removing group read access therefore leaves the group with no permissions. The `other` class also had no permissions.

Expected final mode: `-rw-------` (octal `600`).

### 3. Make the archived hidden file read-only for the owner and group

    chmod g-w .project_x.txt
    chmod u-w .project_x.txt
    chmod 440 .project_x.txt

The first two commands remove group and user write access. The final numeric command sets read-only access for the owner and group and no access for others.

Expected final mode: `-r--r-----` (octal `440`).

### 4. Remove group execute access from the `drafts` directory

Run this command from the parent `projects` directory:

    chmod g-x drafts

This removes the group's execute/traverse permission. The owner retains full access, while group and other users have no permissions.

Expected final mode: `drwx------` (octal `700`).

## Verification commands

    ls -la
    ls -ld drafts

The expected final permission states are:

| Item | Expected mode | Meaning |
|---|---|---|
| `project_k.txt` | `664` | Owner and group can read/write; others can read |
| `project_m.txt` | `600` | Only the owner can read/write |
| `.project_x.txt` | `440` | Owner and group can read; nobody can write |
| `drafts/` | `700` | Only the owner can access the directory |

The lab interface showed **4/4** activities complete. The screenshot evidence should be uploaded to this lab's `evidence/` folder as `manage-authorization-completed.webp`.

## Troubleshooting and learning notes

A few command-entry errors occurred during the activity:

- `chmod u-w, g-w` failed because the symbolic permission clauses were separated incorrectly. The valid combined form would be `chmod u-w,g-w .project_x.txt`; the numeric command `chmod 440 .project_x.txt` was also used to set the exact intended permissions.
- `chmod g-x` failed because no target was supplied. A `chmod` command must specify the file or directory to change.
- Attempts to change `drafts` while inside that directory, or from the home directory without a path, used the wrong target path. Returning to `/home/researcher2/projects` and running `chmod g-x drafts` applied the change to the correct directory.
- The command `ls -la` is useful for checking hidden files and inspecting permission strings.

## Cybersecurity relevance

This exercise demonstrates introductory Linux authorization management and the principle of least privilege. Restricting unnecessary read, write, and execute permissions reduces the opportunity for users to view, alter, or traverse resources beyond their role.

The lab demonstrates basic permission configuration. It does not represent a full production access-control review or prove that permissions on a live organisational system have been independently audited.

## Evidence

- **Completion screenshot:** upload as `evidence/manage-authorization-completed.webp`.
- **Lab completion:** Google Skills activity indicator displayed `4 / 4`.
- **Command record:** Bash commands and corrections documented in this file.