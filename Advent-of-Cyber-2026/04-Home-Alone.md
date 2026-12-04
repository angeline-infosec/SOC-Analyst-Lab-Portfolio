# [/home Alone](https://tryhackme.com/room/linuxcli-aoc2026-h0bct7wopg) - TryHackMe

Platform: ![TryHackMe](https://img.shields.io/badge/TryHackMe-1abc9c?style=flat-square) | **Event:** Advent of Cyber 2026 | **Topic:** Linux CLI basics, system enumeration and reading a script

## Scenario

With Wareville deserted, McSkidy spends the day on the least glamorous job in security, an inventory. If she is going to defend the town alone, she needs to know what is plugged in, what is running and what could be weaponised. She walks the Wareville Data Centre one machine at a time and records everything in her SOC inventory. In the back corner she finds an old, dusty test machine nobody has touched in a long time. She still has the login, though she cannot remember from when.

> A SOC inventory (most commonly called a SOC asset inventory) is a detailed, up-to-date list of all the systems, data and security tools that a Security Operations Center monitors and protects. Put simply, you can't defend what you don't know exists.

## Learning Objectives

- Move around a Linux file system
- Read the contents of a file from the terminal
- Check basic system information

## Task 1: Introduction

The room sets up the story above and explains the goal: treat the unknown machine the way an analyst treats any unfamiliar host, by working out where you are, what is on it and what it is doing. There are no questions in this task.

I connected through the split-screen view in the room, which logs you in automatically. The room says you can also connect over SSH through the VPN using the provided credentials.

## Task 2: Old Ghosts

### Where am I and what is here

The first thing to do on a machine you do not recognise is get oriented.

| Command | What it does | What I saw |
|---|---|---|
| `pwd` | "Print working directory". Shows exactly where you are in the file system. It has no beginner-relevant flags and you will use it constantly. | `/home/mcskidy` |
| `ls` | Lists the contents of a directory. `ls -l` adds permissions, size and last-modified date, and `ls -a` also shows hidden files (names starting with a dot). | `notes.txt` |

### Who and what is this machine

| Command | What it does | What I saw |
|---|---|---|
| `whoami` | Shows which user you are logged in as. Handy on any machine you did not set up. | `mcskidy` |
| `hostname` | Prints the name the machine has been given on the network. | `ECTO1-WEB` |
| `uptime -p` | Shows how long the system has been running since its last boot. `-p` ("pretty") gives a plain-English version. Plain `uptime` also shows logged-in users and load. | `up 397 days, 16 hours, 51 minutes` |

A default shell prompt looks like `[username@hostname directory]$`, although it can be customised. That is why the prompt `mcskidy@ECTO1-WEB:~$` already answers `whoami` and `hostname`. The `~` means the home directory.

The hostname rings a bell for McSkidy, and an uptime of over a year means the machine has been running unattended the whole time.

### Reading the old note

`cat` ("concatenate") prints the whole contents of a file to the terminal. It is the simplest way to read a short file. For longer files, `less` lets you scroll.

```shell-session
mcskidy@ECTO1-WEB:~$ cat notes.txt
```

<img width="747" height="872" alt="image" src="PASTE_SCREENSHOT_LINK_HERE" />

The notes are McSkidy's own development log from November 2025. Reading them in order:

- **2025-11-02:** starting development, still needs a name.
- **2025-11-09:** branching is horrible, might need regex, "ELIZA" and "TECHNO" were rejected as names.
- **2025-11-15:** the project does something but she is not sure what, and she settles on the name ECTO1.
- **2025-11-16:** a grocery list (milk, potatoes, eggs, candy) with a TODO to use a real grocery app.
- **2025-11-30:** "leaving everything running before the holidays", "hope nothing breaks" and the TODO **add guardrails**.

So the machine is McSkidy's own project, started and then forgotten after last year's incident. The last TODO (add guardrails) never got done, and the "might need to use regex" line is a hint for later.

### Quick system check

| Command | What it does | What I saw |
|---|---|---|
| `lsb_release -a` | Prints details about the installed Linux distribution. `-a` means show all available info. | Ubuntu 24.04.4 LTS (noble) |
| `free -h` | Shows memory (RAM) usage. `-h` means human-readable units like Mi and Gi instead of raw bytes. | 435Mi total, 282Mi used, no swap |
| `df -h` | Shows disk usage, also with `-h` for friendly units. | `/dev/root` 20G, 17G used, 88% full |

The machine is small and the disk is nearly full. McSkidy puts that down to forgetting to automate log rotation, which is a normal reason for a disk to fill up on a server nobody maintains.

### Checking running services

`systemctl status` shows the state of the whole system when run with no parameters, and `systemctl status <service>` shows whether one specific background service is running and since when. If the output opens in a scrollable view, press `q` to get back to the prompt.

```shell-session
mcskidy@ECTO1-WEB:~$ systemctl status
mcskidy@ECTO1-WEB:~$ systemctl status apache2
```

Key points from the output:

- The overall state is **degraded**, with **1 failed unit** out of 421 loaded.
- `apache2` is **active (running)** and has been since the machine booted. A web server has been up the whole time on a machine nobody watched.

### Finding the ghost

Apache's default web content lives under `/var/www/`, so that is the natural place to look for whatever this server is serving.

`cd` ("change directory") moves you into another folder.

```shell-session
mcskidy@ECTO1-WEB:~$ cd /var/www/
mcskidy@ECTO1-WEB:/var/www$ ls
ecto1  html
mcskidy@ECTO1-WEB:/var/www$ cd ecto1
mcskidy@ECTO1-WEB:/var/www/ecto1$ ls
call-ecto1.sh  index.html  quotes.txt
```

I got stuck here for a while because I kept typing `cd ectol` (a lowercase L) instead of `cd ecto1` (the number one). If `cd` says the directory does not exist, check for lookalike characters first. It is the same idea as the lookalike domains in Gone Phishing.

The folder holds three files: an HTML page, a text file and a script. I did not fully understand `quotes.txt` at first. Going by the script below, it is the list the script draws its random replies from.

Bash scripts are files with a series of commands in them. They use the `.sh` extension, often show in green in terminals and have the execute permission set. `call-ecto1.sh` is not a web page, so it was worth reading.

### Reading the script

The pipe character `|` sends the output of one command into the next. Here, `cat` prints the file and `less` receives it, so you can scroll with the arrow keys and leave with `q`.

```shell-session
mcskidy@ECTO1-WEB:/var/www/ecto1$ cat call-ecto1.sh | less
```

What the script shows:

- It is described in its own header comment as a dual CLI/CGI script, meaning it can run from the command line or be called by the web server.
- It reads replies from `/var/www/ecto1/quotes.txt` and picks one at random.
- It lowercases whatever you type and checks it against a list of keywords (`secret`, `code`, `password`, `christmas`, `xmas`, `santa`, `holiday`, `winter`). If any of them match, it prints the flag.
- There is no real AI in it. As McSkidy says, it is only pattern matching on keywords, which is what her "might need to use regex" note was about.

**What is the secret revealed in the script file?**

`THM{m3rry_chr1stm4s_mcsk1dy}` **(hide)**

## Task 3: Epilogue

McSkidy finishes filling in the machine details and heads off to set up defences. The room points to these for more practice:

- [Linux Fundamentals (Pt1)](https://tryhackme.com/room/linuxfundamentalspart1)
- [Operating Systems: Introduction](https://tryhackme.com/room/operatingsystemsintroduction)

## Command Cheat Sheet

| Goal | Command |
|---|---|
| Where am I | `pwd` |
| What is in this folder | `ls`, `ls -l`, `ls -a` |
| Move to a folder | `cd <path>` |
| Who am I / what machine is this | `whoami`, `hostname` |
| How long has it been up | `uptime -p` |
| Which OS and version | `lsb_release -a` |
| Memory and disk | `free -h`, `df -h` |
| Is a service running | `systemctl status <service>` |
| Read a short file | `cat <file>` |
| Read a long file and scroll | `cat <file> \| less` (quit with `q`) |

## Key Takeaways

- On any unfamiliar machine, start with `pwd`, `ls`, `whoami` and `hostname` to find out where you are and who you are.
- `uptime`, `free -h`, `df -h` and `systemctl status` give a fast health check. A machine that has been up for a year, has a nearly full disk and a degraded state is a sign nobody has been maintaining it.
- A forgotten machine with a service still running is a real exposure. It stays reachable and unpatched, and nobody is monitoring it. That is the reason SOC teams keep an asset inventory.
- Read scripts before trusting them. This one held a secret in plain text and released it to anyone who typed a trigger word. This point is my own inference from the script, not the room's wording.
- Small typing mistakes such as `ectol` for `ecto1` cost real time. Use tab completion where it is available.




---
<img width="925" height="865" alt="image" src="https://github.com/user-attachments/assets/f79d46d9-8e95-4dff-ac0f-c228436a8c1a" />

<img width="938" height="870" alt="image" src="https://github.com/user-attachments/assets/bce84087-0477-400a-b621-dc7a2bf1d50e" />
