# Practical Lab: Get Help in the Command Line

**Programme:** Google Cybersecurity Professional Certificate  
**Course:** Tools of the Trade: Linux and SQL (Course 4)  
**Platform:** Google Skills / Qwiklabs  
**Activity:** Get help in the command line  
**Environment:** Linux Bash shell  
**Completion indicator supplied:** **4/4**

## Objective

Practise using Linux's built-in documentation and search utilities to understand commands, inspect command options, compare similar utilities, and identify an appropriate command for a task.

## Task 1 — Learn more about commands

### Get a short description with `whatis`

Command used:

    whatis cat

The returned description began with **“concatenate files”**, which is the requested first two words.

### Read the manual page with `man`

Command used:

    man cat

The manual page explains the purpose, syntax, description, and options for `cat`.

Useful options include:

- `-n` / `--number`: number all output lines.
- `-b` / `--number-nonblank`: number only nonempty output lines.

Example:

    cat -n notes.txt

### Search for a command by purpose with `apropos`

Command used:

    apropos -a first part file

The search returned `head`, which displays the beginning (first part) of a file.

## Task 2 — Explore the `useradd` command

Command used:

    man useradd

The manual page documents account creation options. The `-e` / `--expiredate` option sets the date on which an account is disabled. The date format is `YYYY-MM-DD`.

Example:

    sudo useradd -e 2027-06-30 temporary_user

This example illustrates the syntax; the date is an example, not a configured account in this lab.

## Task 3 — Compare `rm` and `rmdir`

Commands used:

    whatis rm
    whatis rmdir

The descriptions distinguish the commands:

| Command | Purpose |
|---|---|
| `rm` | Removes files; with appropriate options, it can also remove directories |
| `rmdir` | Removes empty directories only |

This difference matters when choosing a safe command for file-system cleanup.

## Task 4 — Identify the command to create a group

The lab asks for a command-search query using the keywords **create**, **new**, and **group**.

The quoted query:

    apropos -a "create new group"

returned no match in the supplied terminal output because the full phrase was passed as one search expression. The lab's intended search form supplies the keywords separately:

    apropos -a create new group

The expected command is `groupadd`.

Example of the command that creates a group:

    sudo groupadd research_team

The terminal history provided for this write-up shows the quoted search returning no result; the expected command name comes from the lab instruction and answer choices. The final lab overview supplied shows **4/4**.

## Commands and concepts practised

| Command | Purpose |
|---|---|
| `whatis` | Display a one-line manual description |
| `man` | Open the detailed manual page |
| `apropos` | Search manual-page descriptions using keywords |
| `head` | Display the beginning of a file |
| `cat -n` | Display a file with all output lines numbered |
| `useradd -e` | Set an account expiration date when creating an account |
| `rm` | Remove files (and directories with appropriate options) |
| `rmdir` | Remove empty directories |
| `groupadd` | Create a group |

## Cybersecurity relevance

A security analyst does not need to memorise every Linux command or option. The ability to consult manual pages and search local documentation helps reduce guesswork, supports safer administration, and improves troubleshooting.

Knowing how to identify the right command is especially important when handling user accounts, groups, files, and system configuration. Checking the manual page before using an unfamiliar option can help prevent accidental changes.

## Evidence and accuracy

- The supplied activity overview indicates **4/4**.
- The terminal transcript directly shows the `whatis`, `man`, and `apropos` commands used during the activity.
- The Task 4 quoted `apropos` search returned no results. The corrected unquoted search syntax is documented above so the command can be reproduced.
### Completion screenshot

![Google Skills screenshot showing Get Help in the Command Line at 4/4 completion](evidence/get-help-command-line-completed.webp)

[Open the full-size completion screenshot](evidence/get-help-command-line-completed.webp).

This is an introductory training lab and documents command-line help skills practised in a lab environment.
