# [Open House](https://tryhackme.com/room/osint-aoc2026-ux3m6ejgdy) - TryHackMe

**Platform:** ![TryHackMe](https://img.shields.io/badge/TryHackMe-1abc9c?style=flat-square) | **Event:** Advent of Cyber 2026 | **Topic:** OSINT, robots.txt, file metadata and username reuse

## Scenario

Something about the phishing email has been bothering McSkidy all morning. It was not a generic scam. Every person in Wareville got one and every one was different. The baker's mentioned her bakery by name and the harbourmaster's knew which boat he owned. The whole town clicked because each email read like it was written by someone who knew them.

Nobody broke into anything to learn all that. McSkidy suspects the town handed the information over one page and one post at a time, so she opens a browser and looks at Wareville the way an attacker would.

## Learning Objectives

- Understand what OSINT is and why attackers start there
- Find pages a website did not intend you to visit
- Read the hidden details stored inside a file
- Follow a username to the person behind it

## Task 1: Everybody Got the Same Email

I clicked on Start Machine and waited for my machine to boot. With the IP address, I ran an nmap scan first which showed SSH on port 22, Apache 2.4.58 on port 80 and VNC on port 5901 open, and its default http-robots.txt script had already flagged /archive/ before I opened the browser

<img width="762" height="462" alt="image" src="https://github.com/user-attachments/assets/372f900b-7931-4020-9406-7ee0d2d2f772" />


## Task 2: Looking Up Wareville

### What OSINT is

**OSINT** stands for Open Source Intelligence. "Open source" here has nothing to do with software. It only means the information is out in the open and free for anyone to access. Reading a public profile is OSINT, and so is looking up a company's staff page. No hacking, no passwords and no laws are broken. That is why attackers like it and why it is hard to spot, because the target never knows anyone was looking.

An attacker's first move is usually to sit and read, which helps them gather information (reconnaissance).

### The Town Notice Board

I opened Firefox on my VM and went to http://10.49.148.204. It loads the small-town newspaper's public site, Wareville Gazette.

<img width="1568" height="672" alt="image" src="https://github.com/user-attachments/assets/3a65afca-d6f7-4827-8a9f-3b87c5ce0c35" />

The front page looked harmless, nothing worth a second-look. The top story was the town-wide holiday offer email, and the council offices had been found empty since Monday. I went through every page (Front Page, Our Team, Harbour, Town Council and Notices), and the page **Our Team** lists every employee with a name, their role and a work email address.

<img width="1020" height="442" alt="image" src="https://github.com/user-attachments/assets/003936c8-3124-4702-88ba-f02e4fceecc1" />


| Name | Role | Email |
|---|---|---|
| Marguerite Holloway | Editor | marguerite.holloway@gazette.thm |
| Jamie Frostwood | Features Editor | jamie.frostwood@gazette.thm |
| Priya Danniston | Harbour Correspondent | priya.danniston@gazette.thm |
| Ade Marchetti | Business Desk | ade.marchetti@gazette.thm |
| Tomas Bell | Photography | tomas.bell@gazette.thm |
| Nell Okonkwo | Subscriptions | nell.okonkwo@gazette.thm |

A staff page like this public is not really a mistake. It is useful to readers and publishing it is normal. But an attacker reads it as a potential target list. Once you know the format is `firstname.lastname@gazette.thm`, you can reach anyone in the building without being told their address. You could also impersonate one employee to scam another, because you know their roles and who works with whom.

The Harbour, Town Council and Notices pages were ordinary news and notices. They do tell you who covers which topic, which is the kind of detail that makes an email believable.

### The page nobody linked to

`robots.txt` is a file that sits at the root of most websites. It is a polite note to search engines listing pages the owner would rather not appear in search results. 

The room makes says about it:

- It is public. Anyone can read it by visiting `/robots.txt`.
- "Please don't index this" is not the same as "you can't go here". It asks search engines to look away and nothing more.

I visited `http://10.49.148.204/robots.txt` and got a short plain text file:

<img width="720" height="207" alt="image" src="https://github.com/user-attachments/assets/8e8852a6-514e-4a24-81c2-f4d2c7088978" />


It seemed like the `Disallow:` line was a path. I added `/archive/` to the end of http://10.49.148.204/ and the page loaded without any trouble. It was never hidden just not linked, they might've assumed that was enough.     

### The Contributor Archive

Navigating to http://10.49.148.204//archive, the webpage is titled Contributor Archive and describes itself as an internal reference for the newsdesk that is not linked from the public site. It lists byline handles with a short bio for each person. 
They also hand over personal details (where someone lives, what they do for fun) that an attacker can use to make an email feel personal.

<img width="970" height="807" alt="image" src="https://github.com/user-attachments/assets/6e857a78-afd1-43ff-97f8-772901b3d0eb" />


Below the bios is a **Filed documents** section with an Annual Report 2025 PDF. 

### The report that talks too much

I opened the PDF and it looked like a plain one-page circulation summary.

<img width="987" height="782" alt="image" src="https://github.com/user-attachments/assets/79e7eb4b-33a5-4ba5-a74a-4fe7dd2ec0ad" />

**Metadata** is information a file quietly records about itself. A photo remembers the camera, the date and sometimes the GPS location. A document remembers the program that made it and often the account name of the person who wrote it. None of it shows when you open the file, it is written automatically, and most people publishing a file do not know it is there.

This made me remeber the time when I did a similar OSINT lab named "[OhSINT](https://github.com/angeline-infosec/offensive-techniques-red-team-labs/blob/main/OhSINT.md)" where I had to extract an image's metadata using exiftool, and discover a hidden username leading to uncovering the users social media and private information.
I remember I also learned how to remove metadata in an images before uplaoding it anywhere public for privacy and safety reasons. 

Back to this room,

I saved the PDF and ran `exiftool` against it:

<img width="650" height="372" alt="image" src="https://github.com/user-attachments/assets/80303a74-0a16-49c4-844f-892b519c5a95" />



We got the user:

```
Author       : jfrostwood

```


### One name, everywhere

Hardly anyone invents a new username for every site. People pick a handle and reuse it for years across social media, forums, gaming accounts and work systems. A username found in one place is therefore a thread you can pull, and searching it everywhere turns up the same person's other accounts. 
Tools such as **Sherlock** and **WhatsMyName** automate this by checking one name against hundreds of sites at once.

For this room I only had to search the username on the Gazette site itself. I went back to the Contributor Archive and found `jfrostwood` there, next to the name Jamie Frostwood, the job (Features Editor) and the mail id were listed on the "our teams" page.

### Directory brute forcing (extra step)

I also ran gobuster against the site:

```shell-session
gobuster dir -u http://10.49.148.204/ -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
```

<img width="862" height="277" alt="image" src="https://github.com/user-attachments/assets/8e89fb37-f3b7-4b38-a168-74703fb03cee" />

It found two directories, both redirecting with a 301:

- `/archive`
- `/assets`

I stopped it at about 40% of the wordlist. `/assets` returned forbidden when I opened it.
Gobuster found `/archive` on its own, so a wordlist would have exposed that page even without `robots.txt`. This is my own observation and not from the room.


I did not follow the room's guided steps after `robots.txt`. I opened each page and read through it, and that was enough to answer every question.

## Task 3: What the Town Gave Away

Nobody in Wareville did anything reckless. The Gazette published a staff page, because newspapers do. Someone uploaded an old report without thinking about what was inside it. Someone else used the same username they have used since school. Each decision was reasonable alone, and together they wrote the email that emptied the town.

You cannot patch this. No update un-publishes a staff page. That is what separates OSINT from the vulnerabilities covered later in the event. The only real defence is knowing what you are putting out in the first place, stripping details out of files before publishing them, and treating anything posted online as out of your hands the moment it goes up.

McSkidy now knows how they got in and moves on to finding out who they are.

## How the pieces fit together

| Source | What it gave an attacker |
|---|---|
| Our Team page | Names, job titles and the email format |
| `robots.txt` | The path of a page nobody linked to |
| Contributor Archive | Usernames matched to real names and personal bios |
| PDF metadata | The author's username |

## Tools and commands

| Goal | Command or tool |
|---|---|
| Check which pages a site asks search engines to skip | Visit `/robots.txt` |
| Read the hidden details in a file | `exiftool <file>` |
| Find directories on a web server | `gobuster dir -u <url> -w <wordlist>` |
| Check one username across many sites | Sherlock, WhatsMyName |

## Key Takeaways

- OSINT needs no hacking. The target never knows it happened, which is why attackers start with it.
- A staff page gives away names, roles and the email format. That is enough to write a convincing email to anyone listed.
- `robots.txt` is public and only asks search engines to look away. A path listed in it is an invitation to anyone reading the file.
- Files carry metadata that most people never see. Strip it before publishing anything, PDFs included.
- People reuse usernames, so one handle leads to the same person across many sites.
- Every single decision in this room was reasonable on its own. The damage came from the pieces adding up, and no patch fixes that.
- Defence here means knowing what you publish. This point is the room's, and the next two are my own inference.
- The front page and the annual report both mention the subscriber portal moving in house, replacing a third party system. The room does not say anything about it, but it may matter in a later room.
- This room is the other half of Gone Phishing. That room showed the red flags in the email, and this one shows where the personal details in it came from.
