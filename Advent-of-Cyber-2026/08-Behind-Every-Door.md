# [Behind Every Door](https://tryhackme.com/room/directorybruteforcing-aoc2026-x8fj2k4rqp) - TryHackMe

**Platform:** ![TryHackMe](https://img.shields.io/badge/TryHackMe-1abc9c?style=flat-square) | **Event:** Advent of Cyber 2026 | **Topic:** Directory brute-forcing, Gobuster, exposed configuration files

## Scenario

McSkidy has been tracking the GET Bandits' pattern for a few days now, and every target so far has had one thing in common: a website. The pair doesn't break down doors, they click around a site until they find the one nobody remembered to lock. Their next target looks like The Wareville Gazette, the town's local newspaper, so McSkidy wants to check the Gazette's site herself before the bandits get there first.

## Learning Objectives

- Explain what a "hidden" web page or folder actually is
- Understand what directory brute-forcing means
- Use a real brute-forcing tool to discover hidden pages on a website
- Find an exposed configuration file and use it to log into an admin panel

## Task 1: Introduction

I started the lab machine, grabbed the IP (10.49.135.195), and ran an nmap scan first, out of my habit:

```shell-session
nmap -sCV 10.49.135.195
```

<img width="827" height="277" alt="image" src="https://github.com/user-attachments/assets/8de598bc-2c10-4427-801f-05f205f5be1a" />


`-sCV` combines `-sC` (run nmap's default scripts) and `-sV` (probe open ports for service and version info). Just SSH and HTTP open, nothing seems unusual there.

I visited `http://10.49.135.195` in the browser and landed on the Gazette's homepage, with Home, Local, Sports, Opinion, and Weather sections. Nothing on the page links to a login or admin area. As far as a normal visitor can tell, none exists.

<img width="1568" height="672" alt="image" src="https://github.com/user-attachments/assets/d44fdcc6-8d80-4890-82dc-a98a62a5d7a6" />

## Task 2: What Is a Hidden Folder, Really?

A website's pages are really just files and folders sitting on a server, the same way files sit in folders on any computer. The difference is that not every folder gets a visible link. A developer can leave an admin login, a folder of backups, or a settings file sitting on the server without ever linking to it from the homepage. None of that makes the page stop working, it just means nobody stumbles onto it by clicking around. The address still loads if you type it in directly.

You could try guessing these addresses one at a time (`/admin`, `/staff`, `/backup`), but that doesn't scale past a handful of guesses. Directory brute-forcing automates the guessing: a tool tries thousands of common folder and file names in seconds and reports back which ones actually exist on the server.

The room also draws a line between two ways of guessing:
- **Dictionary attack**: try a list of realistic, likely names first. This is what Gobuster does by default with a wordlist, and it's usually fast because most developers reuse the same common folder names.
- **Pure brute-force**: try every possible combination in order, with no assumptions about what's likely. Guaranteed to work eventually, but much slower. Worth falling back on only once a dictionary attack comes up empty.

<img width="600" height="593" alt="image" src="https://github.com/user-attachments/assets/2dda96a3-9c04-490e-9f9f-718bb4bb07c7" />


## Task 3: Brute-Forcing the Wareville Gazette

Gobuster needs two things to run: a target site, and a wordlist (a text file of folder/file name guesses, one per line). I ran it against the Gazette with the standard dirb wordlist:

```shell-session
gobuster dir -u http://10.49.135.195 -w /usr/share/wordlists/dirb/common.txt
```

<img width="852" height="427" alt="image" src="https://github.com/user-attachments/assets/8b0d2019-d0d9-4529-a322-0d7cda37e845" />


The three status codes shown here: 

200 (found and open)

301 (found but redirects, still worth a look)

403 (found but locked). 

`/admin` came back as a 301, so I visited `http://10.49.135.195/admin/` directly and landed on a Staff Portal login page for the Gazette, asking for a username and password.

<img width="1568" height="667" alt="image" src="https://github.com/user-attachments/assets/e7be1472-3e83-4197-8ff4-ff7aad2c380b" />


I had a door now to enter but no key (password), so I ran Gobuster again, this time with `.env` to every guess with the `-x env` flag to catch any exposed configuration files:

```shell-session
gobuster dir -u http://10.49.135.195 -w /usr/share/wordlists/dirb/common.txt -x env
```

This time `config.env` showed up with a 200, something the first scan never caught that since it only checked folder names, not files with that extension. Config files like this usually hold settings the site's own code reads automatically, things like database logins and admin credentials, and they're never meant to be opened directly. I visited `http://10.49.135.195/config.env` in the browser and got the raw contents in plain text, no login needed:


<img width="708" height="157" alt="image" src="https://github.com/user-attachments/assets/5086b53b-3cd2-49f7-a5ab-0dbb36fb507f" />


I took that username and password back to the login page and got into the Staff Dashboard, which showed 3 drafts, 128 published articles, 1 pending review, and the flag banner at the top:

```
THM{*******_*********}
```

### How real companies protect against this

- Never rely on a page being hidden as protection. Assume someone will eventually find it.
- Put a proper login in front of anything sensitive, so finding the page isn't the same as getting in.
- Remove leftover config and backup files once they're no longer needed instead of leaving them in a public folder.
- Watch for the request pattern directory brute-forcing creates. A real scan generates a recognisable burst of rapid requests that a defender can spot.


## Key Takeaways

- A "hidden" page isn't actually protected just because it's unlinked. The address still works if you type it directly.
- Directory brute-forcing automates the guessing a human would do by hand, trying thousands of common names in seconds instead of one at a time.
- Gobuster defaults to a dictionary attack (realistic guesses first) rather than pure brute-force (every combination in order), because it's faster and works often enough.
- The `-x` flag extends a scan to specific file extensions, which is how a folder-only scan can miss an exposed file like `config.env` sitting right next to it.
- Config files left in a public web folder can leak credentials in plain text with no login required to read them.
- Finding a hidden page is only half the job. A real admin panel still needs a login in front of it, the GET Bandits were counting on the combination of an unlinked page and a leaked credential file.

## Tools and commands

| Goal | Command |
|---|---|
| Scan ports and grab service/version info | `nmap -sCV <ip>` |
| Find hidden directories on a web server | `gobuster dir -u <url> -w <wordlist>` |
| Find hidden files with a specific extension | `gobuster dir -u <url> -w <wordlist> -x <ext>` |
