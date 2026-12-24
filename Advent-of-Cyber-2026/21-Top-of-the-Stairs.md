# [Top of the Stairs](https://tryhackme.com/room/privilegeescalation-aoc2026-2owxuuuvpt) - TryHackMe

**Platform:** ![TryHackMe](https://img.shields.io/badge/TryHackMe-1abc9c?style=flat-square) | **Event:** Advent of Cyber 2026 | **Topic:** Linux privilege escalation, SUID, CVE-2025-32463 (sudo chroot flaw)

## Scenario

Techo has gone rogue. He has taken root on a grid relay box called `techo-relay`, the same box the GET Bandits used during the town-wide blackout, and he is threatening to use it again. Echo already got me a foothold on the box: a working login for a low-privilege account called `bandit-hunter`. A login is not the same as owning the machine, so my job in this room was to climb from that ordinary account all the way up to root and lock Techo out for good.

This was genuinely the hardest room I've done so far in this event. Not because the steps were hard, but because the explanation of *why* the exploit works took me a few re-reads to really sink in. So this write-up spends more time than usual explaining things in plain terms, the way I'd prefer it explained to me.

## Learning Objectives

- What privilege escalation actually is, and why a foothold isn't the same as control
- How a normal, trusted Linux feature (SUID) can become a way in
- How to enumerate a machine properly before trying to exploit anything
- How CVE-2025-32463 lets an ordinary user become root through `sudo`
- How attackers actually go about looking up whether a version number is vulnerable

## Task 1: Getting In

I started the lab machine, grabbed its IP, turned on the VPN on my Kali VM, and connected over SSH with the credentials given to me:

- Username: `bandit-hunter`
- Password: `CatchMeIfYouCan`
- IP: `10.48.134.40`

```shell-session
ssh bandit-hunter@10.48.134.40
```

<img width="721" height="672" alt="image" src="https://github.com/user-attachments/assets/71d704ae-d761-4bd4-9afe-fdbce10c78d1" />

I got in straight away. This was just the foothold Echo set up for me, a normal shell as an ordinary user. The actual climb to root happens in the tasks after this one.

## Task 2: Why a Foothold Isn't the Same as Root

Before touching the box further, I needed to understand privilege escalation.

**Privilege escalation** is a security attack or flaw where a user or process gains higher or unauthorized permissions on a system or application than they were meant to have

That is, a foothold just means I can run commands as *some* account. Privilege escalation is the process of turning that into root, the account that can read, write, or run absolutely anything on the machine. If the account I escalate to is root on the same box, that's called **vertical** privilege escalation (climbing straight up). If instead I move sideways into a different ordinary account to get at files that account can see, that's **horizontal**. Stopping Techo needs the vertical kind, since the grid override is sitting behind root permissions.

**The SUID bit, explained simply:** normally when I run a program, it runs with my permissions. **SUID** (set user ID) is a special permission that flips that around: the program runs with the permissions of whoever *owns* the file instead. 

A classic, safe example is `/usr/bin/passwd`, which has to be owned by root because changing your password means briefly writing to a system file only root can touch.

```shell-session
bandit-hunter@techo-relay:/$ ls -la /usr/bin/passwd
```

<img width="620" height="52" alt="image" src="https://github.com/user-attachments/assets/2560af13-2434-4ce5-9c5e-31c86ba3704a" />


That lowercase `s` where you'd expect an `x` is the SUID bit. Since the file is owned by `root`, anyone who runs `passwd` briefly becomes root just long enough to do its one safe job. That's fine when the program only does the one thing it's supposed to. It stops being fine the moment a SUID program can be tricked into doing something else, because then whoever tricks it becomes root too.

This matters here because `sudo` itself is a SUID-root program. So a bug inside `sudo`'s own logic, not a random leftover file, is exactly the kind of thing that can hand out root. Two real examples of that happening: **PwnKit (CVE-2021-4034)**, a flaw in `pkexec` that had quietly existed since 2009 before anyone caught it, and **Baron Samedit (CVE-2021-3156)**, a flaw in how `sudo` parsed its own arguments that let almost any local user become root with no password. Techo's box is running a `sudo` version with a flaw in the same family, which is what the next task is about.

### Answers

* What is the all-powerful Linux account with user ID 0?

  root
  
* What command did Baron Samedit abuse?

  sudo

  
* The SUID bit makes a program run with the privileges of the file's ___.

  owner

  
* Climbing straight from an ordinary account to admin is called ___ privilege escalation.

  vertical

## Task 3: Finding the Weakness

I perform enumeration in this task. **Enumeration means extracting as much useful information as possible from a target to understand what is running, what resources are available, and what weaknesses might exist.**

Experienced attackers do this first; jumping straight to an exploit without understanding the target is how you waste time or trip an alarm.

The difference:

- Reconnaissance: Gathering general information about a target.
- Scanning: Identifying live systems, open ports, and running services.
- Enumeration: Extracting detailed information from the discovered systems and services.
  
Example:

|Stage	| What you discover |
|---|---|
|Reconnaissance |	Company domain, IP ranges, employee information. |
|Scanning | A server has ports 22, 80 and 445 open. |
|Enumeration	| The SMB service exposes shared folders and user accounts. |

First, who am I?

```shell-session
bandit-hunter@techo-relay:/$ whoami
bandit-hunter
bandit-hunter@techo-relay:/$ id
uid=1001(bandit-hunter) gid=1001(bandit-hunter) groups=1001(bandit-hunter)
```

<img width="676" height="202" alt="image" src="https://github.com/user-attachments/assets/7eda67f2-b760-4946-bb15-0e5382beb0fa" />

An ordinary account, UID 1001, no extra groups, and no `sudo` group. Normally that would mean `sudo` is a dead end for me. Keep that in mind, because it stops being true in a second.

Next, the version that this whole room hinges on:

```shell-session
bandit-hunter@techo-relay:/$ sudo --version
Sudoers policy plugin version 1.9.15p5
```

`1.9.15p5`. I looked this up (see the section below on how I did that) and confirmed it falls inside the range affected by **CVE-2025-32463**, a sudo flaw disclosed in mid-2025. CVE.org rates it 9.3/Critical, though NVD and Red Hat score it 7.8/High, since their scoring assumes the attacker already needs a local account, which I already have as `bandit-hunter`.

Then I checked what I'm actually allowed to run as root:

```shell-session
bandit-hunter@techo-relay:/$ sudo -l
[sudo] password for bandit-hunter:
Sorry, user bandit-hunter may not run sudo on techo-relay.
```

<img width="766" height="73" alt="image" src="https://github.com/user-attachments/assets/0c92981a-5928-44f3-bb71-3b1649ca102f" />

So I'm not in the sudoers file at all. On a patched box, that's game over for this route. Here, it doesn't matter, and understanding why is the actual point of this CVE.

### How CVE-2025-32463 works, in plain terms

`sudo` has an option called `--chroot` (short form `-R`) that's meant to let an *authorized* user run a command inside a fake root directory instead of the real filesystem. The bug is purely about ordering: sudo was resolving file paths inside that fake root **before** it checked whether the sudoers file actually allowed the request. It does the work first and asks for permission second.

So the trick is: I make my own fake root directory, and I drop a fake `/etc/nsswitch.conf` inside it. That file is normally what tells Linux where to look up users and passwords. My fake version points those lookups at a malicious shared library I wrote myself. Because sudo reads that fake config before it ever checks if `bandit-hunter` is allowed to use `sudo` at all, it ends up loading my library as root and running whatever code is inside it. The sudoers check never gets a chance to say no.

The fix for this is `sudo 1.9.17p1`, which reverted the ordering change and marked `--chroot` as deprecated entirely.

### How an attacker actually searches for this stuff

This is worth spelling out, since it's the step that turns "I found a version number" into "I know this is exploitable."

1. **Get the exact version.** A tool like `sudo --version` (or `dpkg -l | grep sudo`, or whatever the software's own version flag is) gives the precise number, not just "an old version of sudo."
2. **Search it against a vulnerability database.** The most reliable starting points are [NVD](https://nvd.nist.gov) (nvd.nist.gov) and [CVE.org](https://www.cve.org), since these are the primary, authoritative sources rather than someone's blog summarizing a CVE. A plain search like `sudo 1.9.15p5 CVE` on these sites, or even through a search engine pointed at them, usually surfaces the relevant CVE ID quickly.
3. **Read the actual advisory**, not just a headline. For sudo specifically, the vendor's own security advisories page (sudo.ws/security) spells out exactly which versions are affected and which option is abused. Vendor advisories like this, or a distro's own tracker (Ubuntu's, Red Hat's, Debian's), are far more reliable than a random tech blog.
4. **Check the CVSS score and the affected range carefully.** Different scoring bodies (NVD, the CNA like cve.org, a vendor like Red Hat) can score the same CVE differently depending on assumptions like whether the attacker already has local access. That's exactly what happened with this CVE: 9.3 from cve.org, 7.8 from NVD and Red Hat.
5. **Confirm there's a working exploit or a documented technique**, usually from the advisory itself or a reputable writeup, before trying anything on the actual box.

That whole process, version number to confirmed technique, is exactly what I did to go from "sudo 1.9.15p5" to knowing this box could be taken with `--chroot`.

### Answers

* What sudo version is installed?

  1.9.15p5
* Which sudo option does CVE-2025-32463 abuse?

  --chroot
* What's the name of the config file the exploit plants?

  nsswitch.conf
* Which sudo release fixed it?

  1.9.17p1

## Task 4: The Climb

Echo had already left two files in the home directory for this: `library.c` and `exploit.sh`. I used `cat` to look at both rather than `nano`, since I only needed to read them, not edit anything.

```shell-session
bandit-hunter@techo-relay:~$ cd bandit-hunter
bandit-hunter@techo-relay:~$ cat exploit.sh
bandit-hunter@techo-relay:~$ cat library.c
```

<img width="752" height="440" alt="image" src="https://github.com/user-attachments/assets/876be4b9-032e-4f8d-ae64-115c19def8e8" />

**What `library.c` does:** it's a tiny C file with one function marked as a "constructor," which just means Linux runs that function automatically the instant the library gets loaded, before anything else happens. That function calls `setreuid(0,0)` and `setregid(0,0)`, which switches the current process to UID 0 and GID 0 (root), then immediately launches `/bin/bash`. So the moment this library gets loaded as root, it hands back a root shell.

**What `exploit.sh` does**, step by step:
1. Builds a fake root directory and copies `/etc/group` into it, so normal group lookups still work.
2. Plants a fake `nsswitch.conf` inside that fake root, pointing password lookups at a library we control.
3. Compiles `library.c` into a shared object with the exact name that fake config expects.
4. Runs `sudo -R woot woot`, which points sudo's chroot resolution at our fake root. Sudo reads our fake config, loads our compiled library as root, the constructor fires, and we get a root shell, all without `bandit-hunter` ever being checked against the sudoers file.

That's the whole CVE from Task 3 turned into one script.

```shell-session
bandit-hunter@techo-relay:~$ ./exploit.sh
root@techo-relay:/#
```

The prompt changed from `$` to `#`, and the username flipped to `root`. That single character is privilege escalation in one glance, but I didn't stop there, since a prompt can be misleading. I confirmed it properly:

```shell-session
root@techo-relay:/# id
uid=0(root) gid=0(root) groups=0(root),1001(bandit-hunter)
root@techo-relay:/# cat /root/flag.txt
THM{Priv_escing_to_the_grid}
```

<img width="1568" height="747" alt="image" src="https://github.com/user-attachments/assets/8ccde61c-4c4b-43f8-b6a7-19b1c70468d0" />

UID 0, confirmed root, with `bandit-hunter`'s old group tagging along as a leftover supplementary group. Flag captured: `THM{Priv_escing_to_the_grid}`.

### Answer

* Flag: `THM{Priv_escing_to_the_grid}`

## How the pieces fit together

| Step | What it gave me |
|---|---|
| `id` and `sudo -l` | Confirmed I was an ordinary user with zero sudo permissions |
| `sudo --version` | The exact vulnerable version, `1.9.15p5` |
| Looking the version up (NVD/CVE.org) | Confirmed CVE-2025-32463, the `--chroot` flaw, and the fixed version |
| `exploit.sh` + `library.c` | Built the fake root, the malicious `nsswitch.conf`, and the rogue library that hands back a root shell |
| `./exploit.sh` | Root shell, confirmed with `id`, flag captured |

## Tools and commands

| Goal | Command |
|---|---|
| Check who you are | `whoami`, `id` |
| Check the sudo version | `sudo --version` |
| Check what you're allowed to run as root | `sudo -l` |
| Check if a file has SUID set | `ls -la <file>` (look for `s` in the permissions) |
| Run the privilege escalation exploit | `./exploit.sh` |
| Confirm root and read the flag | `id`, `cat /root/flag.txt` |

## Key Takeaways

- A foothold (an ordinary login) and owning a machine (root) are two completely different things. Privilege escalation is the bridge between them.
- SUID is a normal, necessary Linux feature. It only becomes dangerous when the program carrying it can be tricked into doing something other than its one intended job, and since `sudo` itself is SUID-root, a logic bug inside `sudo` is enough on its own to hand out root.
- `sudo -l` saying "may not run sudo" only means no sudoers entry exists. It says nothing about whether a flaw in sudo's own code can still be abused, which is exactly the trap in CVE-2025-32463.
- The whole CVE comes down to one ordering mistake: sudo resolved paths inside a user-controlled fake root before it checked the sudoers policy. Check-after-you-act instead of check-before-you-act is the root cause.
- Before trying any exploit, enumerate: who am I, what can I run, what version is this. That order (enumerate, understand, exploit, verify) is the transferable habit, even though the specific CVE changes from box to box.
- To actually confirm a version is exploitable, go to primary sources: NVD, CVE.org, and the vendor's own advisory page, not a blog repeating a headline.
- The fix here is simple: patch to `sudo 1.9.17p1` or later. More broadly, least privilege (keeping accounts and sudo rules trimmed to only what's needed) limits how far a single bug like this can reach.

**Defense**: patch to sudo 1.9.17p1 or later, since that's the release that reverted the ordering bug. More broadly, least privilege (keeping accounts and sudo rules trimmed to only what's needed) limits how far a single bug like this can reach.
