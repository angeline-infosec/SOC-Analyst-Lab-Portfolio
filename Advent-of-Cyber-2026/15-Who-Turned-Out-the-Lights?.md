# [Who Turned Out the Lights?](https://tryhackme.com/room/networktrafficanalysis-aoc2026-f9nsphgbrg) - TryHackMe

**Platform:** ![TryHackMe](https://img.shields.io/badge/TryHackMe-1abc9c?style=flat-square) | **Event:** Advent of Cyber 2026 | **Topic:** Packet captures, Wireshark display filters, Follow Stream and Basic Authorization headers

## Scenario

The lights are out across Wareville. From her window McSkidy can see the whole town gone dark, the houses, the Gazette and the harbour. Only her own SOC hall still glows, running on a generator with a fuel gauge she does not want to look at too closely. The GET Bandits cut the power and they think the dark hides them.

Just before the blackout, her SOC did one last useful thing. It recorded. Every message that crossed the network in those final minutes was saved to a packet capture, and it is sitting on her desktop. Taped to her monitor is an old sticky note from training with two lines on it that mean nothing to her yet: `http` and "follow the stream". Those two lines turn out to be the whole investigation.

My job in this room is to sit next to McSkidy, open that capture, work out how the bandits switched off the town and follow the trail back to where they are operating from.

## Learning Objectives

- Explain what a packet is and what a packet capture contains
- Open a capture in Wireshark and read the packet list
- Use a display filter to cut a busy capture down to the traffic that matters
- Follow a single conversation to read exactly what was sent
- Spot an attacker's signature repeated across many packets

## Task 1: Introduction

I clicked on Start Machine and waited for it to boot. The lab opened in split-screen view and the desktop had a folder called `artefacts` with two files in it, `training.pcapng` and `blackout.pcapng`. The first one is a small harmless file to practise on and the second is the real evidence from the night of the blackout.

## Task 2: What Is Network Traffic

Before opening any tool, the room makes sure I can understand what I am about to look at. 

**Network traffic** is just computers sending each other messages.

### Packets, the envelopes of the internet

When one computer sends data to another, the data is broken up and wrapped into small chunks called **packets**. A packet works like an envelope with a "from" address, a "to" address and a little content inside. A single web page is too big for one envelope, so it gets split across dozens or hundreds of packets that are sent separately and put back together at the other end.

This matters for the investigation because an attacker cannot send a command without it showing up as packets. If the GET Bandits told the power grid to switch off, that instruction physically travelled across the network, and a record of it is in McSkidy's capture.

<img width="600" height="384" alt="image" src="https://github.com/user-attachments/assets/f227ff2a-15da-4b2a-b95e-11a85d667982" />

### IP addresses, the "from" and "to"

Every device on a network has an **IP address**, which works like a postal address. An IP address to be exact, is a 32/128 bit unique identifier used to identify a device on the internet. Every device has an IP address (Logical and dynamic, can change) and MAC address (physical, doesn't always change).

Each packet carries a source IP (who sent it) and a destination IP (who it was sent to). If I know the IP of the power grid's control system and I see the bandits' packets all heading there, half the case is built before I have read a single word of what they sent.

### Protocols, the language being spoken

A **network protocol** is a set of rules that defines how data is transimitted over the network/internet and **security protocols** are specialized set of rules built into network protocols to protect data while it travels. (eg: HTTP, TCP, DNS, SMTP, FTP; HTTPS/TLS, SSH, IPsec, SFTP, WPA3, DNSSEC.

These are some protocols that matter in this room:

| Protocol | What it is used for |
|---|---|
| HTTP | Loading web pages and talking to web-based control panels |
| DNS | Turning a name into an IP address, the network's phone book |
| TCP | The underlying connection that carries HTTP (and much else) reliably from one end to the other |

Every packet in a capture is tagged with its protocol and Wireshark shows that tag directly. 
Once I know a packet is HTTP, I know it is almost certainly a web request or response, which is what I would expect the bandits to use against a web-based control panel.

### Packet captures, the recording

A **packet capture**, often called a PCAP, is a file that stores every packet that crossed a network during a window of time, in the order it arrived. The room compares it to CCTV footage for a network. Nothing in it is summarised or interpreted, it is a raw recording, so I do not have to guess what the attacker did because I can go and read it.

## Task 3: Getting Started With Wireshark

### Opening the training capture

I double-clicked `training.pcapng` in the `artefacts` folder. Wireshark opened with a busy-looking screen split into three panes:

- **Packet list (top):** one row per packet, and the place where I will spend almost all my time
- **Packet details (bottom left):** everything Wireshark knows about whichever packet I have selected
- **Packet bytes (bottom right):** the raw data behind the packet, which I can ignore for this room

A working SOC analyst lives mostly in the top pane, scrolling, filtering and clicking, and only drops into the details pane when one packet needs a closer look. I clicked a random row and the details pane filled up with a short stack of labelled sections, one for each layer the packet is made of.

<img width="1510" height="812" alt="image" src="https://github.com/user-attachments/assets/695facfe-a431-4185-8fbd-060fcd29a3c6" />

### Reading the packet list

| Column | What it tells me |
|---|---|
| No. | The packet's position in the capture |
| Time | When it was captured, relative to the start |
| Source | The IP address that sent the packet |
| Destination | The IP address the packet was sent to |
| Protocol | The language the packet is speaking, such as HTTP or DNS |
| Info | A short, human-readable summary of what the packet is doing |

If I want to know which computer some traffic was sent to, I look at Destination. If I want to know what kind of traffic it is without reading a byte of it, the Protocol column has already done that for me.

### Filtering out the noise

A real capture can hold thousands of packets and almost all of them are irrelevant to whatever I am investigating. Scrolling through them by hand would take forever. The display filter bar, the text box above the packet list, fixes that. I clicked into it, typed `http` and pressed Enter. The bar turned green to confirm the filter was valid and the list shrank to only the web requests and responses. This was the first line on McSkidy's sticky note. The rest of the packets are not deleted, they are just hidden from view.

<img width="1917" height="251" alt="Screenshot 2026-12-15 220944" src="https://github.com/user-attachments/assets/2fab7e3c-845c-4448-8c2f-b642eb7b0db8" />

**Why filter for http?** HTTP is the language of websites and web-based control panels, and the traffic is plain text, so I can read it. In this case, I already knew the bandits were attacking a web-based control panel, which made HTTP the obvious place to start. It also cut a busy capture down to only a handful of packets, which saved a lot of time. One thing to remember is that this only works because the traffic is not encrypted. HTTPS would hide the contents behind encryption and I would not be able to read it in a capture like this.

The same idea works for any protocol Wireshark recognises, and filters can be as specific as I need. 

A few I would reach for depending on what I am hunting:

| What I am looking for | Filter |
|---|---|
| Name lookups, for example to see what a machine was trying to resolve | `dns` |
| Everything to or from one machine | `ip.addr == 10.10.10.5` |
| Traffic on one port, for example SSH | `tcp.port == 22` |
| Data being sent to a server, such as form submissions | `http.request.method == "POST"` |
| One odd-looking client | `http.user_agent contains "curl"` |
| A word hiding anywhere in the packets | `frame contains "password"` |

Filters can also be combined with `&&` (and) and `||` (or), for example `ip.addr == 10.10.10.5 && http`.

### Reading a full conversation

A single packet only shows a fragment, because a request and its reply usually travel as separate packets. To read the whole exchange as text I use **Follow Stream**. With the `http` filter still applied, I right-clicked a request and chose Follow, then HTTP Stream. A new window opened with the entire conversation reassembled in plain text, exactly as it was sent, with no piecing together packet by packet.


On the first request in the training file, I could see the request in red and the server's response in blue. The response included the page's HTML, and the page name sat inside the `<title>` tag.

Stream 0 was the front page of the town portal:

```
GET / HTTP/1.1
Host: 172.16.99.60
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36
Accept: */*

HTTP/1.1 200 OK
Server: Werkzeug/3.1.8 Python/3.12.3
...
```

I then changed the stream number in the window to look at the others. Stream 1 was a request to `/login` that came back with a `401 UNAUTHORIZED`, and the response said authentication was required. Stream 2 was the same request again, this time carrying an extra line, and this one came back `200 OK` with a "Staff login confirmed" page.


### A header worth knowing: User-Agent

Every request also carries a `User-Agent` line that says what program sent it. A normal browser sends something like this:

```
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36
```

Attackers do not always bother imitating a real browser, and sometimes they leave a distinctive one behind without meaning to. It is worth looking at this header on any request that looks out of place, because it can be the easiest way to separate one visitor's traffic from everyone else's.

### Reading login details in the packet details pane

Not every login sends the password through a form. Some send it inside a request header called `Authorization`. While reading the streams I noticed this header on the request that got through and wondered if it was the password. Since the login was confirmed on that same page, it seemed likely.

To check, I closed the stream window and filtered for requests to the login page:

```
http.request.uri == "/login"
```

Two packets showed up, one rejected and one accepted. I clicked the accepted one, opened the `Hypertext Transfer Protocol` section in the details pane, then opened the `Authorization` line inside it. Wireshark had already added a `Credentials` line underneath, and it showed a username and password in plain text.


<img width="1275" height="797" alt="image" src="https://github.com/user-attachments/assets/377b2073-b3e0-42cf-9d5a-4543faed93c1" />

The string in that header looks jumbled, but it is **base64**. Base64 is not encryption. It is only a different way of writing text so that it can travel safely inside things like web headers. Turning it back into normal text needs no password and no key, which means anyone who can see the traffic can read the login. Wireshark did that decoding for me the moment I expanded the line. To double-check, I pasted the string into CyberChef and used the From Base64 recipe, and it gave me the same result.

<img width="1448" height="655" alt="image" src="https://github.com/user-attachments/assets/20e9a700-d2da-4e20-b6b5-34c913bfeceb" />

This is the same technique I use on the bandits' traffic in the next task, though this time there was nothing suspicious in it according to the room.

## Task 4: Practical: Catching the GET Bandits

Now I point everything I just practised at the training.pcapng capture.Somewhere in that traffic file are the exact messages the bandits sent to switch off the town and the trail back to where they were taking instructions from.

I opened `blackout.pcapng`, typed `http` in the filter bar and followed the streams one at a time, reading each one before moving to the next.

**Streams 0 to 2** were ordinary. Each was a plain request for the front page of a community site, sent with a normal browser User-Agent and answered with a page saying nothing unusual to report.

**Stream 3** was where things changed. The request went to a different IP address, and the User-Agent was not a browser at all. It was a custom string that no real browser would send. The response was a page titled as the Wareville Power Grid, showing the zone as online, with a link to an administrator panel. This was the first thing worth flagging, because the User-Agent was the repeated signature I was told to look for.

<img width="1375" height="642" alt="image" src="https://github.com/user-attachments/assets/77fdfc2d-2c33-4fa4-8a33-4b4b2cbc959d" />

**Stream 4** was the bandits requesting the admin panel with no credentials, and the server turned them away with a `401` and asked for authentication.

**Stream 5** was the same request again, this time with an `Authorization` header attached. This time the server answered `200 OK` and the page was a grid control panel with a red button and a hidden form that would shut down every zone. So the bandits had logged in as an admin. Decoding the base64 in that header, the same way as in the training file, gave me the username and password they used.

<img width="1275" height="797" alt="image" src="https://github.com/user-attachments/assets/b56ff3f7-ec4d-4890-ac9a-2e2725796676" />

<img width="1530" height="666" alt="image" src="https://github.com/user-attachments/assets/f8e88478-af0a-4293-a407-7ce86be66a60" />

**Stream 6** was a `POST` request that submitted the form from that control panel, and the server replied with a page confirming the shutdown and showing the grid status as offline. That is the message that switched off Wareville.

**Stream 7** was a small request to a different address, on a non-standard port, which came back with a short acknowledgement. It looks like the bandits' own server being contacted, which is the trail McSkidy wanted to follow. Reading through the streams in order also led me to the flag for this room.

<img width="1135" height="422" alt="image" src="https://github.com/user-attachments/assets/9d3f3b22-b4a8-415a-b4b6-b5d2fb00ddc8" />


Something I noticed while working through this is that the attacker never exploited anything here. They had valid credentials and used them. The password was also sent over plain HTTP, so anyone watching the network, including McSkidy's own SOC, could read it.

## Task 5: Conclusion

In this room I opened a real packet capture, filtered out the noise, followed a conversation from start to finish and used one repeated signature to spot an attacker hiding in plain sight. The room points out that this is the same core workflow a SOC analyst uses on their first day and on their thousandth. Back in Wareville, McSkidy has what she needs. The repeated signature in the bandits' traffic is now unmistakable, and her one working monitor finally flickers from red toward green. The lights are not back on yet, but she has a lead she can act on.

The room recommends two follow-ups for anyone who wants more network traffic analysis: [Traffic Analysis Essentials](https://tryhackme.com/room/trafficanalysisessentials) and [TShark](https://tryhackme.com/room/tshark).

## How the pieces fit together

| Step | What it gave me |
|---|---|
| `http` display filter | Only the web traffic, with everything else hidden |
| Follow HTTP Stream | Whole conversations as readable text |
| User-Agent header | One visitor's traffic separated from everyone else's |
| Authorization header | A username and password, decoded in a few seconds |
| POST request in the last streams | The exact message that switched off the town |

## Tools and commands

| Goal | Command or tool |
|---|---|
| Show only web traffic | `http` |
| Show requests to one page | `http.request.uri == "/login"` |
| Read a whole conversation | Right-click a packet, Follow > HTTP Stream |
| Read a login without decoding it myself | Expand `Authorization` in the packet details pane |
| Decode a base64 string | CyberChef, From Base64 |

## Key Takeaways

- A packet is an envelope with a source IP, a destination IP and a protocol tag. An attacker cannot send a command without it travelling as packets.
- A PCAP is a raw recording of the network, so I can read what happened instead of guessing.
- Display filters hide the noise without deleting it. Filtering for `http` works here because HTTP is plain text, and HTTPS traffic would not be readable like this.
- Follow Stream turns scattered packets into one conversation I can read from top to bottom.
- Base64 is encoding and not encryption. Basic Authorization over plain HTTP gives away the login to anyone who can see the traffic.
- An attacker's signature, like an unusual User-Agent, can be the quickest way to pick their traffic out of a busy capture.
- Reading the streams in order told the story on its own: a look at the site, a rejected login, a successful login, the shutdown and a check-in to the bandits' server.
- The Authorization header does not need anything cracked. The weakness is sending logins over HTTP in the first place.

