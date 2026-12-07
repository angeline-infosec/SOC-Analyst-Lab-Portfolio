# [Box Office](https://tryhackme.com/room/sq2-box-office-4npjbgdt) - TryHackMe

**Platform:** ![TryHackMe](https://img.shields.io/badge/TryHackMe-1abc9c?style=flat-square) | **Event:** Advent of Cyber 2026, Side Quest 2 | **Category:** File Forensics | **Difficulty:** Medium | **Topic:** MP4 box structure, hidden data, ELF header

## Scenario

By morning the whole diner in Cypher Creek knew that somebody had finally beaten the game. Then the TV over the counter cut out and the Bandit Yeti, broadcasting from the top of Mt. Ransommit, sent a video message with a rhyme. The rhyme says the video is hiding a part of the key to the climb, and tells you to look deep within. Whatever he is hiding is in the tape, and finding it takes you another 100m up the mountain.

## Objectives

- Find the key the Yeti hid in his video message
- Recover his code and submit it

**Rules:** the scope is the video only, there is no target machine, and the flag format is `ABC-DEFGH` (three letters, a hyphen, five letters) instead of `THM{...}`.

## Task 1: Getting the video

I started the AttackBox and, out of habit, ran an nmap scan on its IP. It only showed the AttackBox's own services (SSH, dnsmasq and an Amazon DCV web page), since there is no target machine in this challenge, so there was no point, I just did it out of habit.

The room says getting the video onto the AttackBox is up to me. I found it easier to use my Kali VM, so I opened the room in the VM's browser and Downloaded the task files. It did not download anything. It opened a 46 second video in the page instead. When I refreshed, the link had expired (the error said the request had expired, with an expiry of 120 seconds), so I saved the video to my Downloads folder straight away. The file is called `challenge-1794812965658.mp4`.

<img width="1892" height="882" alt="image" src="https://github.com/user-attachments/assets/1dc4d7bf-bffa-4c7f-8bba-197467d33ccc" />


## Task 2: Looking deep within

### First checks

The room's rhyme says to look deep within, so I started with the some checks on the file.

I ran `exiftool` on it, which reads the metadata stored in a file. It showed a 46 second MP4 with H.264 video (1920x1080, 25 fps) and AAC audio, and the dates were all zeros. Nothing in it stood out or pointed anywhere.

```
exiftool challenge-1794812965658.mp4
```

I installed `ffprobe` on my VM and ran it, which lists the streams inside a media file. It showed one video stream and one audio stream and nothing else, so there is no hidden subtitle or data track.

```
ffprobe -hide_banner challenge-1794812965658.mp4
```

Then I searched the raw bytes for text in the shape of the flag, three capital letters, a hyphen and five capital letters. It printed nothing.

```
strings -n 6 challenge-1794812965658.mp4 | grep -E '[A-Z]{3}-[A-Z]{5}'
```

### Looking at the file's structure

An MP4 file is built from boxes. Each box starts with a 4 byte size and a 4 byte type, and the data follows. A player skips boxes it does not need, which makes the structure a possible place to hide something. I wrote a short Python script (`yeti.py`) that walks the boxes at the top level of the file and prints the offset, size and type of each:

```python
import struct

with open("challenge-1794812965658.mp4", "rb") as f:
  data = f.read()

pos = 0
while pos < len(data):
  size, box_type = struct.unpack(">I4s", data[pos : pos + 8])
  print(
      f"Offset: {pos:<10} Size: {size:<10} Type:"
      f" {box_type.decode(errors='replace')}"
  )
  if size == 0:
    break
  pos += size
```

| Offset | Size | Type |
|---|---|---|
| 0 | 32 | ftyp |
| 32 | 36417 | moov |
| 36449 | 8 | free |
| 36457 | 9809438 | mdat |
| 9845895 | 7487 | free |


The video itself is in `mdat`. The `free` box is where it gets odd. Apple's QuickTime File Format documentation says `free` boxes mark unused space and that a player may safely skip them. The first one is only 8 bytes, which is a header with nothing inside. The last one is 7487 bytes and sits after the video data, at the very end of the file. A player ignores it, so the video still plays normally while anything inside it stays out of sight.

As a check, the size of `mdat` minus its 8 byte header is 9809430, which matches the media data size `exiftool` reported. This is my own check, and it means nothing extra was added inside the video data.

### The note inside the box

That last `free` box starts at offset 9845895. Its header takes 8 bytes, so the contents start at 9845903 and run for 7479 bytes. I wrote `extract.py` to copy them into their own file:

```python
with open("challenge-1794812965658.mp4", "rb") as f:
    data = f.read()

payload = data[9845903:]
print(len(payload))
open("free_payload.bin", "wb").write(payload)
```

It printed `7479`. I ran `file` on the result, which only said `data`, and then looked at the start of it with `xxd`:

```
file free_payload.bin
xxd free_payload.bin | head
```

The first bytes were readable text, a verse from the Yeti. I tried `cat` on the whole file, but most of it is binary and prints as noise, so I used `xxd` for the rest.

```
A video I leave for the fools who ascend,
but films become fangs when the first bytes you bend.
Strike the head from the reel, sixty-four runes overwrite,
and the elf beneath wakes to greet you tonight.
```
<img width="605" height="390" alt="image" src="https://github.com/user-attachments/assets/3ae3466a-5055-48b8-83d6-1abcb8507d76" />


Below the verse was a long line of hex that began with `7f454c46`.

### The hex is an ELF header

The first four bytes of an ELF file are `0x7f`, `E`, `L`, `F`, which is how Linux recognises a program (this is in the `elf(5)` man page). So the hex is the beginning of a Linux program written out as text. The verse is the instruction: strike the head from the reel, so the first 64 bytes of the video, and overwrite them with the 64 bytes of hex. The elf beneath then wakes, so I expected the rest of the program to already be inside the file.

I wrote `build.py` to do that. It reads the hex out of the payload, turns it into real bytes and puts them over the start of the video, saving the result as a new file so the original stays untouched:

```python
import re

with open("free_payload.bin", "rb") as f:
    payload = f.read()

m = re.search(rb"7f454c46[0-9a-fA-F]+", payload)
header = bytes.fromhex(m.group().decode())
print(len(header))

with open("challenge-1794812965658.mp4", "rb") as f:
    video = f.read()

with open("yeti_patched", "wb") as f:
    f.write(header + video[len(header):])
```

It printed `64`, which matches the verse. I checked the new file with `file`:

```
file yeti_patched
yeti_patched: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), statically linked, no section header
```

So 64 bytes turned the video into a working Linux program.


### Running it

Since it is a program from a challenge, I ran it inside my Kali VM and not on my main computer:

```
chmod +x yeti_patched
./yeti_patched
```

It is a small puzzle game in the terminal. A room is drawn under a banner, with a row of letter tiles across the top reading `BCD FGHIJ`, four crates marked A, B, C and D, and me as `@`. The screen says to push crates A, B, C and D onto the letter tiles and that their final positions must ascend from left to right. It also shows an example of what the flag looks like. The controls are the arrow keys or `wasd` to move, `u` or `z` to undo, `r` to reset and `q` to quit.

<img width="562" height="466" alt="image" src="https://github.com/user-attachments/assets/a530f214-9e10-4e80-a5e6-c924e3869776" />

The tile row has three tiles, then a wall, then five tiles. That is the same shape as the flag format, with the wall as the hyphen. So the flag is read along the top row: write the crate's letter where a crate sits on a tile, write the tile's own letter where there is no crate, and put a hyphen at the wall.

### Solving the puzzle

I could not work out the crate pushes by hand, and this is where I needed help.

- I found a public walkthrough partway through. I used it to confirm I was on the right path (the extra `free` box, the ELF header swap and that the program is a puzzle). It is a secondary source and I could not check who wrote it. It leaves the flag out and I did not copy anything from it.
- I used an AI assistant for the puzzle itself. It read the layout of the room from my screenshot and ran a search through every possible sequence of crate pushes. The search found exactly one arrangement that follows the rules.

The final arrangement has crate A on the tile labelled `D`, crate B on `F`, crate C on `I` and crate D on `J`. I read the code along the top row as described above and submitted it, and the room accepted it.

I did the file analysis myself. For the puzzle, I understand the idea of what the search does (it tries every push until all four crates are on tiles in order), but I did not write or run that code myself.

## Answers

What code was the Yeti hiding in his tape?
`***-*****` 

## How the pieces fit together

| Step | What it gave me |
|---|---|
| exiftool, ffprobe, strings | Nothing hidden in the metadata, the streams or the plain text |
| Walking the MP4 boxes | A 7487 byte `free` box after the video data |
| Dumping that box | A verse from the Yeti and a long line of hex |
| `7f454c46` | The hex is an ELF header, a Linux program |
| Swapping the first 64 bytes | The video became a runnable program, a terminal puzzle |
| Solving the puzzle | The code, read along the top row of tiles |

## Tools I used and what they are for

| Tool | What it is | What I used it for here | When to use it |
|---|---|---|---|
| `exiftool` | Reads the metadata a file stores about itself | Checked the video for author, dates or comments | First step on almost any file |
| `ffprobe` | Lists the container and streams inside a media file | Confirmed only one video and one audio stream | When you want to know what a video or audio file contains |
| `strings` | Prints the readable text found inside a file | Searched for text in the flag's shape | Quick check for plain-text secrets in any binary file |
| `grep -E` | Searches text for a pattern | Matched three capitals, a hyphen and five capitals | Filtering large output for something you know the shape of |
| `file` | Identifies a file's type from its contents | Said `data` for the payload and `ELF 64-bit` for the patched file | When you have a file and no idea what it is |
| `xxd` | Shows a file's raw bytes in hex with readable text beside them | Read the start of the payload | When you need to see exactly what is in a file, especially binary |
| Python `struct` | Reads raw bytes as numbers and text | Walked the MP4 boxes in `yeti.py` | When no ready-made tool shows the structure you want |
| `chmod +x` | Marks a file as runnable | Made the patched file executable | Before running any program you have built or downloaded |


## Key Takeaways

- Container formats let players skip things they do not need, so a `free` box can hide data while the video plays normally. Walk the box structure and do not stop at the streams.
- Magic bytes tell you what a file is. `7f454c46` means ELF.
- The same file can be a video or a program depending on its first 64 bytes. File structure matters more than the extension.
- Run unknown programs inside a VM. This one was a game, but I could not know that before running it.
- A tool or an AI can get you through a hard step, but you should check the result yourself. Here the room accepted the code.
- Because the code was reached by exact search, it is the only arrangement the rules allow. This point is my own inference from the search result.


## Q&A

1. Where can data hide in an MP4 file, and why?
   
An MP4 is built from boxes, each starting with a size and a type, and a player skips the boxes it doesn't need. Apple's QuickTime File Format documentation says free boxes only mark unused space and a player may safely skip them. So anything stored in one stays invisible during playback. I used Apple's documentation because MP4 boxes follow the same layout, and I did not check the MP4 standard itself.

3. How did you decide to look at the file's structure and not at the picture?
   
I started with the cheap checks. exiftool, ffprobe and a strings search for the flag format all found nothing. The rhyme said to look deep within, which suggested the file's structure and not what it shows on screen. I did not check the audio spectrogram or the individual frames, so I can't say whether anything is there.

4. How did you find the hidden data?
   
I wrote a short Python script that lists every top-level box with its offset and size. The first free box was 8 bytes, which is only a header. The last one was 7487 bytes and sat after the video data. That was the part of the file I couldn't explain, so I extracted it.

5. What does 7f454c46 mean?
   
The first four bytes of an ELF file are 0x7f, E, L, F, as the elf(5) man page says. ELF is the Linux program format, so the hex string was the start of a program written out as text.

6. Why did changing 64 bytes turn a video into a program?
   
The ELF header always sits at the very start of the file, and Linux identifies a program by it. After I overwrote the first 64 bytes, the file command reported an ELF 64-bit executable. The change decided how the file was identified, while the rest of the bytes stayed as they were.

7. Did you check the program before you ran it?
   
No. I ran it inside my Kali VM so it could not touch my main computer, but I did not analyse it first. A public walkthrough I found said it only uses terminal and basic system calls, but I couldn't verify that and it is a secondary source. Next time I would inspect an unknown binary before running it, even in a VM.

8. How could a defender spot something like this?
   
In my view, a defender could list a media file's boxes and flag anything unexpected, such as a large free box or data after the main media box. They could also compare what a file claims to be with what it is, and check that the file size is accounted for. These are my own suggestions and not from the room.

9. Where did you use AI, and how did you verify the result?
   
I used an AI assistant for the puzzle step. It read the room layout from my screenshot and searched every crate push to find the one arrangement that satisfies the rules. I did the file analysis myself. I verified the result by submitting it, and the room accepted it. I understand what the search does, but I didn't write or run it.
