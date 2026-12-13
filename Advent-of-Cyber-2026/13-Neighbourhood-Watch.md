# [Neighbourhood Watch](https://tryhackme.com/room/socfundamentals-aoc2026-ta70kvk9k1) - TryHackMe

# [Neighbourhood Watch](ADD-ROOM-LINK-HERE) - TryHackMe

**Platform:** ![TryHackMe](https://img.shields.io/badge/TryHackMe-1abc9c?style=flat-square) | **Event:** Advent of Cyber 2026 | **Topic:** SOC, SIEM, log sources, alert triage and escalation

## Scenario

Wareville has gone dark, but McSkidy's SOC is still online on its backup generator. The bank, hospital and school have all stopped reporting, and the Grid Training Centre shows a single alert. She cannot walk to every computer in town and does not need to, because every device, application and security tool keeps records of what it does. The SOC brings those records together in one place, and McSkidy reads them to decide which alert needs a closer look.

## Learning Objectives

- Explain what a Security Operations Centre (SOC) does
- Describe how a SIEM collects logs from across a network and turns them into alerts
- Recognise host and network log sources
- Describe the difference between an event, a log, an alert and an incident
- Identify the source and destination in a simple network record
- Weigh an alert against its supporting context
- Decide when suspicious activity should be escalated, and write a clear hand-off

## Task 1: The Town Goes Dark

### Watching a network

A network connects devices so they can exchange information. Every time one device talks to another, the record has two ends that matter. The **source** is where the activity started and the **destination** is where it was going.

I opened Wareville Watch from the room and clicked **View Site**, which loaded McSkidy's SOC. The dashboard shows the town's status (power lost), the analyst on shift, a live count of the records collected so far, and a reference map of the town where the bank, hospital and school show no signal.

<img for the Wareville Watch SOC dashboard with the "The town goes dark" header>

Below the header there is a "How a SIEM works" diagram. Every device in town (the school laptop, the town DNS server, the bank server, a Linux host, the hospital workstation and the grid controller) sends its records inward to one SIEM in the middle.

### Reading a normal event

I clicked **Begin the patrol** and the first checkpoint, **Events**, loaded with the first record:

```yaml
Time:         08:02
Source:       SCHOOL-LAPTOP-03
Destination:  school.wareville.local
Action:       Allowed
```

<img for checkpoint 1 of 5, the normal event record with the two questions>

As a plain sentence, this says that at 08:02 the laptop connected to the school website and the connection was allowed. The `Action` field is the decision made by whatever sat in the connection's path, in this case a firewall that checked the connection against its rules. A connection that a firewall rule stops would show `Blocked` instead.

<img for the Source, Action and Destination diagram showing the school laptop, the firewall and the school website>

This record is normal activity. The point of reading it first is to know what normal looks like, so that an odd record later in the night stands out.

## Task 2: How a SIEM Works

### Logs are everywhere

Every device in Wareville keeps a record of what it does. A laptop notes who signed in, a server notes which files were opened and the network kit notes which connections were made.

- An **event** is a single thing that happened on a device or network, such as a login, a file being opened or a connection being made.
- A **log** is a stored record of one or more events.

On their own, these logs are scattered across hundreds of devices and there are far too many to read by hand, which is the problem a SIEM is built to solve.

### Where logs come from

Logs come from two broad kinds of source, and a good SOC watches both.

| Source type | What it is | Examples from the room |
|---|---|---|
| Host sources | The devices themselves | SCHOOL-LAPTOP-03 recording a sign-in, BANK-SERVER-01 recording a file access |
| Network sources | Devices that sit between machines and watch the traffic passing | Firewalls, proxies and DNS servers, such as TOWN-DNS-01 recording which addresses were looked up |

Host logs tell us what happened on a machine and network logs tell us what travelled between machines. Together they give a fuller picture than either one alone.

### Collecting the logs

Reading each device one by one would defeat the point of a SOC, so the logs are brought to the analyst. A small agent or forwarder on each device sends its logs to one central platform, the **Security Information and Event Management (SIEM)** system. The SIEM puts them into one common format and stores them together so they can be compared. This gathering step is called **log collection**, or ingestion.

### Turning logs into alerts

Once the logs sit in one place, the SIEM correlates them and runs **detection rules** across them. A rule describes activity worth a person's attention, such as a sensitive system being accessed, sign-ins failing over and over, or a device reaching out to a destination it should not. When a rule matches, the SIEM raises an alert.

<img for the diagram of host and network sources flowing into the SIEM (log collection, detection rules, alert raised)>

The vocabulary the rest of the room uses:

- An **alert** is a signal that a rule has flagged selected activity for a person to check.
- An **incident** is a security problem that has been confirmed and needs handling.

The order matters. Activity happens as events, a rule can promote selected events into an alert, and only investigation can turn an alert into a confirmed incident. An alert is always a question and never a verdict.

## Task 3: From Events to Alerts

Each stage is narrower than the one before it, and something has to justify the step up. A detection rule turns an event into an alert, and an analyst turns an alert into either an incident or a closed case. One alert can be based on a single event or on a pattern across several.

<img for the Event, Alert and Incident diagram showing the detection rule and analyst judgement steps>

I opened the **Alert queue** checkpoint, which had a warning about McSkidy's generator:

```yaml
Time:         08:05
Source:       MCSKIDY-SOC
Destination:  HOUSE-GENERATOR
Alert:        Generator controller accessed
```

<img for checkpoint 2 of 5, the generator alert with the maintenance schedule>

Read on its own, "Generator controller accessed" sounds alarming. Before reacting, I checked the context the console gave me, which was the maintenance schedule. The time, source and destination all matched the planned daily status check, so I closed the alert as expected activity.

The event was real and the rule was right to flag it, but the context showed it was routine. The answer came from the schedule and not from the alert title. Closing an alert with a stated reason is a result in its own right, and it is exactly what the next shift needs to see.

## Task 4: Investigating the Blackout

The next alert was the one that arrived as the town lost power:

```yaml
Alert:  Grid controller heartbeat lost
Asset:  GRID-TRAIN-01
Raised: 08:15
```

A **heartbeat** is a small, regular message that tells a monitoring system that a device is still online. The missing heartbeat explains why the alert appeared, but it does not explain what happened to the controller.

### Reading the timeline

I clicked **Investigate the blackout alert** and the **Investigation** checkpoint loaded with a timeline, read from earliest to latest:

| Time | Source | Destination | Result |
|---|---|---|---|
| 08:11 | GRID-TRAIN-01 | updates.wareville.local | Allowed |
| 08:12 | TBFC-LAPTOP-07 | GRID-TRAIN-01 | Test account sign-in |
| 08:13 | GRID-TRAIN-01 | 10.10.24.19 | Allowed (three connections) |
| 08:14 | GRID-TRAIN-01 | soc.wareville.local | Controller stopped sending its heartbeat |

<img for checkpoint 3 of 5, the event timeline with the Pin buttons and the known context panel>

The console also lists the destinations the grid controller is approved to reach, and the known maintenance for the shift (only the generator check, with nothing listed for the grid).

I worked through it the way an analyst would, comparing each destination with the approved list and then looking at what happened next.

- The 08:11 update went to an approved destination, so it is routine.
- The 08:12 test account sign-in is a lead. A test account is one administrators use for checks and rehearsals, so we expect to see it around planned maintenance. It does not show an unapproved action and it does not tell us who was at that laptop, so I treated it as context that tells me where to look.
- The 08:13 connection went to a bare IP address that is not on the approved list. No record in the timeline ties that address to either approved name, so I treated it as an unapproved destination.
- The connection was made three times, and the heartbeat stopped one minute later. An unapproved destination followed straight away by a lost heartbeat is the sequence that needs attention.

I pinned the repeated connection to the unapproved destination and the heartbeat stopping right after it as the two pieces of evidence.

<img for the timeline diagram showing the two pinned events and McSkidy's three options>

### Deciding what to do

McSkidy has three options, and the room explains why only one of them fits.

- Closing the alert would throw away a real lead.
- Declaring a confirmed attack would claim more than the evidence proves, because the records show unusual activity but not who caused it or why.
- Escalating for investigation passes the lead on without a verdict.

I chose to escalate for investigation.

## Task 5: From Lead to Hand-off

Escalating is not the end of the job. Shifts change and cases pass between analysts, so the last thing McSkidy does is write a **hand-off**, a short note that lets the next person carry on without repeating her work.

A good hand-off keeps two things apart.

- **What we observed** is the evidence in front of us, and we can state it plainly.
- **What we have concluded**, meaning who did this and why, is not something the current evidence supports, so it is left out rather than guessed. Naming an attacker we cannot prove would send the next analyst chasing the wrong lead, and that is much harder to undo than saying nothing.

That gap is the difference between a lead and a confirmed incident.

<img for the diagram comparing "What we have: a lead" with "Not proven yet: a confirmed incident">

### Building the hand-off

In the **Hand-off** checkpoint I filled in the three parts of the note (the affected asset, the useful observation and the next action) and submitted it:

<img for checkpoint 4 of 5, the completed analyst hand-off form for Case W-1315>

> GRID-TRAIN-01 contacted an unapproved destination three times before its heartbeat stopped. Escalate the alert for further investigation.

The note does not claim that this activity caused the wider Wareville blackout, because that cause is not established in this room.

Once the hand-off was submitted, the console closed the case and showed how the shift narrowed the records down: thousands of collected records became four timeline events worth reading, then two worth pinning, and one alert worth another analyst's time.

<img for checkpoint 5 of 5, the case hand-off complete summary (hide the flag before uploading)>

### What's next

The room points to these free rooms for going further: SOC Fundamentals, Introduction to SIEM, Intro to Logs and SOC L1 Alert Triage.

## Key Takeaways

- A SOC watches the whole network from one place because every device already keeps records of what it does.
- An event is one thing that happened, a log is a stored record of events, an alert is a rule flagging activity for a person to check, and an incident is a problem that has been confirmed.
- Host logs show what happened on a machine and network logs show what travelled between machines. Using both gives a fuller picture.
- A SIEM collects logs into one common format, correlates them and runs detection rules. Collection is also called ingestion.
- An alert is a question and not a verdict. It only becomes an incident after investigation.
- Context decides what an alert means. The same alarming title was routine once the maintenance schedule was checked, and the grid alert had no schedule to explain it.
- Closing an alert with a stated reason is a valid result.
- Compare destinations with the approved list, then look at what happened next. A bare IP address that is not on the list is treated as unapproved.
- A single record such as the test account sign-in can point to where to look without proving anything on its own.
- Escalate when there is a real lead but no confirmed cause. Closing throws the lead away and declaring an attack claims too much.
- A hand-off separates observation from conclusion and does not name a cause the evidence cannot support.

## Terms

| Term | Meaning |
|---|---|
| Source | Where the activity started |
| Destination | Where the activity was going |
| Action | The decision made on the connection, such as allowed or blocked |
| Event | A single thing that happened on a device or network |
| Log | A stored record of one or more events |
| SIEM | The central platform that collects logs, correlates them and raises alerts |
| Detection rule | A description of activity worth a person's attention |
| Alert | A signal that a rule flagged activity for a person to check |
| Incident | A security problem that has been confirmed |
| Heartbeat | A small, regular message showing a device is still online |
| Hand-off | A short note that lets the next analyst continue the case |
