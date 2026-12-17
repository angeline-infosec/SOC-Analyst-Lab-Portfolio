# [Unwrap the Evidence](https://tryhackme.com/room/digitalforensics-aoc2026-0hl4xr6ed8) - TryHackMe

**Platform:** ![TryHackMe](https://img.shields.io/badge/TryHackMe-1abc9c?style=flat-square) | **Event:** Advent of Cyber 2026 | **Topic:** Digital forensics, magic bytes, file metadata and hidden data

## Scenario

The GET Bandits have cut the power and McSkidy's SOC hall is running on a dying backup generator. In the dark, she manages to recover a single file the bandits left behind on a machine at the power grid, but it is damaged and nothing will open it.

That file is the only lead. Hidden inside it is the intel she needs to strike back and switch the town's power back on. My job was to bring the file back to life and pull out every secret it was hiding.

## Learning Objectives

- Understand how a computer really identifies a file, and why a file can appear "broken"
- Repair a corrupted file by hand and open it
- Read the hidden information a file remembers about itself
- Uncover and extract data secretly hidden inside a file

## Task 1: Introduction

This room is digital forensics, which is examining a file the way a detective examines a crime scene, looking for what was left behind, what was hidden and what it says about what happened.

I clicked on Start Machine and the AttackBox opened in a split-screen view. I waited for it to fully boot before starting.

## Task 2: Bringing the Evidence Back to Life

### Why a file can look broken

When attackers want to hide what a file contains, one of the simplest things they can do is deliberately corrupt it. A corrupted file refuses to open and looks like useless junk, but the data inside is usually still intact and can often be repaired. This room focuses on the most common case, where the **magic bytes** at the very start of the file are damaged.

The name of a file, including its extension like `.jpg`, is only a label and anyone can rename it. Forensic tools ignore the name and read the first few bytes of the file instead. That hidden signature is the magic bytes (also called the file signature). Every file type starts with its own, so the start of a file works like its ID card.

| File Type | Magic Bytes (Hex) | Readable Marker |
|---|---|---|
| JPEG image | `FF D8 FF` | JFIF / Exif |
| PNG image | `89 50 4E 47` | PNG |
| PDF document | `25 50 44 46` | %PDF |
| ZIP archive | `50 4B 03 04` | PK |

If those first bytes are damaged, every program fails to recognise the file and refuses to open it, even though the real data is untouched. The investigator's job is to work out what the file really is and put the signature back.

There are two ways to identify the file:

- **Part of the signature survives.** Match the leftover bytes directly against the table.
- **The whole signature is wiped.** Use the readable marker (like JFIF or %PDF) instead, find that file type in the table and restore its full signature.

The room's example was a PDF where only the first byte was wiped to `00`. The bytes `50 44 46` were still there, so the missing byte had to be `25`. The real evidence was not that kind to me, which I'll get to below.

### Looking at the evidence

I opened the terminal, moved into the Desktop folder and listed it. There were two files, `grid_dump` and `mate-terminal.desktop`.

```shell-session
ubuntu@tryhackme:~$ cd Desktop
ubuntu@tryhackme:~/Desktop$ ls
grid_dump  mate-terminal.desktop
```

To see what kind of file each one was, I used the `file` command, which looks at the actual contents of a file and not its name.

```shell-session
ubuntu@tryhackme:~/Desktop$ file grid_dump
grid_dump: data
```

<img width="760" height="280" alt="image" src="https://github.com/user-attachments/assets/eb4cb24d-1f2e-4ba8-85dd-b3d3b09a8c32" />


```shell-session
ubuntu@tryhackme:~/Desktop$ file mate-terminal.desktop
mate-terminal.desktop: a xdg-open script, ASCII text executable
```

<img width="855" height="307" alt="image" src="https://github.com/user-attachments/assets/0b9d2453-6fa2-45f8-8623-83a84cf6021f" />

`data` is the system's way of saying it has no idea what the file is. That makes sense when I compare it with the second file, which has a proper, sensible description. It confirmed that `grid_dump` had been tampered with.

### Reading the raw bytes

To find out what it really was, I had to look at the raw bytes with `xxd`, which shows a file as hexadecimal on the left and any readable text on the right. I tried a few ways of running it:

- `xxd grid_dump` for the whole file
- `xxd grid_dump | less` for an easy scrollable view
- `xxd grid_dump | head -2` to show only the first two lines

Running the plain `xxd grid_dump` showed me something I did not expect at the very end of the file. There was readable text sitting after all the image data:

```
00092b20: 6e64 6974 7320 6e6f 7465 3a20 7661 756c  ndits note: vaul
00092b30: 7420 6b65 7920 6973 2062 6c34 636b 3075  t key is bl4ck0u
00092b40: 740a                                     t.
```

<img width="907" height="125" alt="image" src="https://github.com/user-attachments/assets/dac64074-4cf3-4e78-a9a0-dd614e81c6bd" />


That reads **GETBandits note: vault key is bl4ck0ut**, a vault key in plaintext. I kept it in mind because it looked like something I would need later.

Then I ran `xxd grid_dump | head -2` to look at the first two lines:

```shell-session
ubuntu@tryhackme:~/Desktop$ xxd grid_dump | head -2
00000000: 0000 00e0 0010 4a46 4946 0001 0100 0000  ......JFIF......
00000010: 0000 0000 ffe1 0136 4578 6966 0000 4d4d  .......6Exif..MM
```

<img width="938" height="77" alt="image" src="https://github.com/user-attachments/assets/f48f3439-15e1-482a-9f6c-47d6e3642db0" />


The first bytes were `00 00 00`, so the start of the signature had obviously been wiped and there was nothing left to match against the table. That meant I had to use the readable marker instead. On the right-hand side I could see **JFIF** and **Exif**, which in the table belong to a **JPEG image**, whose signature is `FF D8 FF`.

### Repairing it with hexedit

Now that I knew it was a JPEG, I repaired it with `hexedit`, a hex editor that lets you view and change individual bytes of a file.

```shell-session
ubuntu@tryhackme:~/Desktop$ hexedit grid_dump 
```


The tip from the room is that the cursor starts on the very first byte. You use the arrow keys to move to the byte you want to change and simply type the new hex value over it. When you are done, press Ctrl + X to exit and Y to save, or Ctrl + C to leave without saving.

I typed `FF D8 FF` over the first three bytes. The fourth byte, `E0`, was already correct, so the start of the file became `FF D8 FF E0`, which is exactly how a JFIF JPEG begins. Then I pressed Ctrl + X and Y to save.

<img width="807" height="40" alt="image" src="https://github.com/user-attachments/assets/182f2d2b-7e0f-4dc2-98af-d713ee21b4ca" />


To check the repair, I ran `file` again:

```shell-session
ubuntu@tryhackme:~/Desktop$ file grid_dump
grid_dump: JPEG image data, JFIF standard 1.01, aspect ratio, density 0x0, segment length 16, Exif Standard: [TIFF image data, big-endian, direntries=6, xresolution=86, yresolution=94, resolutionunit=1, GPS-Data], baseline, precision 8, 1200x924, components 3
```

<img width="950" height="168" alt="image" src="https://github.com/user-attachments/assets/aa4cd7c3-e746-4b48-9ccd-31d049af482f" />


The file was recognised again. I closed the terminal and opened the image. It showed a picture of a power plant with a red label across the bottom, and its properties panel was available too.

<img width="951" height="752" alt="image" src="https://github.com/user-attachments/assets/6c6ba575-3c95-41e3-9824-246aba16cedf" />


### Answers

| Question | Answer |
|---|---|
| What does the system report the file type as before repairing it? | `data` |
| What type of file is the evidence? | `JPEG` |
| What is the full magic byte signature restored? | `FF D8 FF` |
| What did the bandits name this operation? | `OPERATION-BLACKOUT` |

## Task 3: What the File Remembers

Repairing the file was only the beginning. A file quietly records a lot about itself, and that data about data is called **metadata**. For photos it is stored in a standard called **EXIF** (Exchangeable Image File Format), which cameras and phones write into every picture automatically. It can include the exact time the photo was taken, the device that took it and sometimes the location. People forget it is riding along inside their files, and it has cracked many real investigations.

The tool for reading it is `exiftool`. Running it with no options prints everything it can find, which is a long list, so a better habit is to ask only for the fields you care about, like `-DateTimeOriginal` and `-GPSPosition`.

One thing to watch is that the GPS position comes out in degrees, minutes and seconds (the "deg" format), which online maps will not accept when pasted. Adding `-c "%.6f"` gives decimal coordinates instead. A map expects them as `latitude, longitude`, and any value marked West or South needs a minus sign in front of it.

### Reading the metadata

I first ran `exiftool grid_dump` against the repaired file to see everything.

```shell-session
ubuntu@tryhackme:~/Desktop$ exiftool grid_dump
```

<img width="942" height="631" alt="image" src="https://github.com/user-attachments/assets/0c0b79dd-9e92-42a2-b3e2-7540f82eeb37" />


The image properties window had already shown me GPS data when I opened the picture, so I had seen the location before running the command.

<img width="485" height="513" alt="image" src="https://github.com/user-attachments/assets/ce0e8a2b-e7c3-407a-99b6-6c60f064cad0" />


Then I narrowed it down to only what I needed, the date and time the bandits struck and where they were:

```shell-session
ubuntu@tryhackme:~/Desktop$ exiftool -DateTimeOriginal -GPSPosition grid_dump
Date/Time Original              : 2026:12:15 03:47:22
GPS Position                    : 51 deg 30' 26.64" N, 0 deg 7' 40.08" W
```


To get coordinates I could paste into a map, I asked for decimal form:

```shell-session
ubuntu@tryhackme:~/Desktop$ exiftool -c "%.6f" -GPSPosition grid_dump
GPS Position                    : 51.507400 N, 0.127800 W
```

<img width="931" height="172" alt="image" src="https://github.com/user-attachments/assets/86dc8709-171d-47e8-8774-4a39454ad8ef" />


The longitude is West, so it needs a minus sign, which makes the pair `51.507400, -0.127800`. I pasted that into Google Maps and it dropped a pin on London.

<img width="492" height="610" alt="image" src="https://github.com/user-attachments/assets/71dce919-7b2d-40bc-b0b0-3773ab7e62e5" />


### Answers

| Question | Answer |
|---|---|
| What is the original date and time the photo was taken? | `2026:12:15 03:47:22` |
| Which city do the GPS coordinates point to? | `London` |

## Task 4: The Bandits' Hidden Stash

Skilled attackers rarely leave important information in the open, they hide it. Every file is just a long stream of bytes, so a readable note or even an entire second file can be tucked away inside something as innocent as a photo. A casual glance would never find it, but an investigator knows which tools to reach for.

### Finding hidden text with strings

The `strings` command scans the raw bytes of a file and prints anything that forms readable text. It is one of the first tools an analyst uses on a suspicious file, because file names and hidden notes often sit in plain sight among the raw data. In the room's example, a file name like `secret_note.txt` showed up inside a photo. A normal photo does not contain another file's name, so that is a strong hint that a whole file is hidden inside. The name can also appear more than once with odd characters attached, which is just the hidden file's internal record-keeping.

I ran `strings grid_dump` on the evidence. Among the random junk was the same note I had already spotted in `xxd`: **GETBandits note: vault key is bl4ck0ut**. So the vault key can be found with either `xxd` or `strings`, since it was sitting in the raw bytes both times. Next to it was a file name, `orders.txtUT`, which meant a whole file was hidden inside this image.

<img width="730" height="611" alt="image" src="https://github.com/user-attachments/assets/4c4d2049-e4e0-4def-87ea-8d7f9b6a1592" />


### Confirming it with binwalk

To confirm the hidden file, I used `binwalk`, which searches a file for the signatures of other files buried inside it.

```shell-session
ubuntu@tryhackme:~/Desktop$ binwalk grid_dump
```

<img width="942" height="301" alt="image" src="https://github.com/user-attachments/assets/74c758d8-e3a4-4d56-beac-30b79336fdcd" />


The first line is the JPEG itself. The TIFF line is just part of the photo's own metadata and is nothing hidden. The third line is the important one, a **Zip archive** hiding inside the image, and the thing to remember is that the hidden file is the zip, while `orders.txt` is only the name of the file inside it. The room also says to always trust what `binwalk` reports in the description column.

### Extracting it

I tried `unzip grid_dump` straight away and it asked for a password for `orders.txt`. I had missed the word "encrypted" in the `binwalk` description, which was already warning me about this. I remembered the note from the raw bytes and tried `bl4ck0ut` as the password, and it worked.

```shell-session
ubuntu@tryhackme:~/Desktop$ unzip grid_dump
```

```
ubuntu@tryhackme:~/Desktop$ cat orders.txt
```

<img width="961" height="318" alt="image" src="https://github.com/user-attachments/assets/242699f6-c5d7-41b0-921d-bea1b1319e04" />

The warning about extra bytes at the beginning is normal. It is `unzip` noticing the image data in front of the archive. If you would rather give the password up front, the room mentions the `-P` option, like `unzip -P thepassword file.jpg`. Also, a locked archive is a good hint that the password is hidden somewhere nearby, which is exactly what happened here.

The note gave me the bandits' command and control server and what McSkidy has to do to bring the lights back.

### Answers

| Question | Answer |
|---|---|
| What password was hidden inside the file? | `bl4ck0ut` |
| According to `binwalk`, what type of file is hidden inside the image? | `zip` |
| What is the IP address of the GET Bandits' control server? | `10.10.13.37` |
| What must be disabled to restore the power? | `grid lockout` |

## How the pieces fit together

| Step | What it gave me |
|---|---|
| `file` and `xxd` | The file was `data`, the first three bytes were wiped and the JFIF marker showed it was a JPEG |
| `hexedit` | Restored `FF D8 FF` so the image opened and showed OPERATION-BLACKOUT |
| `exiftool` | The date and time of the attack and GPS coordinates pointing to London |
| `strings` and `xxd` | The vault key `bl4ck0ut` and the name of a hidden file |
| `binwalk` and `unzip` | An encrypted zip with `orders.txt`, which gave the C2 server and what to disable |

## Tools and commands

| Goal | Command or tool |
|---|---|
| Identify what a file really is | `file <file>` |
| View the raw bytes of a file | `xxd <file>`, or `xxd <file> \| head -2` for the first two lines |
| Repair the magic bytes | `hexedit <file>`, then Ctrl + X and Y to save |
| Read all metadata | `exiftool <file>` |
| Read only the date and GPS position | `exiftool -DateTimeOriginal -GPSPosition <file>` |
| Get map-ready decimal coordinates | `exiftool -c "%.6f" -GPSPosition <file>` |
| Print readable text from a file | `strings <file>` |
| Find files hidden inside a file | `binwalk <file>` |
| Extract a hidden zip | `unzip <file>`, or `unzip -P <password> <file>` |

## Key Takeaways

- A file's name is only a label. What it really is lives in the magic bytes at the start, and forensic tools read those instead of the extension.
- A file reported as `data` has no recognisable signature, which is a sign it was tampered with, and the data inside is usually still intact.
- When the whole signature is wiped, the readable marker (JFIF, %PDF and so on) still tells you what the file is, so you can restore the signature from the table.
- Photos carry EXIF metadata such as the time and GPS location, and it can place someone at a scene. Strip it before sharing a photo anywhere public.
- `-c "%.6f"` gives decimal coordinates for a map, and any West or South value needs a minus sign.
- `strings` and `xxd` can both reveal readable text hidden in the raw bytes, including file names that point to a second file.
- `binwalk` confirms hidden files, and the word "encrypted" in its description means a password is needed.
- A password left in the same file is a mistake the bandits made. Attackers lock the archive and then leave the key nearby, so look around it.
- This room is a good follow-up to my [OhSINT](https://github.com/angeline-infosec/offensive-techniques-red-team-labs/blob/main/OhSINT.md) and Open House write-ups, which also used file metadata to find a person. This time the metadata and hidden data pointed to the attackers instead.
