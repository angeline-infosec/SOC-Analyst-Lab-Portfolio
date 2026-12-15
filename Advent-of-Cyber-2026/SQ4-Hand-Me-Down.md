# [SQ4: Hand-Me-Down](https://tryhackme.com/room/sq4-hand-me-down-t18) - TryHackMe

Platform: ![TryHackMe](https://img.shields.io/badge/TryHackMe-1abc9c?style=flat-square) | **Event:** Advent of Cyber 2026 Side Quests, Cypher Creek | **Category:** Windows Reverse Engineering 

## Scenario

Sheriff Hashley hands me TBL-JUMP-01, a jumpbox a former contractor used to manage. He piloted his own "device-health monitoring" software on it, but his contract wasn't renewed and nobody has the local admin password. I only get a plain, non-admin user account on an isolated box. The job is to log in, find the monitoring agent's licence key (user flag), work out what the agent actually does, and get to the root flag.

This write-up covers everything through the user flag. I'll come back for the rest.

## Getting In

I opened the attack box version since it was easier. 

If you'd rather RDP in from Kali, open your terminal and turn on your vpn, then in another terminal type ```remmina``` and press enter. 

If you don't have remmina installed:
```
sudo apt update && sudo apt install remmina
```
When the remmina window opens, pick RDP from the drop-down option, enter the machine IP, accept the certificate, and log in with the given username, password, and domain IP.


## Poking Around First

I didn't have a plan at first, so I just clicked around the machine. The first question in the room was "What is the monitoring agent's licence key?" which I realised is basically the agent's ID card, a unique code it uses to authenticate itself and send data back to whatever dashboard it reports to.

## Finding the Service

I opened PowerShell and searched for anything that looked like the monitoring software:

```
Get-Service | Where-Object {$_.DisplayName -like "*device*" -or $_.DisplayName -like "*health*" -or $_.DisplayName -like "*timberline*"}
```

<img width="621" height="341" alt="image" src="https://github.com/user-attachments/assets/a75b3544-9157-4c7d-9878-87a48fa693a6" />

One entry stood out: `TimberlineDHS`, Timberline Device Health Service, and it was running. I checked what account it runs as and where it actually lives on disk:

```
Get-WmiObject win32_service | Select Name, StartName, PathName | Where-Object {$_.Name -eq "TimberlineDHS"}
```

<img width="615" height="148" alt="image" src="https://github.com/user-attachments/assets/dd205a87-90e3-4ab7-bfca-7f9f338835f2" />

It came back as `LocalSystem`, hosted through `svchost.exe -k TimberlineGroup`. So this "pilot" health agent runs with full SYSTEM rights, while I'm sitting here as a plain non-admin user. That gap is worth remembering.

## Program Files and ProgramData

I browsed to `C:\Program Files\Timberline Systems\` and found a `Device Health` folder, with a locked `core` folder inside (admin only) and an app called `TimberlineHealthTray.exe`. Running it just opens a small health check window: host, IP, asset tag, status (Healthy), debug logging (Off), last check-in, version, and "managed by Timberline Systems."

<img width="645" height="467" alt="Screenshot 2026-12-15 171259" src="https://github.com/user-attachments/assets/2aa7d95f-89b5-463f-a305-bc4977355bf2" />

Then I checked `C:\ProgramData\Timberline Systems\Device Health\`, which had three folders: `config` (locked, admin only), `logs` (empty), and `crashdumps`, which had a file called `svchost.exe.4392.dmp`. A `.dmp` file isn't something you can just open, it needs a debugger, which is exactly why Debugging Tools for Windows (WinDbg) is sitting on this box.


## Cracking Open the Crash Dump

WinDbg is Microsoft's own debugger. It lets you load a crash dump or a live process and look at what the code was actually doing at the machine level (registers, memory, disassembly) instead of just reading source.

I opened WinDbg, loaded `svchost.exe.4392.dmp` through File > Open Crash Dump, and ran the automated triage command:

```
!analyze -v
```

<img width="635" height="477" alt="Screenshot 2026-12-15 173031" src="https://github.com/user-attachments/assets/c4b862b3-f32f-41cb-8f69-353e0736b156" />

The faulting module wasn't svchost.exe itself (that's just the host process), it was `timberlinehealthcore.dll`. The exception was `c0000409`, a stack cookie check failure, meaning a buffer got overrun and Windows caught it before anything worse happened. It crashed inside a function called `GatherSessionAssetInfo`, which lines up with the asset info (host, IP, asset tag) the tray app shows.

## Pulling the Licence Key From Memory

A crash dump captures the process's memory at the moment it died, and that includes its environment variables as plain strings. Since the agent sets one called `TDHA_LICENCE_KEY`, I searched the dump for it directly instead of exporting the file anywhere:

```
s -u 0 L?7fffffffffffffff "TDHA_LICENCE_KEY="
```

That gave back an address: `00000235\`443b9fe0`. I made a mistake here the first time around and ran `du` on just the second half (`443b9fe0`), without the `00000235` prefix, which gave back nothing but question marks. The address WinDbg prints is one full 64-bit value split with a backtick for readability, not two separate numbers. Once I ran `du` with the whole thing:

```
du 00000235`443b9fe0
```

it printed the licence key straight out of memory.

<img width="646" height="265" alt="Screenshot 2026-12-15 174528" src="https://github.com/user-attachments/assets/bc55eea7-150d-453e-86b9-a18e9bf5681b" />


## I Stopped

This is as far as I've documented for now. The next part is the actual privilege escalation: triggering a hidden debug/support mode on the agent, finding a leaked SYSTEM process handle in System Informer, and using it to get to root. I didn't get it fully written up yet, partly ran out of time and partly got stuck figuring some of it out properly rather than just copying steps, so I'm leaving this here for now. I'll come back and finish the root section, with a plain-language breakdown of what the whole vulnerability means and how you'd defend against it.
