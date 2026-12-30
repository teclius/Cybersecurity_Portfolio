# Practical Lab: Add and Manage Users with Linux Commands

**Programme:** Google Cybersecurity Professional Certificate  
**Course:** Tools of the Trade: Linux and SQL (Course 4)  
**Platform:** Google Skills / Qwiklabs  
**Activity:** Add and manage users with Linux commands  
**Environment:** Linux Bash shell  
**Completion status:** The supplied lab screen shows **4/4** tasks complete.  
**Lab account:** `analyst`

## Objective

Practise Linux user lifecycle and access administration: create an account, assign a primary group, transfer file ownership, add a supplementary group, and remove the account and its automatically created private group.

## Scenario

A new employee, `researcher9`, joins the Research department. The employee is assigned to the `research_team` primary group, takes ownership of a project file, is later added to the `sales_team` supplementary group, and is eventually removed when leaving the organisation.

## Task 1 — Add a user and set the primary group

Commands used:

    sudo useradd researcher9
    sudo usermod -g research_team researcher9

`useradd` creates the local user account. `usermod -g` sets the user's primary group to `research_team`.

**Troubleshooting:** The first `usermod` attempt used the group and username in the wrong order and returned `user 'research_team' does not exist`. The corrected syntax places the group after `-g` and the username last: `sudo usermod -g research_team researcher9`. An additional typo, `usermode`, was also corrected to `usermod`.

## Task 2 — Assign file ownership

Commands used:

    cd /home/researcher2/projects
    ls
    sudo chown researcher9 /home/researcher2/projects/project_r.txt

`chown` changes the owner of `project_r.txt` to `researcher9`. This changes file ownership; it does not itself change the file's permission bits.

## Task 3 — Add a supplementary group

Command used:

    sudo usermod -a -G sales_team researcher9

The `-a` option appends a supplementary group rather than replacing the existing supplementary group list. `-G` specifies supplementary groups. The employee's primary group remains `research_team`.

## Task 4 — Delete the user and clean up the private group

Commands used:

    sudo userdel researcher9
    sudo groupdel researcher9

The `userdel` command returned the expected message that the `researcher9` group was not removed because it was not the user's primary group. The lab explains that `useradd` creates a same-name private group by default; after deleting the account, the remaining group can be removed separately with `groupdel`.

**Important operational note:** `userdel researcher9` without `-r` does not remove the user's home directory. Also, files owned by the deleted account outside its home directory may remain on disk with the account's numeric UID as owner. Account deletion and file ownership cleanup are separate administrative tasks; review retained files and business records before removing or transferring them.

## Commands and concepts practised

| Command | Purpose |
|---|---|
| `useradd` | Create a local user account |
| `usermod -g` | Set the primary group |
| `usermod -a -G` | Append a supplementary group |
| `chown` | Change file ownership |
| `userdel` | Delete a user account |
| `groupdel` | Delete a group |
| `sudo` | Run an administrative command with elevated privileges |

## Cybersecurity relevance

User lifecycle management is a core part of identity and access management (IAM). Organisations need controlled processes for provisioning accounts, assigning access based on job responsibilities, changing access when roles change, and promptly deprovisioning accounts when staff leave.

This lab demonstrates the relationship between authentication (establishing which account is acting) and authorisation (controlling what that account can access). The use of primary and supplementary groups supports role-based access organisation, while file ownership determines the account associated with owner-level file permissions.

## Evidence and accuracy

**Google Skills completion evidence — 4/4 tasks completed**

![Google Skills screenshot showing the Add and manage users with Linux commands activity completed at 4/4](evidence/manage-users-linux-completed.webp)

[Open the full-size completion screenshot](evidence/manage-users-linux-completed.webp).

- The terminal history shows the corrected commands used across the four tasks.
- The screenshot shows the activity title, **4/4** progress indicator, and the green completion confirmation for deleting `researcher9`.
- The terminal history does not include a separate post-change `id researcher9`, `getent group`, or `ls -l` verification output; no such verification is claimed here.

This is an introductory course lab in a training environment, not a production identity-management change.
