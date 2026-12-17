# [Footprints in the Snow](https://tryhackme.com/room/loganalysis-aoc2026-84rlodr7fx) - TryHackMe


**Platform:** ![TryHackMe](https://img.shields.io/badge/TryHackMe-1abc9c?style=flat-square) | **Event:** Advent of Cyber 2026 | **Topic:** SSH, brute-force attacks, Hydra and Linux authentication logs

## Scenario

The town of Wareville is under attack again. The GET Bandits found a forgotten server connected to the town's network and tried to break into it. McSkidy's SOC team detected hundreds of failed login attempts coming from an unknown machine, but the system was compromised before they could block the attacker.

Inside the server is information about the attackers' next move. The only way to find out whether the threat actor actually logged in is to investigate the login attempts, understand how attackers break into systems this way, and recover the credentials they used.

## Learning Objectives

- Understand what SSH is and how remote authentication works
- Learn how attackers perform password brute-force attacks against SSH services
- Recognise brute-force activity inside authentication logs
- Understand how to defend SSH servers against password attacks

## Task 1: Incident Detection

I clicked on Start Machine and waited for it to boot. Once I had the IP address, I switched to my Kali VM, connected to the VPN and logged in over SSH with the credentials the room gave me (username `analyst`, password `Analyst123!`).

```shell-session
ssh analyst@10.48.147.188
```

The first time I connected, SSH said it could not establish the authenticity of the host and asked me to confirm the key fingerprint. I typed `yes`, which saved the server to my known hosts, and then entered the password to get a remote shell.

<img for the SSH connection and host fingerprint prompt>

## Task 2: Starting From the Basics

Before looking at the attack, I needed to understand the service the attackers went after. The GET Bandits did not touch the server directly. They connected remotely over SSH.

### What SSH is

**SSH** (Secure Shell) is a protocol that lets you connect securely to another computer over a network. Administrators use it every day to manage servers, update software, move files and fix problems without being in the same room as the machine.

When you connect, the server asks you to prove who you are. This is **authentication**. You give a username and a password (usually), the server checks them, and either lets you in or rejects the attempt.

The room compared it to a locked door. The username is the name on the keycard and the password is the secret code for the lock, and SSH checks both before opening anything.

| Step | What happens |
|---|---|
| 1. Connection | A user connects to the SSH service on a server |
| 2. Username | The user says which account they want |
| 3. Password | The user proves they own the account |
| 4. Verification | The server checks the credentials |
| 5. Access | A successful login creates a remote shell session |

The basic command is:

```shell-session
ssh username@server_ip
```

### Password vs key authentication

With **password authentication**, you prove you know a secret. It is simple and convenient, but passwords can be guessed, and weak, reused or common ones give an attacker a real chance through repeated attempts.

With **SSH key authentication**, you prove you hold a private key. The private key stays with the user and the matching public key sits on the server. There is nothing short to guess, so this is much harder to attack. The `-i` option tells the client which private key file to use:

```shell-session
ssh -i id_rsa.pem username@server_ip
```

| Method | Strength | Weakness |
|---|---|---|
| Password | Simple and easy to deploy | Can be guessed through brute force |
| SSH keys | Strong cryptographic protection | Needs careful key management |

### Why attackers go after SSH

A successful SSH login gives an attacker a real account and a remote command line. From there they can explore files, steal information, install tools and move deeper into the network. That is a lot more than most single-application exploits give them.

### Connecting to the compromised host

This is the same machine from Task 1. Once I was in, I ran a few commands to see who I was on the box:

```shell-session
analyst@cort-srv:~$ whoami
analyst
analyst@cort-srv:~$ pwd
/home/analyst
analyst@cort-srv:~$ ls
analyst@cort-srv:~$ id
uid=1002(analyst) gid=1002(analyst) groups=1002(analyst),4(adm),27(sudo)
```

The home directory was empty. The `id` output shows that `analyst` is in the `adm` group (which is what lets the account read log files in `/var/log`) and in `sudo`.

<img width="983" height="808" alt="image" src="https://github.com/user-attachments/assets/6ee04d98-8367-4dee-aadb-a15ba7bc6699" />

**Question: What UID number do you see after running the id command on the compromised host?**

Answer: `1002`

## Task 3: Threat Actor's Side

The attackers did not exploit a flaw in the server. They used a much simpler idea, which is to keep trying passwords until one works. This is a **brute-force attack**: an attacker tries many possible passwords until they hit the right one. They do not need to know it beforehand. They rely on repeated guesses and automation. It sounds crude, but it works very well against weak passwords. Something like `password123` or `welcome1` can fall in seconds.

### What an attacker needs

- **The target:** the IP address or hostname running SSH
- **A username:** the account they want to get into
- **A password list:** common or leaked passwords to try

| Step | What happens |
|---|---|
| 1. Find SSH | The attacker finds a server with SSH exposed |
| 2. Choose a username | They pick a likely account |
| 3. Try passwords | Automated tools test many passwords |
| 4. Find a match | A working password gives access |

Guessing by hand with `ssh admin@10.10.10.10` and getting `Permission denied, please try again.` over and over is far too slow, so attackers automate it.

### Hydra

**Hydra** is a fast login cracker that supports many services, including SSH, FTP and HTTP. Penetration testers also use it in authorised tests to find weak passwords before a real attacker does.

```shell-session
hydra -l username -P passwords.txt ssh://server_ip
```

| Option | Meaning |
|---|---|
| `-l` | The username to test |
| `-P` | A file containing password guesses |
| `ssh://` | The service being tested |
| `server_ip` | The target machine |

The room's example targeted an account called `it-backup`. The line that matters in Hydra's output is the one that reports a valid login:

```
[22][ssh] host: 10.81.116.39   login: it-backup   password: Password321!
```

At that point the attacker has working credentials and can just SSH in. The SSH service itself was fine. The password protecting the account was easy to guess.

### Why brute force works

It does not break encryption or bypass SSH. It works when the account protection is weak enough for repeated guesses to find the answer. The room listed four things that decide whether it succeeds:

- **Password strength:** short, common passwords are easy to guess
- **Password reuse:** a password leaked from another service may work on SSH too
- **Available information:** knowing usernames or details about the organisation narrows the guesses
- **Automation:** Hydra can make thousands of attempts much faster than a person

**Question: Which tool do attackers regularly use for brute-force attacks?**

Answer: `Hydra`

## Task 4: Ready to Detect

The GET Bandits may have tried to hide, but every login attempt leaves a trace. Linux records SSH activity in **authentication logs**, which cover successful logins, failed passwords, invalid usernames and other authentication events. They will not stop an attacker, but they work like a security camera, showing what happened afterwards.

On this system SSH events go to `/var/log/auth.log`.

### The three log entries to know

| Log entry | Meaning |
|---|---|
| `Failed password` | A login attempt was made but the password was wrong |
| `invalid user` | The username does not exist on the system |
| `Accepted password` | A successful password login |

### Spotting brute-force behaviour

One failed login means nothing, since people forget passwords and mistype usernames all the time. The warning sign is hundreds of failures close together. The room listed the patterns to look for:

- The same IP address making many attempts
- Repeated attempts against the same username
- Attempts against many different usernames
- A successful login after many failures

The last one matters most. A run of failures followed by an `Accepted password` from the same source suggests the attacker found valid credentials.

One more point from the room is that this kind of investigation works because passwords were used. If authentication happens with keys, the logs may not show the same thing.

### Filtering with grep

Real logs have thousands of lines, so reading them top to bottom is not realistic. `grep` shows only the lines that match a keyword:

```shell-session
grep "Failed password" /var/log/auth.log
grep "Accepted password" /var/log/auth.log
```

Putting failed and successful logins together tells the whole story: who tried, how many times, and whether they got in.

### Practising on my own login first

Before opening the real evidence file, I wanted to see what these entries look like for something I had done myself. I logged out, then logged back in and typed two wrong passwords on purpose before using the right one. Then I went to `/var/log` and looked at `auth.log`. It showed the authentication failure, the two failed passwords, the accepted one and the new session opening for `analyst` (uid 1002).


Then I searched for the failed ones. My first attempt used `"Failed Password"` with a capital P and returned nothing, because `grep` is case-sensitive. With `"Failed password"` it found the two lines I expected.

```shell-session
analyst@cort-srv:/var/log$ grep "Failed password" /var/log/auth.log
2026-12-17T14:25:07.655877+00:00 cort-srv sshd[1422]: Failed password for analyst from 192.168.172.99 port 55968 ssh2
2026-12-17T14:25:13.090416+00:00 cort-srv sshd[1422]: Failed password for analyst from 192.168.172.99 port 55968 ssh2
```

<img width="1417" height="192" alt="image" src="https://github.com/user-attachments/assets/62d0e855-e8ed-40f4-ad3b-639b154c4598" />


I did the same for successful logins:

```shell-session
analyst@cort-srv:/var/log$ grep "Accepted password" /var/log/auth.log
2026-12-17T13:57:36.083626+00:00 cort-srv sshd[1144]: Accepted password for analyst from 192.168.172.99 port 42696 ssh2
2026-12-17T14:25:21.797184+00:00 cort-srv sshd[1422]: Accepted password for analyst from 192.168.172.99 port 55968 ssh2
```

<img width="1062" height="65" alt="image" src="https://github.com/user-attachments/assets/53a90b6a-3ea4-496d-94b7-ccb7caa3d746" />

This was my own activity, so there is nothing suspicious here. It was useful anyway, because it showed me the format of each entry (timestamp, hostname, process, event, user, source IP, port) before I had to read an attacker's.

### The real investigation: auth.log.1

The attack was in the rotated log, `/var/log/auth.log.1`, not the current one. It is a file, not a directory, so I read it with `grep` rather than `cd`.

It was huge, and even scrolling through it made the attack obvious, with a wall of failed passwords and invalid usernames. So I filtered:

```shell-session
grep "Failed password" /var/log/auth.log.1
```

<img width="1470" height="812" alt="image" src="https://github.com/user-attachments/assets/a8bbd84e-e096-4148-96a1-6aaa64574a98" />


The same line kept repeating from the same IP, a hundred times or more:

```
Failed password for invalid user it-admin from 192.168.130.54 port 49902 ssh2
```

Further down, from the same IP, there were failures for two more usernames:

```
Failed password for it-support from 192.168.130.54 port 50089 ssh2
Failed password for invalid user it-backup from 192.168.130.54 port 50270 ssh2
```

One source IP was trying through three usernames, which was the pattern the room described. Two of them, `it-admin` and `it-backup`, were `invalid user`, meaning they do not exist on the server. `it-support` had no `invalid user` tag, which meant it was indeed a real account and it matched what I had seen while looking around the system. None of these were runs of 5 or 10 attempts, each was hundreds.

Those were the failures. To see whether the attacker got in, and when, I searched for successful logins:

```shell-session
analyst@cort-srv:/var/log$ grep "Accepted password" /var/log/auth.log.1
2026-07-28T10:27:29.630578+00:00 cort-srv sshd[2036]: Accepted password for it-support from 192.168.130.54 port 50260 ssh2
2026-07-28T10:34:00.742491+00:00 cort-srv sshd[2355]: Accepted password for it-support from 192.168.130.54 port 50600 ssh2
```

<img width="1065" height="53" alt="image" src="https://github.com/user-attachments/assets/bdedfd4a-04be-4af8-ad62-05efa7830b92" />

Two successful logins, both as `it-support` and both from the same IP as before, `192.168.130.54`. The first one was on 28 July 2026 at 10:27:29, so that is when the password was cracked. The second login at 10:34:00 shows the attacker coming back to the account after the first session.

### Answers

**Question: Was the server actually under a brute-force attack? (Answer Format: Yea/Nay)**

Answer: `yea`

**Question: Which IP address was used for the brute-force attack?**

Answer: `192.168.130.54`

**Question: Which users were targeted by the brute-force attack? List them in alphabetical order.**

Answer: `it-admin, it-backup, it-support`

**Question: Which of the user accounts actually exists on the system?**

Answer: `it-support`

**Question: When was the active user's password first cracked during the brute-force attack? (Answer Format: YYYY-MM-DD HH:MM:SS)**

Answer: `2026-07-28 10:27:29`

## How the pieces fit together

| Evidence | What it told me |
|---|---|
| Hundreds of `Failed password` lines | A brute-force attack was running |
| One source IP, `192.168.130.54` | A single machine was behind it |
| `invalid user` on `it-admin` and `it-backup` | The attacker was guessing usernames, and those accounts do not exist |
| No `invalid user` on `it-support` | This is a real account |
| `Accepted password` for `it-support` | The attacker got in |
| Earliest accepted timestamp | When the password was cracked |

## Tools and commands

| Goal | Command or tool |
|---|---|
| Connect to a server over SSH | `ssh username@server_ip` |
| Connect with a private key | `ssh -i id_rsa.pem username@server_ip` |
| Brute-force SSH (authorised testing only) | `hydra -l username -P passwords.txt ssh://server_ip` |
| Check who I am and my groups | `whoami`, `id` |
| Find failed logins | `grep "Failed password" /var/log/auth.log` |
| Find successful logins | `grep "Accepted password" /var/log/auth.log` |
| Read an older rotated log | `grep "<keyword>" /var/log/auth.log.1` |

## Key Takeaways

- SSH is how administrators manage servers remotely, so a stolen SSH login gives an attacker a real foothold.
- A brute-force attack does not break SSH. It guesses the password, and it works when the password is weak.
- Hydra automates the guessing, and penetration testers use it too, but only with permission.
- `Failed password` is a wrong password, `invalid user` means the account does not exist, and `Accepted password` is a successful login.
- One failed login is normal. Hundreds from one IP, several usernames being tried, and a success after many failures are the signs of an attack.
- `grep` is case-sensitive, so `"Failed Password"` finds nothing. Match the case exactly.
- Always check the rotated logs such as `auth.log.1`, because the evidence may not be in the current file.
- Always compare the failed and successful attempts from the same IP. The failures show the attack and the success shows the damage.
- Key-based authentication is harder to brute-force, but it also changes what the logs show. This point is from the room.
- Reading the failed and accepted lines of my own login first made the attacker's lines much easier to read. This is my own observation, not from the room.
- The attacker went back into `it-support` seven minutes after the first login. I did not look at what they did in those sessions, since the room only asked when the password was cracked.
