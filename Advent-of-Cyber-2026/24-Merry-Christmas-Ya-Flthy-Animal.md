# [Merry Christmas, Ya Filthy Animal](https://tryhackme.com/room/finalstand-aoc2026-3bt1fjyqaz) - TryHackMe

# The Final Showdown (AoC 2026, Day 24)

This was the last room of Advent of Cyber 2026. McSkidy and Echo had finally cornered Techo, the pentester gone rogue, and he had four ways out of the power grid. My job was to lock all of them.

<img width="903" height="616" alt="image" src="https://github.com/user-attachments/assets/2292721d-9b0b-4772-9385-82c8095e7b5e" />


## How it works

Each escape route is a level that revises one week of the event. A level is a board of pegs, and I had to fire a ball and clear them. Every second shot is a free question, where I answer by hitting peg A, B or C. A correct answer blows up that peg and the ones around it. There is no game over, because a bonus question gives an extra ball if you run out.

The questions are randomised, so someone else may get different ones. These are some of the ones I got.

## Level 1: The Phishing Pier (Week 1)

* **Which attack reuses stolen username and password pairs across multiple services?**

Credential stuffing. It works because people reuse passwords.

* **With a password manager, which password do you still need to remember?**

Your master password.

* **In MFA, a fingerprint or face scan is which factor?**

Something you are. The other common factors are something you know and something you have.

* **Which command prints the whole contents of a short file?**

`cat`

## Level 2: The Web Portal Tunnel (Week 2)

* **Which HTTP method is used when you submit a form or log in?**

POST

* **Which HTTP method is used to issue the token?**

POST, because issuing a token changes data on the server.

* **In `' OR 1=1 --`, why does 1=1 matter?**

It is always true, so the condition matches every row and the login passes.

* **Which vulnerability lets an attacker manipulate a database query through user input?**

SQL injection

* **How many investigation tokens should one report generate?**

One. Getting more than one was the race condition problem.

* **What does IDOR stand for?**

Insecure Direct Object Reference. The site gives you whatever ID you ask for without checking that it belongs to you.

* **Which tool found hidden pages on the Wareville Gazette?**

Gobuster, which tries paths from a wordlist and reports the ones that exist.

## Level 3: The SOC Blind Spot (Week 3)

* **Which Windows feature did the attackers abuse for persistence?**

Scheduled tasks, which can relaunch malware after a reboot.

* **What does "Living Off the Land" mean?**

Attackers abuse legitimate tools that are already installed, which makes them harder to spot than custom malware.

* **Which tool scans a file for other files hidden inside it?**

binwalk

* **Where is it safer to store passwords than in the browser?**

In a password manager.

* **Which standard stores hidden photo metadata like date, device and GPS location?**

EXIF, which phones and cameras can write into photos automatically.

## Level 4: The Cloud Uplink (Week 4)

* **How many TCP ports does Nmap scan by default?**

The 1000 most common ones.

* **What makes a prompt injection "indirect"?**

The malicious instruction is hidden in outside content that the LLM reads, like a calendar event, email or document.

* **Why is indirect prompt injection especially dangerous?**

The attacker doesn't need to be there, because a normal request from an innocent user can trigger it.

* **Which attack was prompt injection named after?**

SQL injection. Simon Willison chose the name because both mix trusted instructions with untrusted input.

* **What helps defend against indirect prompt injection?**

Treating outside content as data only, limiting what the agent can do, and asking a human to confirm sensitive actions.

* **What is moving from an ordinary account to the admin account called?**

Vertical privilege escalation. Horizontal means moving sideways to another account at the same level.

* **When the SUID bit is set, whose privileges does a program run with?**

The file owner's, so a root-owned SUID binary runs as root.

* **Which AWS service stores files as objects inside buckets?**

S3

With all four routes locked, Techo was caught.

<img width="858" height="710" alt="image" src="https://github.com/user-attachments/assets/a91064fa-ffa5-411b-81d4-7ebe2a2c208c" />


**Flag:** `THM{A0C_2026_C0mpl3t3}`


## What I took from this room

It was a good recap of the whole month, going from passwords and phishing to web attacks, SOC investigation, prompt injection and cloud. Answering quickly showed me how much had actually stayed with me.
