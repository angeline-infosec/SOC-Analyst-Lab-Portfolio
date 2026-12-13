# [Last Cookie Standing](https://tryhackme.com/room/raceconditions-aoc2026-k7m4qz9x2p) - TryHackMe

**Platform:** ![TryHackMe](https://img.shields.io/badge/TryHackMe-1abc9c?style=flat-square) | **Event:** Advent of Cyber 2026 | **Topic:** Race conditions, concurrent requests, backend state enforcement

## Scenario

McSkidy's Christmas season is not going as planned. The streets of Wareville are quiet, the SOC Hall glows in the dark, and suspicious web traffic keeps moving across the town. At first the attacks looked random: hidden pages, broken access controls, suspicious login attempts and unusual web requests. As more alerts arrive, a pattern starts to show. The GET Bandits are working through Wareville's web applications one endpoint at a time.

This time the target is the Wareville Incident Review Portal, which McSkidy uses to review suspicious activity reports. An AI-assisted reviewer classifies each report and recommends whether a temporary investigation token should be issued. Each report should only ever get one token, but the portal records show a single report with several valid tokens. The Bandits did not bypass a security check. They exploited a timing flaw in how the backend issues tokens.

<img for the room banner showing the Wareville Incident Review Portal with the duplicate investigation tokens alert>

## Learning Objectives

- Explain how race conditions occur when concurrent requests access and modify the same backend state
- Identify the sensitive web request responsible for issuing an investigation token
- Use a Python script to test an endpoint with concurrent requests and confirm vulnerable behaviour

## Task 1: Introduction

I started the lab machine, grabbed the IP address (10.49.132.143) and ran an nmap scan from my Kali VM first, out of habit:

```shell-session
nmap -sCV 10.49.132.143 -Pn
```

<img width="782" height="277" alt="image" src="https://github.com/user-attachments/assets/272f0a86-9643-46a9-a2de-2a3f994c0710" />

`-sCV` combines `-sC` (run nmap's default scripts) and `-sV` (probe open ports for service and version info). I added `-Pn` so nmap skips host discovery and scans the target even if it does not answer ping. 

Two ports were open:

- **22/tcp:** OpenSSH 9.2p1 on Debian
- **80/tcp:** Werkzeug httpd 3.1.8 (Python 3.12.13), with the page title "Wareville Incident Review Portal"

I observed that Werkzeug is a Python web library, so the portal is most likely a Python web application. The only thing that matters for this room is the web server on port 80.

## Task 2: Race Conditions

### What is a race condition?

The room starts with a simpler example before the portal. McSkidy has baked one last Christmas cookie and left it in the SOC Hall, and two elves try to claim it at almost the same moment. Each request first checks whether the cookie is still available. Because the system has not recorded the first claim yet, both checks come back as yes, and both elves are told they got the same cookie even though only one exists.

<img width="1440" height="840" alt="image" src="https://github.com/user-attachments/assets/0eaab295-b9fd-41c3-94c5-b6a5563c9a57" />

That is the basic idea of a **race condition**: several requests work on the same resource before the application has finished updating its state. In a web application this usually follows a pattern of checking whether an action is allowed, performing the action, and then recording the change. Each step looks correct on its own, but the gap in time between them lets something that should happen once happen many times.

The portal's backend follows this sequence when issuing a token:

```text
1. Check whether the report already has an investigation token.
2. Generate the investigation token.
3. Mark the report as processed.
```

If several requests all pass step 1 before any of them reaches step 3, each one is told the report has no token yet, and each one generates its own.

It is clear that the AI-assisted reviewer is not the problem. It only analyses the report and recommends an action. The backend is the part that controls token creation, so the flaw is in the backend.

### Exploring the portal

I opened the portal at `http://10.49.132.143/` in the browser. It shows Report #12 ("Suspicious login activity detected") from the Wareville Town Hall Portal, with 12 failed logins, an unknown IP, the sensitive endpoint `/admin/reports` and a status of Unprocessed. The AI Incident Reviewer panel is marked **assist-only**. It rates the report High risk and recommends issuing an investigation token, and it states that it does not enforce security controls.

<img width="942" height="818" alt="image" src="https://github.com/user-attachments/assets/63db2bac-e783-4314-addd-7c84edbf93db" />

Below that is the Token Control section with the security rule (one report should only generate one investigation token) and an empty Token History table, which the portal says will reveal duplicate tokens if the race condition succeeds.

I first checked the normal behaviour:

1. I clicked **Issue Investigation Token** once. The status changed from `Token issued: No` to `Token issued: Yes`.
2. I clicked it again. The backend rejected the second attempt because the report already had a token.
3. I clicked **Reset Lab** to put the report back to its initial state.

<img width="1180" height="392" alt="image" src="https://github.com/user-attachments/assets/f6391021-e3ac-404c-890e-7d1837673c0f" />

This confirms that when requests arrive one after another, the application does stop duplicate tokens. The weakness only appears when requests arrive together.

### Finding the sensitive request

Clicking the button makes the browser send a request to the backend:

```text
POST /api/reports/12/issue-token
```

| Part | Meaning |
|---|---|
| `POST` | Tells the server to perform an action that may change application data |
| `/api/reports/12/issue-token` | The token-generation endpoint |
| `12` | The ID of the report being processed |

The response contains the newly generated investigation token. Before this request the report has no token, and after it the report should have exactly one token and be marked as processed. This is the sensitive request because it changes state, so it is the one to hit with concurrent requests.

### Sending concurrent requests

Clicking the button repeatedly by hand is too slow to win the race, so the room gives a Python script that sends the requests at the same time. I saved it as `token.py`:

```python
import concurrent.futures
import requests

URL = "http://10.49.132.143/api/reports/12/issue-token"

def issue_token():
    response = requests.post(URL)
    return response.json()

with concurrent.futures.ThreadPoolExecutor(max_workers=10) as executor:
    results = list(executor.map(lambda _: issue_token(), range(10)))

for result in results:
    print(result)
```

How it works:

- `issue_token()` sends one POST request to the token endpoint and returns the JSON response
- `ThreadPoolExecutor(max_workers=10)` runs up to ten threads at once
- `executor.map(..., range(10))` starts ten calls to `issue_token()`, so ten requests reach the backend almost together
- The final loop prints each response

The idea is to get several requests through the "does this report already have a token?" check before the first one marks the report as processed.

I ran it against the reset lab:

```shell-session
python3 token.py
```

I then went back to the portal and refreshed the page.

<img for the Token Control section showing "Duplicate tokens detected", "Security rule violated" and the race condition message>

The portal flagged **Duplicate tokens detected** and **Security rule violated**, with a message saying the report generated multiple tokens. The Token History table now held more than one token for the same report, and the room's completion banner confirmed the race condition.

<img width="1205" height="775" alt="image" src="https://github.com/user-attachments/assets/fa576ad6-c836-4e95-93ad-492403b56863" />

### What happened

The rule the backend has to keep is simple: one report can have only one valid investigation token. During the concurrent test, several requests passed the initial check before the report state was updated, so the backend generated several valid tokens for the same report. The AI reviewer did its job and gave its recommendation. The application failed to enforce the one-token-per-report rule.

<img width="934" height="1288" alt="image" src="https://github.com/user-attachments/assets/22596f1b-931e-4433-9db5-a6246fa97d78" />

The infographic in the room makes the split clear. The AI classifies, recommends, summarises and explains. The backend is the part that checks current state, applies the business rules, updates state atomically, marks the report as processed and rejects duplicates. A recommendation is not an authorization.

### How to fix it

The backend has to enforce the rule safely even when many requests arrive at once. 

The room lists these common mitigations:

| Mitigation | What it does |
|---|---|
| Atomic operations | Handle validation and the state change as one indivisible step, so no other request can slip in between |
| Database locking | Stop multiple requests from processing the same report at the same time |
| Transactions and uniqueness constraints | Keep database records consistent and enforce the one-token-per-report rule |
| Idempotency controls | Make sure repeated requests for the same logical operation do not create extra tokens |

The room's safe flow is lock the room, check inventory, update inventory, then reopen, so only one claim is handled at a time. Whichever mitigation is used, the guarantee is the same: only one token per report, even under concurrent requests.

## Task 3: The Race Is Over

McSkidy found the GET Bandits' trick. A race condition in the portal's backend let several investigation tokens be issued for a single report. The AI can recommend an action, but the backend has to enforce the security rules every time, including when many requests arrive together.

## How the pieces fit together

| Step | What happened |
|---|---|
| Normal use | One click issued one token and a second click was rejected |
| Sensitive request | `POST /api/reports/12/issue-token` changes the report's state |
| Concurrent requests | Ten requests were sent together with the Python script |
| Gap in the backend | Several requests passed the "has a token?" check before the report was marked as processed |
| Result | Multiple valid tokens for one report |

## Tools and commands

| Goal | Command or tool |
|---|---|
| Scan ports and grab service/version info | `nmap -sCV (ip) -Pn` |
| Inspect the portal and the report status | Browser |
| Send concurrent requests to an endpoint | `python3 token.py` (ThreadPoolExecutor with `requests`) |

## Key Takeaways

- A race condition happens when several requests use the same resource before the application finishes updating its state
- The usual pattern is check, act, then record. The gap between those steps is what gets exploited
- Each step can look correct on its own, and the bug only shows up when requests arrive together
- Clicking normally looked safe. The duplicate behaviour only appeared when requests were sent concurrently
- The AI reviewer was not the root cause. It only recommended an action, and the backend failed to enforce the one-token-per-report rule
- A recommendation from AI is not an authorization, so security controls must be enforced server-side
- The fix is to make check and update a single safe operation, using atomic operations, locking, transactions with uniqueness constraints, or idempotency controls
- This is my own inference, not the room's wording: the check-then-act gap here is the same idea as a time-of-check to time-of-use (TOCTOU) issue
