# [The Pickpocket](https://tryhackme.com/room/malwareawareness-aoc2026-593d0b1e31) - TryHackMe

**Platform:** ![TryHackMe](https://img.shields.io/badge/TryHackMe-1abc9c?style=flat-square) | **Event:** Advent of Cyber 2026 | **Topic:** Malware basics, info stealers, saved browser passwords, password managers and MFA

## Scenario

It is "Blackout" week in Wareville. The GET Bandits, Echo and Techo, have cut the town's power, and McSkidy is working by the glow of a backup generator, going through the tools the Bandits left behind.

On one recovered machine she finds a tiny program that had been running quietly in the background. It had been lifting the saved passwords out of people's web browsers, one machine at a time, all across town. That is how the Bandits walked into every computer in Wareville as if they owned it. This room is about awareness rather than code, so there is nothing to reverse engineer. The goal is to understand what this kind of malware does, why it works, and which habits stop it.

## Learning Objectives

- Understand what malware is, and the myths that let it succeed
- Recognize the main types of malware and how they differ
- See how an info stealer lifts the passwords saved in your web browser
- Learn the everyday habits that stop it: a password manager, MFA, and careful downloads
- Watch a safe stand-in info stealer at work, and see a password manager shut it down

## Task 1: Introduction

I clicked on Start Machine and waited for it to boot. It opened as a split view machine.

## Task 2: What Is Malware?

Malware is a program written to do something harmful to you, your computer or your information, usually without you realizing it is there. It is software like any other program on a computer. The only difference is that it was built to work against the person using it. It does not need to be loud or dramatic, and the best malware is the kind you never notice.

### Myths worth clearing up

The room points out that believing these myths is exactly what lets malware do its job.

| Myth | What is actually true |
|---|---|
| "I'd know if my computer was infected." | Usually not. The most successful malware stays hidden and keeps the computer working normally. |
| "It only happens if you visit dodgy websites." | Ordinary looking downloads, email attachments and even ads on normal websites can carry it. |
| "Antivirus means I'm completely safe." | Antivirus helps, but it is a safety net and not a force field. New malware appears faster than any single tool can catch it, so habits matter just as much. |
| "It's only a problem for big companies." | Everyday people are targeted constantly, because their passwords, bank logins and accounts are valuable and often less protected. |

### The main types of malware

| Type | In plain English | Everyday analogy |
|---|---|---|
| Virus | Hides inside a file or program and spreads when you run it | A cold that spreads when people share things |
| Worm | Spreads by itself across a network, no clicking needed | A weed that spreads on its own |
| Trojan | Pretends to be something safe so you'll open it | A gift box with something nasty inside |
| Ransomware | Locks your files and demands payment to unlock them | A burglar who changes your locks and charges you for the key |
| Spyware / info stealer | Quietly watches and steals your data | A pickpocket going through your pockets unnoticed |
| Adware | Buries you in ads and tracks what you do | Junk mail that never stops |

The program McSkidy found belongs to the spyware group. It is called an info stealer (short for information stealer), and it is the type the rest of the room follows.

## Task 3: There's No Such Thing as Free Software

### How a pickpocket gets into your pocket

An info stealer cannot do anything until someone runs it, so its whole job is to trick the user into running it. The room lists the most common tricks, and they are all ordinary:

- "Free" versions of software that normally costs money, such as cracked games or activation tools that "unlock" paid features. These are among the most common ways info stealers spread.
- Fake downloads, where a site looks like the real thing and offers the installer you searched for, except the installer carries something extra.
- Ads and search results that are not what they claim. Attackers pay to show fake download links at the top of search results.
- Email attachments and links, the old classic of an attachment that "needs" to be opened.

The mindset the room wants us to take away is that if something valuable is handed to you for free, you should stop and ask why. Good software costs real money to make, so when the price tag disappears the cost has usually just moved somewhere you cannot see. Very often the user and their data are the payment.

<img width="1568" height="506" alt="image" src="https://github.com/user-attachments/assets/2047114c-f970-4215-808c-c287816cdab5" />

### Why saved browser passwords are a jackpot

When you tell your browser to remember a password, it saves it on your computer so it can fill it in next time. That is convenient, and it is also exactly what the info stealer comes for.

The browser does store those passwords in a scrambled (encrypted) form, so a stranger cannot just open the file and read them. The problem is that the key which unscrambles them is kept right alongside them, because the browser needs it to autofill your logins. A program running as you can ask for that key the same way the browser does and unscramble every saved password in a fraction of a second. There is no cracking and no guessing involved, and to the computer the stealer looks the same as you asking to see your own passwords.

That is why the Bandits could walk into every machine in Wareville. Everyone had let their browser remember everything.

### The habits that shut it down

The room says none of this needs technical skill. It comes down to three habits.

**1. Use a password manager instead of the browser.** A password manager is a separate app whose only job is to keep passwords in a properly locked vault. The vault stays locked behind one strong master password that you type yourself and that is not sitting unlocked on the machine. If a stealer grabs the vault file, all it gets is a locked box with no key. A good manager also generates long, unique passwords for every site, so one leak cannot unlock everything else. Once everything is moved into the manager, the passwords already saved in the browser should be cleared so nothing is left there to grab.

The room adds an honest caveat here. A password manager is not magic, because malware that is already running as you can sometimes catch the master password as you type it. What it does defeat is the quick, silent file grab that emptied every browser in Wareville.

**2. Turn on MFA (multi-factor authentication, also called two-step verification).** MFA means that someone who has your password still needs a second thing to log in, such as a code from an app, a tap on a phone or a physical key. It works as a second lock on the door and takes a few minutes to switch on.

The room's caveat is that clever stealers sometimes grab the logged-in session as well, which can occasionally get around the second step. That is not a reason to skip MFA. It is a reason to combine all three habits and not rely on any single one.

**3. Be careful what you download.** Get software from the maker's own website or an official app store, and skip cracked versions entirely. If a download came from an ad, a random link or an unexpected email, treat it as guilty until proven innocent.

<img width="1512" height="791" alt="image" src="https://github.com/user-attachments/assets/c1f59aa5-c042-48e8-a414-4aec78b153e8" />

## Task 4: Catch It in the Act

### Running the stand-in stealer

I opened a terminal on the practice machine and had a look around before running anything:

```shell-session
ubuntu@tryhackme:~$ ls
Desktop    Downloads  Pictures  Templates  recovered-tool  vault
Documents  Music      Public    Videos     snap
ubuntu@tryhackme:~$ cd recovered-tool
ubuntu@tryhackme:~/recovered-tool$ ls
peek-passwords.py  peek-passwords.sh
```

`peek-passwords.sh` is the stand-in for the info stealer and `peek-passwords.py` is its helper. You only need to run the shell script. I ran it to do exactly what the real attack did, which was to read the saved passwords from the browser:

```shell-session
./peek-passwords.sh
```

<img width="793" height="505" alt="image" src="https://github.com/user-attachments/assets/39bde6c7-39c8-45fb-b67f-b887ccaaa1e9" />

In a couple of seconds the tool pulled every login the residents had saved and printed the usernames and passwords in plain text. Nothing stood in its way, with no locked vault and no master password. This is the whole attack, and it really is this quick and this quiet. One of the entries had the room's flag in place of a password, and that was my proof that I had seen what the Bandits saw.

### Trying the same thing against a password manager

The reason for the second run is the comparison. One resident, Van Freezy, took McSkidy's advice and kept her bank login in a password manager instead of her browser. I pointed the tool at her vault the way a stealer would:

```shell-session
./peek-passwords.sh --target vault
```

<img width="946" height="190" alt="image" src="https://github.com/user-attachments/assets/f8268569-6ef5-4257-8538-648d797a9e2a" />

The tool found her vault file (`vanfreezy.kdbx`) but reported it as locked. It needs a master password that is not stored on the machine, because that password only lives in Van Freezy's head. The pickpocket reached into the pocket and found nothing worth taking. Running both commands back to back shows what the habit changes: with the browser, the lock and its key are in the same place, and with the vault they are not.

## What I Learned

- Malware is simply software built to work against the user, and the sneakiest kind is the sort nobody notices.
- An info stealer quietly lifts data, especially the passwords saved in the browser, which it can unscramble in seconds because the key is on the machine.
- It usually arrives disguised as something the user wanted, often "free" software.
- The residents who used a password manager, switched on MFA and downloaded carefully were the ones the Bandits could not rob.

## Tools and commands

| Goal | Command |
|---|---|
| List the files in the current folder | `ls` |
| Move into the folder holding the recovered tool | `cd ~/recovered-tool` |
| Run the stand-in stealer against the browser's saved logins | `./peek-passwords.sh` |
| Run the stand-in stealer against the password manager vault | `./peek-passwords.sh --target vault` |

## Key Takeaways

- Malware is software that works against you, and the best kind stays hidden while your computer keeps working normally.
- Antivirus is a safety net and not a guarantee, so habits matter just as much.
- An info stealer can only act once someone runs it, which is why it hides inside "free" software, fake downloads, fake ads and email attachments.
- If something valuable is free, the cost has usually moved somewhere you cannot see, and often your data is the payment.
- A browser stores saved passwords encrypted, but the key that decrypts them sits on the same machine, so malware running as you can read everything.
- A password manager keeps the vault locked behind a master password that is not on the machine, so a stolen vault file is useless on its own.
- A password manager and MFA both have limits. Malware can sometimes catch the master password as it is typed, and some stealers take the logged-in session, so the safest approach is to combine all three habits.
- Clear the passwords already saved in the browser once they are moved into the manager.
