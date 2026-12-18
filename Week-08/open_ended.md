# Operating Systems Lab: Open-Ended Practice Lab
### Linux Administration, CPU Scheduling and Process Management

| | |
|---|---|
| **Course** | Operating Systems (Lab) |
| **Lab Type** | Open-Ended Practice Lab |
| **Suggested Time** | 3 to 4 hours (can be split over two sessions) |
| **Environment** | Any Linux system (Ubuntu / Fedora / Kali VM or WSL). A terminal is all you need. |

---

## 0. About This Lab

This lab is **open-ended**. Each task tells you *what* to achieve, not *which exact command* to type. Choose your own file names and data, pick your own commands, and **prove** every result with output.

The goal is to build speed, accuracy and confidence with everyday Linux administration and core OS concepts. By the end you should be able to work through problems like these on your own, without notes.

| Task | Topic |
|---|---|
| **1** | Building and managing a directory workspace |
| **2** | Searching, text processing and verification |
| **3** | Users, groups, permissions and ownership |
| **4** | CPU scheduling: FCFS and non-preemptive SJF |
| **5** | Disks, partitions, file systems and mounts |
| **6** | Process monitoring and priority control |
| **7** | Concept check: explain what you did |

### Ground Rules

1. Work only inside your own home directory. Do **not** delete or edit system files.
2. Commands that only *display* information (`lsblk`, `df`, `ps`, `findmnt`) are safe. Never format, repartition or unmount your real disks. Task 5 is an *inspection* task.
3. When a task says "verify", run a **second command** that proves the change worked.
4. Use `man <command>` or `<command> --help` when stuck. Learning to look things up is part of the skill.
5. Keep a log of your work. Run `script task1.log` before you begin and `exit` when finished (or take screenshots).

### What to Submit

- A log file or screenshots for each Linux task
- Your scheduling work for Task 4 (tables + Gantt charts, handwritten or typed)
- Your written answers to Task 7
- The completed self-assessment in Section 9

---

## Task 1: Build and Manage a Project Workspace

**Skills:** navigation, `mkdir`, file creation, `cp`, `mv`, `rm`, `wc`, `find`

### Scenario

You have joined a small software company as a junior system administrator. Your first job is to set up a shared project workspace on the Linux server.

**1.1** Display your current working directory. List everything in it, including hidden files, in long (detailed) format.

**1.2** Create a main directory `Project_Hub` containing **four subdirectories**:
`Design`, `Backend`, `Testing`, `Docs`.

**1.3** Create **four files**, each in a *different* subdirectory (for example `wireframes.txt`, `api_notes.txt`, `test_cases.txt`, `readme.txt`). Put **at least three lines** of realistic sample data in each.

> *Open-ended hint:* create files in at least two different ways (for example `echo`, `cat`, `printf`, or a text editor).

**1.4** Carry out each operation below and show proof:

| # | Operation |
|---|---|
| a | Display the contents of one file |
| b | Append a new line to a file **without overwriting** it, then display it again |
| c | Copy a file from `Design` into `Docs` |
| d | Make a backup copy of any file (for example with a `.bak` extension) |
| e | Move a file from `Docs` into `Testing` |
| f | Rename a file inside `Docs` |
| g | Search the whole `Project_Hub` tree for all `.txt` files |
| h | Show the number of **lines, words and characters** of one file |

### Task 1 Self-Check

- [ ] Can you explain the difference between copying, moving and renaming?
- [ ] Can you complete this task in under 12 minutes?

---

## Task 2: Search, Text Processing and Verification

**Skills:** `grep`, `head`, `tail`, `find`, `ls -S`, `tree`

Continue using `Project_Hub` from Task 1.

**2.1** Search for a particular word (for example `test` or `api`) inside **all** `.txt` files and display the matching lines **together with their file names**.

**2.2** Choose a file and display its **first four lines** and its **last two lines**.

**2.3** Across `Project_Hub`:
- identify any **empty** files (create one with `touch` if none exist);
- find and display the **largest** file.

**2.4** Display the whole directory structure as a tree, and verify that your final arrangement of files and directories is what you intended.

> *Think about it:* what if `tree` is not installed? Which other commands can show a directory structure?

### Task 2 Self-Check

- [ ] Can you show filenames **and** line numbers in `grep` output?
- [ ] Can you find files by size or by name using `find`?

---

## Task 3: Users, Groups, Permissions and Ownership

**Skills:** `id`, `groups`, `groupadd`, `usermod`, `chmod`, `chown`, `chgrp`, `ls -l`, `stat`

**3.1** Display your current user identity, your primary group and your supplementary groups. Then show the groups of **one other existing user** (ask your instructor which user to use, or use `root`).

**3.2** Create a new group named `DevTeam`. Add **one existing user your instructor tells you to use** into that group. Verify that the group exists and that the membership was updated.

> Hint: managing groups needs administrator rights (`sudo`).

**3.3** Permissions on a directory and a file:
- Set permission **750** on the `Backend` directory and verify.
- On one text file, apply permissions **600**, then **644**, then **400**, then **755**, one at a time. **Verify after each change.**
- For each mode, write down its `rwx` form **and** who can read, write or execute.

**3.4** Display the **owner and group** of every file inside `Project_Hub`.

**3.5** Change the **group ownership** of one file to `DevTeam` and verify the result.

### Task 3 Self-Check

- [ ] Can you convert between octal (`640`) and symbolic (`rw-r-----`) forms in your head?
- [ ] What does `x` mean on a directory?
- [ ] Did you verify every `chmod` and `chgrp` with `ls -l`?

---

## Task 4: CPU Scheduling (FCFS and Non-Preemptive SJF)

**This task is done on paper (or in a text editor or spreadsheet). No programming is required.**

### Formulas You Must Know

```
Completion Time (CT)   = time at which the process finishes
Turnaround Time (TAT)  = CT - Arrival Time
Waiting Time (WT)      = TAT - Burst Time
Average WT             = (sum of all WT) / number of processes
Average TAT            = (sum of all TAT) / number of processes
```

### Method Reminder

- **FCFS (First Come First Served):** run processes strictly in order of arrival.
- **Non-preemptive SJF (Shortest Job First):** every time the CPU becomes free, look only at the processes that have **already arrived** and pick the one with the **smallest burst time**. Once it starts, it runs to completion. If nobody has arrived yet, the CPU idles until the next arrival.
- If two candidates have the same burst time, pick the one that arrived earlier.

### Practice Set A (do this first)

| Process | Arrival Time | Burst Time |
|---|---|---|
| P1 | 0 | 6 |
| P2 | 2 | 4 |
| P3 | 3 | 1 |
| P4 | 5 | 7 |
| P5 | 6 | 2 |
| P6 | 8 | 3 |

**For FCFS:**
1. Write the execution order and draw the **Gantt chart**.
2. Calculate the **Waiting Time** and **Turnaround Time** of each process.
3. Identify the process with the **maximum** Turnaround Time.
4. Calculate the **Average Waiting Time**.

**For non-preemptive SJF:**
5. At every scheduling decision, write down *which processes are available* and *why you picked the one you did*.
6. Draw the Gantt chart and give the **Completion Time** of every process.
7. Calculate the Waiting Time and Turnaround Time of each process.
8. Identify the process with the **minimum** Waiting Time and calculate the Average Waiting Time.

**Compare:**
9. Calculate the **difference** between the average waiting times of FCFS and SJF.
10. Decide which algorithm is better for this workload using **both** Average WT and Average TAT. Justify in 2 to 3 sentences.

Use this table as a template for each algorithm:

| Process | Arrival | Burst | Start | Completion | Turnaround | Waiting |
|---|---|---|---|---|---|---|
| P1 | | | | | | |
| P2 | | | | | | |
| P3 | | | | | | |
| P4 | | | | | | |
| P5 | | | | | | |
| P6 | | | | | | |
| **Average** | | | | | | |

### Practice Set B (no template, solve it fully by yourself)

| Process | Arrival Time | Burst Time |
|---|---|---|
| P1 | 0 | 7 |
| P2 | 1 | 3 |
| P3 | 2 | 4 |
| P4 | 4 | 1 |
| P5 | 5 | 5 |

### Practice Set C (design your own)

Create your **own** workload of 5 or 6 processes that includes:
- a moment where the CPU is **idle** at the start (first arrival is not at time 0), and
- two processes with the **same burst time**.

Solve it, then swap with a classmate and cross-check each other's answers.

### Optional: Verify with a Tiny Script

Write a short Python or Bash script that computes CT, TAT and WT for both algorithms and compare it with your paper answers.

### Answer Key (for self-checking only, solve first!)

<details>
<summary>Click to reveal answers for Set A and Set B</summary>

**Set A: FCFS**

Order: P1 → P2 → P3 → P4 → P5 → P6
Gantt: `| P1 (0-6) | P2 (6-10) | P3 (10-11) | P4 (11-18) | P5 (18-20) | P6 (20-23) |`

| Process | CT | TAT | WT |
|---|---|---|---|
| P1 | 6 | 6 | 0 |
| P2 | 10 | 8 | 4 |
| P3 | 11 | 8 | 7 |
| P4 | 18 | 13 | 6 |
| P5 | 20 | 14 | 12 |
| P6 | 23 | 15 | 12 |

Max TAT: **P6 (15)**. Average WT = 41/6 = **6.83**. Average TAT = 64/6 = **10.67**.

**Set A: Non-Preemptive SJF**

Order: P1 → P3 → P5 → P6 → P2 → P4
Gantt: `| P1 (0-6) | P3 (6-7) | P5 (7-9) | P6 (9-12) | P2 (12-16) | P4 (16-23) |`

| Process | CT | TAT | WT |
|---|---|---|---|
| P1 | 6 | 6 | 0 |
| P2 | 16 | 14 | 10 |
| P3 | 7 | 4 | 3 |
| P4 | 23 | 18 | 11 |
| P5 | 9 | 3 | 1 |
| P6 | 12 | 4 | 1 |

Min WT: **P1 (0)**. Average WT = 26/6 = **4.33**. Average TAT = 49/6 = **8.17**.

**Set A: Comparison**

Difference in average WT = 6.83 - 4.33 = **2.50**. **SJF performs better** (lower average WT *and* lower average TAT).

**Set B final results**

| | FCFS | SJF |
|---|---|---|
| Average WT | 6.8 | 5.8 |
| Average TAT | 10.8 | 9.8 |

SJF order for Set B: P1 → P4 → P2 → P3 → P5. Difference in average WT = **1.0**. SJF is better.

</details>

### Task 4 Self-Check

- [ ] Did you make sure the CPU is never given to a process that has not arrived yet?
- [ ] Does `WT = TAT - BT` hold for every row?
- [ ] Can you solve one full 6-process comparison in about 15 minutes?
- [ ] Can you explain **why** SJF usually gives a lower average waiting time?

---

## Task 5: Disks, Partitions, File Systems and Mounts

**Skills:** `lsblk`, `blkid`, `df`, `mount`, `findmnt`

> **Safety first:** this task only *inspects* your system. Do not format, partition or unmount real disks.

**5.1** Display the available **disk devices** and identify their partitions and sizes.

**5.2** Identify the **file-system type** (ext4, xfs, vfat, ...) and **label** of each available partition.

**5.3** Pick **one** partition and display its **UUID**. Then confirm that same partition's details using a **second, different command**.

**5.4** Identify all currently **mounted** partitions and the directory path each one is mounted on.

**5.5** Display the **total, used and available** space of every mounted file system in human-readable form. Identify the file system with the **highest percentage of usage**.

> Tip: can you sort the output of `df` by the usage column?

**5.6** List the mounted file systems with their **source devices** and **mount points**.

**5.7** Choose **one** mounted file system and inspect its **mount options**. State clearly whether it is mounted **read-only (`ro`)** or **read-write (`rw`)**.

### Optional Challenge (for strong students, **VM only**, with instructor permission)

Practice the full mount workflow without touching real disks, using a **loop file**: create a small file (about 50 MB), attach it as a loop device, create a file system on it, mount it on a directory, check it with `df` and `findmnt`, then unmount and clean up.

### Task 5 Self-Check

- [ ] Can you tell what `lsblk`, `blkid`, `df` and `findmnt` each show?
- [ ] Can you tell whether a file system is `ro` or `rw` within seconds?

---

## Task 6: Process Monitoring and Priority Control

**Skills:** `ps`, `top`, `nice`, `renice`, `kill`, `pgrep`

> Use `renice` and `kill` **only on a process you created yourself.**

**6.1** Display all running processes in **detailed (full) format** and note the **PIDs** of a few of them.

**6.2** Identify the process that is using the **most memory**. Display its **PID and memory usage**.

**6.3** Start a harmless background process (for example `sleep 600 &`). Then:
1. Display its **PID, priority (PRI) and nice (NI)** values.
2. **Change its nice value** (for example to 10).
3. Display the values again to confirm the change.
4. **Terminate** the process.
5. **Verify** that it is no longer running.

**6.4** Run **two** background processes at different nice values (for example `0` and `15`) and describe what the difference means for scheduling.

> *Think about it:* Why can an ordinary user *increase* a nice value but not *decrease* it?

### Task 6 Self-Check

- [ ] Can you do 6.3 completely from memory?
- [ ] Can you explain what a higher nice value means?

---

## Task 7: Concept Check (Explain What You Did)

Being able to *explain* a command is as important as typing it. Practice answering these **aloud**, in 2 to 3 sentences each. Work with a partner who asks you the questions in random order, and who may also ask you to **demonstrate** a command.

**A. Files and text**

1. Absolute path vs relative path?
2. `cp` vs `mv`?
3. `>` vs `>>`?
4. What do `-l` and `-a` do in `ls`?
5. What do `wc -l`, `-w` and `-c` count?
6. How does `grep` search many files? How do you show the file name?
7. What makes a file hidden in Linux?
8. `find` vs `grep`?

**B. Users and permissions**

9. Primary group vs supplementary group?
10. Which files store user accounts and groups?
11. Why do we use `sudo`?
12. Explain `rwx` for owner, group and others.
13. Convert `rw-r--r--` to octal. Convert `750` to `rwx` form.
14. What does `x` mean on a directory?
15. `chmod` vs `chown` vs `chgrp`?
16. Why is `777` dangerous?

**C. CPU scheduling**

17. Why is CPU scheduling needed?
18. Define arrival, burst, completion, turnaround and waiting time.
19. What is the **convoy effect** in FCFS?
20. What is the main drawback of SJF (**starvation**)?
21. Why does SJF minimize average waiting time?
22. Preemptive vs non-preemptive scheduling?

**D. Storage and processes**

23. What is a partition? What is a file system?
24. Name three Linux file-system types.
25. Why is a **UUID** better than a name like `/dev/sda1`?
26. What does **mounting** mean? What is a mount point?
27. `ro` vs `rw` mounts?
28. Process vs program? What is a **PID**?
29. What is the range of nice values, and does a lower value mean higher or lower priority?
30. `kill` vs `kill -9`? Name some process states.

### A Few Model Answers (to show the expected depth)

- **Q3:** `>` overwrites a file (or creates it); `>>` appends and keeps the existing data.
- **Q13:** `rw-r--r--` = 110 100 100 = **644**. `750` = `rwxr-x---`.
- **Q14:** On a directory, `x` lets you enter it (`cd`) and access items inside it.
- **Q19:** The convoy effect is when one long process makes many short ones wait behind it, increasing average waiting time.
- **Q25:** A UUID stays the same even when device names change (for example, when disks are plugged in a different order), so mounts stay reliable.
- **Q29:** Nice values range from -20 to 19. **Lower nice = higher priority.**

### Tips for Explaining

- Answer the question asked, directly, then stop.
- If you don't know, say what you *do* know about it. Do not guess wildly.
- Know the **why** behind every command, not just the command.

---

## Section 8: Quick Reference (look up only if stuck, then try to stop using it)

This is a *category* guide, not an answer sheet. Use `man` to learn the options.

| Need | Commands to explore |
|---|---|
| Where am I / list files | `pwd`, `ls` (`-l`, `-a`, `-R`) |
| Create dirs / files | `mkdir` (`-p`), `touch`, `echo`, `cat`, `printf` |
| View / append | `cat`, `less`, `>>`, `tee -a` |
| Copy / move / rename | `cp`, `mv` |
| Count | `wc` |
| Search files | `find` (`-name`, `-empty`, `-size`) |
| Search text | `grep` (`-r`, `-n`, `-H`, `-i`) |
| Head / tail | `head -n`, `tail -n` |
| Largest file | `ls -S`, `du`, `sort` |
| Directory tree | `tree`, `ls -R`, `find` |
| Identity / groups | `whoami`, `id`, `groups` |
| Create group / add user | `groupadd`, `usermod -aG`, `getent group` |
| Permissions | `chmod`, `ls -l`, `stat` |
| Ownership | `chown`, `chgrp` |
| Disks / partitions | `lsblk` (`-f`), `fdisk -l`, `blkid` |
| Space usage | `df` (`-h`, `-T`), `du` |
| Mounts | `mount`, `findmnt`, `/proc/mounts` |
| Processes | `ps` (`aux`, `-ef`, `-l`), `top`, `pgrep` |
| Priority | `nice`, `renice`, `ps -o pid,pri,ni,cmd` |
| Terminate | `kill`, `pkill` |

---

## Section 9: Self-Assessment

Rate yourself honestly on each task: **1 = need help, 2 = okay, 3 = confident.**

| Area | Tasks 1-2 | Task 3 | Task 4 | Tasks 5-6 | Task 7 |
|---|---|---|---|---|---|
| **Syntax:** commands typed correctly, correct options | | | n/a | | n/a |
| **Correctness:** output is what the task asked for | | | | | |
| **Logic:** sensible approach, verification done | | | | | |
| **Completeness:** every sub-task attempted and shown | | | | | |
| **Understanding:** can explain it clearly and accurately | | | | | |

**Wherever you scored 1 or 2, repeat that task** with new names and new data, and try to finish faster.

### Final Readiness Checklist

- [ ] I can complete Tasks 1 and 2 without notes in about 20 minutes.
- [ ] I can complete Task 3 without notes in about 15 minutes.
- [ ] I can solve a 6-process FCFS + SJF comparison correctly in about 15 minutes.
- [ ] I can complete Tasks 5 and 6 without notes in about 25 minutes.
- [ ] I can explain every command I used and answer most concept-check questions confidently.
- [ ] I verify every change before moving to the next step.

---

**Happy practicing, and remember: repetition with new data is what builds speed and confidence.**
