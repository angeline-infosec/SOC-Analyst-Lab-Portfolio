# [Casing the Joint](https://tryhackme.com/room/nmap-aoc2026-qd4d569xun) - TryHackMe

**Platform:** ![TryHackMe](https://img.shields.io/badge/TryHackMe-1abc9c?style=flat-square) | **Event:** Advent of Cyber 2026 | **Topic:** Nmap, port scanning, banner grabbing, UDP scanning and port knocking

## Scenario

It is Week 3 of Advent of Cyber 2026 and Wareville is dark. Techo has seized the town's power grid control server and locked down access, cutting electricity to thousands of homes right before the holidays. McSkidy and Echo are done playing defence and it is time to hit back.

Before she can do anything, she needs to know what she is up against. The seized server is live on the network and somewhere on it is a control channel, a hidden port the Bandits are using to keep their access to the grid. Find that channel and you have found the way back in. My job was to run McSkidy's recon and map the grid.

## Learning Objectives

- Run a basic TCP port scan with `nmap` and read the results
- Use `-p-` to scan all 65535 TCP ports
- Detect service names and version strings with `-sV`
- Grab a raw service banner using netcat (`nc`)
- Run a UDP scan with `nmap -sU` and understand why it behaves differently
- Perform a port knock sequence to open a gated TCP port

## Task 1: Introduction

The room is step one of McSkidy's offensive, which is recon. The only prerequisites are basic Linux command line skills and a rough idea of what a port is.

I clicked on Start Machine and waited for it to boot. The target IP was `10.48.189.20`. I used my own Kali machine this time instead of the AttackBox, so I connected it to the TryHackMe VPN first.

## Task 2: A Knock Before Christmas

### The basics first

**What is a port?**

A port is an interface on a machine where a service listens, so it is the place you connect to in order to talk to that service. The room compares a target to an apartment building. The IP address is the building, every port is a door, and port scanning is knocking on the doors to see which ones get answered.

A few terms that come up throughout the room:

| Term | What it means |
|---|---|
| IP address | The address of the machine on the network, here `10.48.189.20` |
| Port | A numbered door on that machine, from 0 to 65535 |
| Service | The software listening behind a port, like SSH or a web server |
| Open | Something is listening and it answered |
| Closed | Nothing is listening, but the machine replied to say so |
| Filtered | No reply at all, usually because a firewall is dropping the packets, so nmap cannot tell if anything is there |
| Banner | The text a service sends about itself, often the moment you connect |
| Fingerprint | The pattern of how a service responds to probes, which nmap uses to guess what it is |
| Firewall | The thing that decides which traffic is allowed to reach which port |
| Flag | The proof string (`THM{...}`) that you got to the right place |

Nmap (Network Mapper) is the standard tool for this job. It sends packets to ports and watches how they respond to work out whether each one is open, closed or filtered.

### TCP vs UDP

The room scans TCP first and UDP later, and the two behave very differently, so this is worth having straight.

| | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented, a handshake happens first (SYN, SYN-ACK, ACK) | Connectionless, no handshake |
| Reliability | Delivery is confirmed and lost data is resent | Fire and forget, no confirmation |
| Speed | Slower because of the handshake and checks | Faster because there is no overhead |
| Typical uses | Web (HTTP), SSH, email | DNS, streaming, voice and video |
| What a scan tells you | A clear answer: open, closed or filtered | Often unclear, because silence can mean open or just not there |
| Scan speed in nmap | Fast | Slow, since nmap has to wait for replies that may never come |

The takeaway for scanning is that TCP gives definite answers because of the handshake, while with UDP no reply is ambiguous. That is why UDP scans are slower and the results are less certain.

### Step 1: The default TCP scan

I connected my Kali machine to the VPN and ran a default scan against the target. By default nmap scans the 1000 most common TCP ports, which is a sensible start because most services live in well-known ranges.

```shell-session
└─$ nmap 10.48.189.20
Starting Nmap 7.99 ( https://nmap.org ) at 2026-12-22 05:17 +1300
Nmap scan report for 10.48.189.20
Host is up (0.0012s latency).
All 1000 scanned ports on 10.48.189.20 are in ignored states.
Not shown: 1000 filtered tcp ports (no-response)

Nmap done: 1 IP address (1 host up) scanned in 5.63 seconds
```

That was not what the room showed. The host was up but all 1000 ports came back filtered with no response, so I had no information beyond "something is there". I probably scanned before the target was fully ready. I ran the same scan again and got a proper result, although it took a long time (over an hour):

```shell-session
PORT     STATE    SERVICE
22/tcp   open     ssh
80/tcp   open     http
3000/tcp open     ppp
5922/tcp filtered unknown
5999/tcp filtered ncd-conf
8080/tcp open     http-proxy
9485/tcp filtered unknown
```
<img width="691" height="412" alt="image" src="https://github.com/user-attachments/assets/2be2e989-bfc6-4b39-8e5d-ce30d74305b7" />


Four open TCP ports: 22, 80, 3000 and 8080. My output also had three filtered ports (5922, 5999 and 9485) that the room's output did not, so my numbers differ a bit from the room's example. The service column here is only nmap's guess from the well-known port list. It is not always right (port 3000 shows as `ppp`, which we will see is not what is really running there) and it says nothing about versions. That gets fixed with `-sV` further down.

### Scanning every port

The default scan only touches 1000 ports. To cover all 65535 TCP ports you add `-p-`:

```shell-session
└─$ nmap -p- 10.48.189.20
```

It takes much longer, but it is the only way to catch services hiding on unusual ports. Instead of waiting for a long ime, I went by the room's output for this one, which showed the four open ports plus **1225/tcp filtered**. A filtered port means the port exists but a firewall rule is gating it, and the room points out that this is the control channel. I'll come back to it at the end.

<img width="1047" height="447" alt="image" src="https://github.com/user-attachments/assets/7870a840-a0d7-4c89-bcff-98ab4d4ca2a8" />


### Step 2: Reading the operations dashboard (port 80)

Port 80 is HTTP, so naturally I opened it in the browser at `http://10.48.189.20:80/` (`curl` works as well).

<img width="992" height="457" alt="image" src="https://github.com/user-attachments/assets/9f57561c-2cb8-46d1-a606-564b1feb7126" />


It is the Wareville Power Grid Operations Dashboard, tampered with by the GET Bandits. All three sectors are marked offline, the grid relay node is in maintenance mode and the control channel says restricted access. Reading web interfaces is a good habit because services often leak details in their UI that help you understand the wider system.

I also viewed the page source, which is a habit of mine, and there was a comment at the very bottom:

```html
<!-- grid relay still broadcasting on UDP 40311, kill it later -->
```

That is the hint for later. There is a UDP service on port 40311. I tried a normal TCP scan on it straight away to see what would happen:

```shell-session
└─$ nmap -p40311 10.48.189.20
PORT      STATE  SERVICE
40311/tcp closed unknown
```

Closed, and opening it in the browser did not load anything. That makes sense, because the comment said UDP and I scanned TCP. I left it for the UDP step, as the room suggested.

### Step 3: Service and version detection on port 8080

A default scan says a port is open and nothing more. To find out what is actually running and which version, you add `-sV`. Going back to the apartment building, when someone answers the knock, `-sV` is asking who lives there. I limited it to port 8080 with `-p 8080`:

```shell-session
└─$ nmap -sV -p 8080 10.48.189.20
PORT     STATE SERVICE    VERSION
8080/tcp open  http-proxy GridManager/1.6.1
```

<img width="1387" height="711" alt="image" src="https://github.com/user-attachments/assets/8e0f48cd-0013-43be-a6ac-a447cedc5ab8" />


The service is **GridManager 1.6.1**. In a real engagement this is the moment you look the product and version up in vulnerability databases like NVD to see if there is a known CVE, because old software on a target is often exactly how attackers find a way in. It is also how defenders know what to patch first.

I also tried `-sCV`, which adds the default scripts on top of version detection, and it gave a more detailed output.

```shell-session
└─$ nmap -sCV -p 8080 10.48.189.20
PORT     STATE SERVICE    VERSION
8080/tcp open  http-proxy GridManager/1.6.1
|_http-title: GridManager 1.6.1
|_http-server-header: GridManager/1.6.1
| fingerprint-strings:
|   GetRequest:
|     HTTP/1.0 200 OK
|     Server: GridManager/1.6.1
|     ...
|     <p>Wareville Power Grid management console.</p>
|     <p>Please contact your grid operator to schedule maintenance.</p>
```

The version comes from the `Server` header in the HTTP response. At the bottom nmap also said it did not recognise the service from its database and asked for the fingerprint to be submitted, but it still reported the name and version because the service tells you itself in that header.

### Step 4: Banner grabbing port 3000 with netcat

`-sV` works by sending standard probes. Banner grabbing is the raw alternative: you connect straight to the port and read whatever the service sends back when you connect. In the apartment analogy, instead of someone saying "who is it?" through the door, they open up with "This is John, who are you?".

I did not understand why the room moved to netcat at first, but the point is that nmap's service guess for port 3000 was `ppp`, which tells you nothing, and some services simply hand over useful information the moment you connect. So I connected with `nc` (netcat):


<img width="442" height="195" alt="image" src="https://github.com/user-attachments/assets/14401a70-0b33-4556-a6f5-d748465cc0b9" />


Techo's own comms daemon leaks a flag in its greeting, which is a nice example of a service giving away data it never should. I pressed `Ctrl+C` to close the connection afterwards.

### Step 5: UDP scanning the grid relay beacon (port 40311)

Everything so far was TCP. UDP is connectionless, so there is no handshake. When nmap sends a UDP probe and gets nothing back, it cannot tell whether the port is open and quiet or not there at all, which is why UDP scanning is slower and less definitive (see the table above).

Sending raw UDP probes needs elevated privileges, so the scan runs with `sudo`:

```shell-session
└─$ sudo nmap -sUVC -p 40311 10.48.189.20
```

* `U` puts nmap into UDP mode
* `V` turns on service version detection
* `C` runs the default scripts to help fingerprint the service

<img width="696" height="270" alt="image" src="https://github.com/user-attachments/assets/f3dca68b-1e85-4816-ade0-be4ed3c41d85" />


The port is open and the beacon answered, and the same message came back for every probe nmap tried, so it seems to reply to anything it receives. The part that matters is the last two lines. The control channel is on port **1225**, and to open it I have to knock on three ports in this order: **24, 12, 2026**.

### Step 6: Port knocking to open port 1225

Port knocking is a firewall technique where a specific sequence of connection attempts to closed ports triggers a rule that opens a gated port. A daemon watches silently for the pattern, and when it sees the right ports hit in the right order, it opens the hidden port for your IP address only. It is like an apartment where the owner will not answer until you have knocked on three other doors in the correct order.

```shell-session
└─$ nmap -Pn -n -p 24 10.48.189.20 && nmap -Pn -n -p 12 10.48.189.20 && nmap -Pn -n -p 2026 10.48.189.20
```

Two things about this command matter:

- The `&&` runs each scan strictly in order and only if the previous one finished. The knock daemon expects the ports in the right sequence and if they arrive out of order the knock fails.
- `-Pn` skips host discovery and `-n` skips DNS resolution, so each scan finishes almost instantly. The daemon expects the whole sequence inside a tight window, and slow scans can let it time out before the last knock lands.

<img width="962" height="405" alt="image" src="https://github.com/user-attachments/assets/75b7cf39-22ea-4598-92d2-7519e49b37ee" />

All three ports came back **closed**, and that is fine. The knock works because the firewall daemon sees the attempts, so the ports do not need to be open for it to count.

### Step 7: Connecting to port 1225

To check the knock worked, I scanned port 1225 again:

<img width="610" height="155" alt="image" src="https://github.com/user-attachments/assets/ebb594c3-5b75-4181-94a2-0c322f182386" />


It went from filtered to **open**, so the knock worked. The `slinkysearch` name is again just nmap's guess from the port number. Nmap only tells me the port is open, so to see what is behind it I connected with netcat, the same way as on port 3000:

<img width="552" height="231" alt="image" src="https://github.com/user-attachments/assets/f8d40896-cd10-49bc-8ab2-956f1d388ad0" />


This is Techo's control channel into the power grid, the hidden port they use to keep their grip on it. In short, I scanned the server to find what was exposed, followed the clues each service left behind, and ended up through a door that was supposed to stay hidden.

### Answers

* How many TCP ports were open on the initial nmap scan?

  4
  
* What version string does the service on port 8080 report?

  1.6.1

  
* What flag does the Techo-relay service on port 3000 reveal in its banner?

  THM{b4nd1t_c0mms_l3ak3d}

  
* What is the port-knock sequence broadcast by the Techo-relay on UDP 40311?

  24,12,2026

  
* Which TCP port opens after a successful knock?

  1225

  
* What is the final flag from the uncovered service?

  THM{f0und_th3_w4y_1n}

## How the pieces fit together

| Step | What it gave me |
|---|---|
| `nmap` default scan | Four open TCP ports: 22, 80, 3000 and 8080 |
| `nmap -p-` (room output) | Port 1225 exists but is filtered, so it is the gated control channel |
| Dashboard on port 80 and its page source | A comment pointing to a relay broadcasting on UDP 40311 |
| `nmap -sV` on 8080 | GridManager 1.6.1, the version of the grid software |
| `nc` on port 3000 | The first flag, leaked in Techo-Relay's banner |
| `sudo nmap -sUVC` on UDP 40311 | The knock sequence 24, 12, 2026 and the target port 1225 |
| Port knock, then `nc` on 1225 | The port opened and gave the final flag |

## Tools and commands

| Goal | Command |
|---|---|
| Scan the 1000 most common TCP ports | `nmap <ip>` |
| Scan all 65535 TCP ports | `nmap -p- <ip>` |
| Scan one specific port | `nmap -p <port> <ip>` |
| Detect service and version | `nmap -sV -p <port> <ip>` |
| Service and version plus default scripts | `nmap -sCV -p <port> <ip>` |
| Grab a raw banner | `nc <ip> <port>` |
| UDP scan with versioning and default scripts | `sudo nmap -sUVC -p <port> <ip>` |
| Port knock in order, without host discovery or DNS | `nmap -Pn -n -p <p1> <ip> && nmap -Pn -n -p <p2> <ip> && nmap -Pn -n -p <p3> <ip>` |

## Key Takeaways

- A default nmap scan only covers the 1000 most common TCP ports, so `-p-` is needed to find services on unusual ports.
- The service name in a plain scan is only a guess from the port number. `-sV` and banner grabbing show what is really running.
- Open, closed and filtered mean different things. Filtered means no reply, usually a firewall, and a filtered port that exists is worth investigating.
- Always read the web page and its source. A forgotten HTML comment pointed me to the UDP port.
- Version strings matter. An old version of software is the first thing to look up in CVE databases, and the first thing a defender should patch.
- UDP has no handshake, so a lack of reply is ambiguous. UDP scans are slower, need root for raw packets, and give less certain results than TCP.
- Port knocking hides a service behind a firewall rule that only opens after a secret sequence of connection attempts, so the order and timing matter.
- Services leaking information in banners, like the flag on port 3000, is a real risk and a good reason to limit what a service says about itself.
