# Practical Lab: Manage Files with Linux Commands

**Course:** Tools of the Trade: Linux and SQL (Course 4 of the Google Cybersecurity Professional Certificate)  
**Platform:** Google Skills / Qwiklabs  
**Environment:** Linux Bash shell  
**Activity:** Manage files with Linux commands  
**Lab status:** User-provided task feedback indicates all six tasks were completed.

## Objective

Practise basic Linux Bash commands to create and remove directories, navigate the file system, move and remove files, create a text file, and edit the file using the Nano text editor.

## Tasks and Commands

### Task 1 — Create a directory

**Objective:** Create a `logs` directory under `/home/analyst` and list the directory contents.

Commands shown in the terminal history:

```bash
pwd
mkdir logs
ls
```

The initial typo `mkdr logs` returned `command not found`. The command was corrected to `mkdir logs`.

Expected listing after creation:

```text
logs  notes  reports  temp
```

### Task 2 — Remove a directory

**Objective:** Remove the `temp` directory under `/home/analyst`.

Commands shown:

```bash
rm temp
rmdir temp
ls
```

The attempt to use `rm temp` returned an error because `temp` was a directory. The directory was then removed with `rmdir temp`.

Expected listing after removal:

```text
logs  notes  reports
```

### Task 3 — Move a file

**Objective:** Move `Q3patches.txt` from the `notes` directory to the `reports` directory.

Commands shown:

```bash
cd notes
ls
mv Q3patches.txt /home/analyst/reports
ls
cd
ls
cd reports
ls
```

The first attempt to enter `report` returned `No such file or directory`. The correct directory name was `reports`.

Expected contents of `/home/analyst/reports`:

```text
Q1patches.txt  Q2patches.txt  Q3patches.txt
```

### Task 4 — Remove a file

**Objective:** Remove `tempnotes.txt` from `/home/analyst/notes` and confirm that the directory is empty.

Command specified by the lab task:

```bash
rm /home/analyst/notes/tempnotes.txt
ls /home/analyst/notes
```

The lab task feedback supplied with the activity states that the file was removed successfully.

### Task 5 — Create a new file

**Objective:** Create an empty file named `tasks.txt` in `/home/analyst/notes`.

Command specified by the lab task:

```bash
touch /home/analyst/notes/tasks.txt
ls /home/analyst/notes
```

Expected listing:

```text
tasks.txt
```

The lab task feedback supplied with the activity states that the file was created successfully.

### Task 6 — Edit a file with Nano

**Objective:** Open `tasks.txt` in Nano and add the task summary.

Command specified by the lab task:

```bash
nano /home/analyst/notes/tasks.txt
```

Text added in the Nano editor:

```text
Completed tasks

1. Managed file structure in /home/analyst
```

The lab instructions specify exiting Nano with `Ctrl+X`, confirming save with `Y`, and pressing `Enter` to confirm the filename. They then direct the learner to clear the terminal and display the saved file:

```bash
clear
cat /home/analyst/notes/tasks.txt
```

The supplied terminal capture showed the text in the Nano editor. The task feedback supplied with the activity states that the correct text was added to the file.

## Commands Practised

| Command | Purpose in this lab |
|---|---|
| `pwd` | Display the current working directory |
| `ls` | List files and directories |
| `mkdir` | Create a directory |
| `rm` | Remove a file |
| `rmdir` | Remove an empty directory |
| `cd` | Change the current directory; running `cd` without a path returns to the user's home directory |
| `mv` | Move a file to another directory |
| `touch` | Create an empty file |
| `nano` | Open a text file in the Nano editor |
| `clear` | Clear the terminal display |
| `cat` | Display the contents of a file |

## Troubleshooting Notes

This lab included three useful command-line corrections:

1. `mkdr` was not a recognised command; the correct command is `mkdir`.
2. `rm temp` did not remove the directory; `rmdir temp` was used to remove the empty directory.
3. `cd report` failed because the actual directory was named `reports`; using the exact directory name resolved the issue.

These corrections illustrate the importance of checking command spelling, understanding the difference between file and directory operations, and using exact path names.

## Relevance to Cybersecurity

Linux command-line skills are useful in technical environments where analysts navigate directories, inspect files, organise notes and reports, and work with system information. This lab provides introductory file-management practice. It does not demonstrate advanced Linux administration, file-permission configuration, log analysis, or security-tool operation.

## Evidence and Verification

The terminal command history and the Google Skills task feedback were supplied during the learning session. The screenshots should be added to an `evidence/` subfolder if retained.

*Accuracy note: The command history shared in the conversation visibly shows Tasks 1–3 and a Nano editor view. The user-provided lab task feedback states that Tasks 4–6 were completed; the full command sequence for those final tasks was not included in the pasted terminal history.*
