# [Key Under the Mat](https://tryhackme.com/room/passwordsecurity-aoc2026-vo0cxhha12) - TryHackMe

Platform: ![TryHackMe](https://img.shields.io/badge/TryHackMe-1abc9c?style=flat-square) | **Event:** Advent of Cyber 2026 | **Topic:** Password security, password managers and MFA

## Scenario

McSkidy's SOC dashboard confirmed unauthorised access on SleighTrack, the town's gift-tracking system. The attacker got into several elf accounts and tampered with shipment routes for three regions. Every compromised account had a terrible password: Frosty used `snowflake123`, Jingle used `santa` and Tinsel used `wareville1`. The task is to understand why those passwords failed and what makes a password strong.

## Learning Objectives

- Understand what makes a password weak or strong
- Build a strong password using known best practices
- Understand password managers and multi-factor authentication (MFA)

## Task 2: What Makes a Password Weak

A weak password is one an attacker can guess, crack or find with very little effort. People pick passwords that are easy to remember, and that same habit is what makes them easy to crack. Using a common password is like locking the front door and leaving the key under the welcome mat, because it is the first place an intruder looks.

### Common weak passwords

| Password | Why it is weak |
|---|---|
| `123456` | Simple numeric pattern, the most common password globally |
| `password` | A literal dictionary word that appears on every attacker's list |
| `sarah1990` | First name plus birth year, easy to guess from social media |
| `qwerty` | Keyboard walk pattern, well known and instantly crackable |
| `iloveyou` | Common phrase that shows up in the top 20 leaked passwords every year |
| `Fluffy99` | Probably a pet name plus a number, so personal info with a short length |

### Most common password mistakes

- Keyboard patterns (`qwerty`, `123456`)
- Personal data such as a name or date of birth
- Dictionary words
- Poor storage, such as notes or `.txt` files
- Password reuse, where one leak exposes everything

### How attackers get passwords

| Attack | How it works | What it exploits |
|---|---|---|
| Brute force | Tries every possible character combination | Short passwords with limited character variety |
| Dictionary attack | Tests a prebuilt list of common words, phrases and leaked passwords | Dictionary words, common substitutions, predictable patterns |
| Credential stuffing | Reuses stolen username and password pairs across other services | Password reuse across accounts |

For example, `123456` would fall to brute force in under a second, and `password` is one of the first entries in any dictionary list. If Frosty used `snowflake123` on both SleighTrack and his personal email, one breach would compromise both through credential stuffing.


## Task 3: A Password Nobody Can Guess

A strong password rests on three ideas: it is long, it is hard to predict, and it is used in only one place. The room builds one by fixing a bad password step by step.

**Step 1: Make it longer.** Length is the most important factor. Every extra character multiplies the number of combinations an attacker has to try. The minimum recommended length is 16 characters, and the old 8 character standard is no longer enough.

**Step 2: Make it unpredictable.** Related words form a pattern an attacker expects, so length only helps if the shape of the password can't be guessed. Use random, unrelated words, ideally picked by a tool or by rolling dice. Words we choose ourselves feel random but usually aren't, because we lean towards familiar associations.

**Step 3: Add some complexity.** Numbers and symbols (for example as separators between words) raise the bar a little and satisfy sites that demand them. Complexity should not be relied on alone. Predictable swaps like `password` to `P@ssw0rd!` don't fool modern cracking tools because they try those substitutions automatically. Complexity is the finishing touch, and length and randomness do the heavy lifting.


## Task 4: Managing and Protecting Passwords

### Password reuse and password managers

Reusing passwords is the number one real-world mistake. It is like using the same key for your house, car and office. When one site is breached, attackers take the leaked password and try it everywhere else.

A password manager is a secure vault that generates a unique random password for every account and stores them all. You only remember one master password, and the manager handles filling in logins, creating new passwords and warning you if one leaks.

- **Online manager:** stores passwords in the cloud, for example 1Password
- **Offline manager:** keeps passwords in a local file on your machine, for example KeePass

Benefits shown in the room: reduced reuse, stronger generated passwords, autofill (faster logins and fewer mistakes), convenience (all credentials in one place) and increased security (encrypted storage and breach alerts).

### Multi-factor authentication (MFA)

Even a perfect password is something you know, and anything you know can be stolen. A phishing page that looks identical to the real login can capture a flawless 30 character passphrase. MFA fixes that p by asking for two or more factors from different categories:

- **Something you know -** password or PIN
- **Something you have -** phone, authenticator app or hardware key
- **Something you are -**  face or fingerprint

If one factor is stolen the attacker will still be locked out because they are missing the others.


## Task 5: Save Wareville Passwords

Elf Robin built PassSec, a static site with three short missions that show how attackers exploit weak passwords and how defenders stop them. Each mission ends with a flag used to answer the room questions.

### Mission 1: The Break-In

Attackers work through a checklist of the easiest tricks first, in the following order:

1. The famous passwords list (`123456`, `password`, `qwerty`)
2. Every dictionary word, plus names, teams and pets
3. A word plus a number or year (`sunset` becomes `Sunset2019`)
4. Letter for symbol swaps (a to @, o to 0, s to $, i to 1)
5. Try every combination, the slow last resort that only works on short passwords

Brute force sits at the bottom of the list, so attackers only reach it after the shortcuts don't work.

**Elf Tom's `Sunset2019`:** caught at step 3, a word plus a year. Easy guess.

**Elf Dana's `P@ssw0rd!`:** the swaps don't fool the checklist because it tries them automatically, so it is barely better than `Password`. 

**`river otter maple cloud`:** four random, unrelated words match nothing on the checklist. The only option left is brute force, and because the password is long that would take forever. Length and randomness survives, not just any symbols or a clever-looking Password.

**Password spotting challenge (20/20).** 

The pattern I used to sort them:

- Cracked: single words, a word plus a year, common patterns and swaps, and very short passwords. 
  Examples: `dolphin`, `Soccer2019`, `qwerty123`, `elephant`, `P@ssword`, `kX9!q`, `123456`, `Adm1n2020`, `Tiger2024`, `iloveyou`
- Survived: long random strings and multi-word random passphrases. 
  Examples: `jL8wQznFtkPa3xR`, `quiet glacier violin nine`, `7yQ$mK2pLxRt9nZ`, `zprmvqxutbnhskcw`, `acorn feather quartz willow`, `gecko harbor lantern comet`, `b3Kx9mQwZaFtrQp`, `velvet cactus harbor plum`, `otter maple river cloud`, `xhqzvupmertbn`

A long all-lowercase string like `zprmvqxutbnhskcw` survives because it is long and random even though it has no symbols.

**Takeaway:** attackers work through a checklist of common human habits, and anything predictable is already on that list, and only long and random passwords survive it.

**Flag:** `THM{********************}` 

### Mission 2: The Stalker's Notebook

A targeted attacker reads your public posts and builds a guess list from your life. Elf Maya's public profile gave the attacker her dog's name (Coco), her age (32, so birth year 1994), her team (Tigers) and her city (Bristol). The notebook combined these facts and added the obvious swaps automatically, so her password `C0co1994` was cracked from just two public posts.

The safe replacement was the random one(kettle-harbor-violet-spoon) since nothing in it comes from her life.

**Guessing from profiles.** 

I had five attempts per profile and scored 2/3.

| Profile | Clues used | Password |
|---|---|---|
| Elf Jake T. | Car nickname (Bessie) and graduation year (2015) | `Bessie2015` (hide) |
| Elf Priya K. | Cat's name (Milo) and anniversary year (2019) | `milo2019` (hide) |
| Elf Tom R. | His own name and state championship year (2011) | `tom2011` (hide) |

I missed Jake's because I paired the car model (Mustang) with other facts instead of the car's nickname. The nickname was the personal detail the owner would actually use. A name, pet, car nickname or year from a profile is the usual building block, so look for the most personal detail first.

**Takeaway:** never build a password from your name, pets, birthday, team, town or car. It is ammunition for an attacker.

**Flag:** `THM{********************}`

### Mission 3: The Spare Key

A small pizza site named PizzaGo was breached, and the leak was a text file of emails and passwords. It included Elf Sam's login, `sam.rivera@example.com` with the password ' Sunshine2015 '. The Problem was not the pizza account, it is that people constantly reuse passwords, so the same pair might give access to other sites.

**Credential stuffing in action.** 

I tried the stolen login on four sites:

| Site | Result | Reason |
|---|---|---|
| MailBox | Broken into | Same password reused |
| Snapgram | Broken into | Same password reused |
| NorthBank | Survived | Different password  |
| ShopMart | Survived | Different password  |

The email account falling was the worst outcome, because an attacker can use "forgot password" on every other site and take those too. The bank and shop only survived by luck, which is not real protection.

**CloudDrive and MFA.** CloudDrive used the same password, and it was correct, but the site then sent a 6-digit code to Sam's phone. I didn't have that phone, so the stolen password alone wasn't enough. The other sites survived by luck and CloudDrive survived by design.

**Fixing it with a password manager.** I created a master password, then used the manager to generate a new unique random password for every reused account. After that, the old leaked password didn't match any site (0 services were breached), so a leak at one site stays contained to that site.

**Takeaway:** password reuse turns one small breach into a full account takeover. A password manager makes unique passwords effortless and MFA protects the important accounts (email, bank) even when a password leaks.

**Flag:** `THM{********************}` 


## Key Takeaways

- Length and randomness matter most. Symbol swaps and added numbers don't fool cracking tools.
- Never build a password from personal information that can be found online.
- Use a different password for every account, and use a password manager to make that practical.
- Turn on MFA for important accounts so a stolen password alone is not enough.
- Email is the master key to most other accounts, so it deserves the strongest protection.

## Further Reading

- [Enumeration & Brute Force](https://tryhackme.com/room/enumerationbruteforce) (red team view of brute force)
- [Phishing Analysis Fundamentals](https://tryhackme.com/room/phishingemails1tryoe) (blue team view of credential theft by phishing)


