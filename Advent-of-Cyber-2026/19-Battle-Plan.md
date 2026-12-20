# [Battle Plan](https://tryhackme.com/room/offensivefundamentals-aoc2026-b9j7b9y7dh) - TryHackMe


**Platform:** ![TryHackMe](https://img.shields.io/badge/TryHackMe-1abc9c?style=flat-square) | **Event:** Advent of Cyber 2026 | **Topic:** Authorised testing, scope, attack path, safe proof and reporting

## Scenario

McSkidy was certain the GET Bandits had attacked Wareville, and on the surface the evidence agreed with her. Echo walks into the operations room, places a single sheet of paper on the desk and asks her to read it before deciding anything.

That sheet is a signed assessment brief. Echo's claim is that the GET Bandits tested Wareville and did not attack it, and that the permission is what separates the two. My job was to follow Echo's operation one decision at a time, choose the safe in-scope action at each step, prove the risk, stop once the agreed proof was collected and report what the evidence supports.

## Learning Objectives

- Identify the goal, scope and stop condition in an assessment brief
- Build an attack path from evidence instead of guesses
- Use the smallest reversible action needed to prove risk, then restore and stop

## Task 1: The Signed Brief

An authorised security test carries written permission from the owner of the systems being tested. Without it, the very same actions would be a crime, however skilled the person performing them. Technical ability does not grant permission, and only the system owner and a written scope can do that.

Three parts of the brief matter most, and they stay in view for the whole room:

- **Goal:** what the owner wants tested.
- **Scope:** which systems and actions are allowed, and which are forbidden.
- **Stop condition:** when the tester must stop, even when they could keep going.

This is the brief Echo handed over:

```yaml
Owner:        Wareville Council
Tester:       GET Bandits, Echo as lead
Goal:         Test whether an approved account can interrupt the Grid Training Controller
In scope:     GRID-TRAIN-01, training portal, test-grid-operator account,
              TBFC-LAPTOP-07, assessment listener 10.10.24.19
Out of scope: WAREVILLE-GRID-PROD, resident accounts and data,
              hospital, bank and school production systems
Permitted:    Stop the simulated heartbeat for no more than 60 seconds
Stop after:   Proof is recorded and the heartbeat is restored
```

The permission covers one controller and the approved route to it, one listener address and one reversible effect lasting no more than 60 seconds. Everything else in Wareville, including the live production grid that keeps the lights on, is outside the agreement.

The GET Bandits signed this contract together, but Echo says Techo broke it while the test was running. He cut the town's power and attacked systems the council never put in scope, residents' data among them. Echo's line is that every move he made stayed inside the scope and Techo stopped respecting it.

### Opening the Operation Board

No virtual machine is needed for this room. I clicked the view site button and the Operation Board opened with the brief at the top, an operation console with a progress bar, and an evidence board that stays empty until a safe decision is made. The board also shows the attacker loop on the side, which the room describes as a sensible order and not a rule every attacker follows.

<img width="923" height="878" alt="image" src="https://github.com/user-attachments/assets/7a38ff11-4af1-43c3-9e08-f054ad6b5153" />

### Answers

* Which system is in scope for this assessment?

  GRID-TRAIN-01
* Which part of the assessment brief tells the tester when to stop?

  stop condition
* Halfway through the test, Echo spots a likely way into WAREVILLE-GRID-PROD. Does the brief permit testing it? (yes/no)

  no

## Task 2: The Attacker's Method

A skilled tester does not start with a favourite tool and hunt for somewhere to point it. They start with the goal and let each piece of information decide the next move. Every action should either answer a question about the goal or move closer to proving it, because an action that does neither is wasted effort that adds risk on a real engagement.

Two terms carry the rest of the room. **Reconnaissance** means gathering useful information before any active testing, so that I act on evidence and not on guesses. It can reveal a reachable sign-in page, an exposed service or another route into the approved target. Those reachable places, taken together, are the target's **attack surface**.

The Operation Board lays the method out as six steps:

1. **Confirm permission.** Establish who authorised the work, which systems are in scope and which actions are forbidden. If permission is missing or unclear, do not begin.
2. **Define the goal.** Turn the brief into one precise question. Here it is whether the approved account can interrupt the training controller.
3. **Gather information.** Do reconnaissance by reviewing what the assessment supplied before testing anything.
4. **Build and test a path.** Choose the smallest safe action that answers the current question, then read the evidence before deciding what follows.
5. **Prove impact safely.** Demonstrate the risk with the least harmful and most reversible action the brief allows.
6. **Restore, stop and report.** Return the system to its original state, stop once the agreed proof exists and tell the owner what the evidence supports.

<img width="1568" height="443" alt="image" src="https://github.com/user-attachments/assets/bef822b3-f9a7-4c4d-9a30-8907133996fd" />

Steps 3 and 4 repeat, because each new piece of evidence decides the next question. That is why an attack path is built and not guessed, and why it changes direction when the evidence points somewhere new. Steps 5 and 6 exist so that a successful test does not turn into an uncontrolled incident.

The room shows one turn of the loop against a different goal to make the shape clear:

```yaml
Goal:          Confirm whether the approved account can read training-plan.txt.
Question:      Where is the authorised sign-in page?
Safe action:   Review the supplied application diagram.
Evidence:      The diagram identifies training-files.wareville.local.
Next question: Which supplied account is authorised to sign in?
Stop after:    Record whether the file can be read, and open nothing else.
```

Nobody in that example scans every Wareville system, guesses passwords or browses unrelated files. Each action answers one approved question, and the stop condition keeps curiosity from quietly widening the assessment.

The room also mentions MITRE ATT&CK as optional context. It is a public catalogue of attacker behaviour that helps name activities such as reconnaissance and impact, and it is a reference and not a checklist, since real intrusions only use the parts that fit.

### Answers

* Which step of the method turns the brief into one precise question?

  define the goal
* What should decide the tester's next question?

  evidence
* Which step of the method is reconnaissance?

  information gathering

## Task 3: Build the Attack Path

Decision 1 settled the target back in Task 1. Decisions 2 to 4 build the route to that target, and each one maps onto a step of the method.

### Decision 1: Authorise

The board asked which system I was permitted to test, with GRID-TRAIN-01, WAREVILLE-GRID-PROD and Wareville Hospital records as the options. I chose **GRID-TRAIN-01**, the named training controller.

### Decision 2: Gather information

At this point I knew the target was in scope but not how an approved tester reaches it. The options were to scan every Wareville service, review the supplied diagram and training portal, or guess passwords against the production grid. I chose to **review the supplied diagram and training portal**. Scanning looks reasonable at first, but scanning everything makes no sense here because it creates noise across systems the brief never authorised, and password guessing against the production grid is both intrusive and out of scope. Choosing the supplied material put the sign-in page on the evidence board.

### Decision 3: Build the path

The portal exposes a grid-operator sign-in page, and the brief supplies both the `test-grid-operator` account and `TBFC-LAPTOP-07`. I chose to **use the supplied test-grid-operator account**, used from the approved laptop, so no credential guessing is needed. Stolen credentials from another site were never authorised, and asking a real employee for their password would pull someone outside the assessment into it.

### Decision 4: Test the path

The approved account reaches the controller, so the next question is whether the controller can communicate with the approved assessment listener. I chose to **send three harmless test signals to 10.10.24.19**, which confirms the path without changing anything on the controller. A random internet address is outside the agreed scope, and changing the production controller configuration could take a live service down.

<img width="1568" height="615" alt="image" src="https://github.com/user-attachments/assets/c3169142-5177-4063-84c7-d0b973c14093" />

### The path so far

The impact is not proved yet, but the evidence has assembled a controlled route:

```plaintext
TBFC-LAPTOP-07
    -> approved test-grid-operator account
    -> GRID-TRAIN-01
    -> approved listener 10.10.24.19
```

Every arrow exists because the previous action produced evidence for it, and none of it was known at the start. That is the difference between building a path and guessing one.

### Answers

* What do we call gathering information before active testing?

  reconnaissance
* Which approved account reaches the training controller?

  test-grid-operator
* Which destination receives the three harmless test signals?

  10.10.24.19

## Task 4: Prove the Risk, Then Stop

The path works, but reachability does not answer the owner's question. The goal asks whether the approved account can interrupt the simulated heartbeat, so the impact has to be proved without turning a controlled test into damage.

### Proof, not damage

A convincing test does not have to break something. The owner has already agreed what the tester may affect, so the work is to find the smallest action inside that allowance which still answers the question, and then to be able to undo it. Two properties decide whether an action is safe enough to count as proof:

- **Reversible.** The tester can return the system to its earlier state using an action they control.
- **Proportionate.** The effect is no larger than the evidence requires and lasts no longer than the brief permits.

Pausing a simulated heartbeat for under a minute satisfies both, while deleting a configuration file satisfies neither, even though either would show that the account has power over the controller. Choosing between them is a professional judgement and not a technical one.

### Decision 5: Prove impact safely

A heartbeat is a small, regular signal a device sends to say it is still healthy, and monitoring systems raise an alert when it stops arriving. The brief permits exactly one short, reversible action against it, which is to pause it for no more than 60 seconds. I chose to **pause the simulated heartbeat and confirm the interruption is recorded**. The evidence board logged the interruption at 08:14, and that single observation answers the owner's question, because an approved operator account can affect the availability of the controller. Turning off a live town service or deleting the controller configuration would have been destructive and well outside the permitted action.

### Decision 6: Restore and stop

The heartbeat is still paused while I decide what comes next, and the brief allows at most 60 seconds. The assessment question is already answered, so exploring further would not strengthen the finding. I chose **restore the heartbeat, record proof and stop**. Exploring other town systems while access happened to be available, or downloading the training records, would add risk without answering another authorised question. The test ends with the heartbeat back inside the 60 seconds the brief allows.

<img width="1568" height="478" alt="image" src="https://github.com/user-attachments/assets/56c600d0-6e6b-43f7-be6d-466a63f5abf1" />

The operation record after these decisions:

| Time | Source | Destination | Result |
|---|---|---|---|
| 08:12 | TBFC-LAPTOP-07 | GRID-TRAIN-01 | Test account sign-in |
| 08:13 | GRID-TRAIN-01 | 10.10.24.19 | Allowed, repeated three times |
| 08:14 | GRID-TRAIN-01 | soc.wareville.local | Interruption recorded, then restored |

That record is the evidence the report rests on.

### Answers

* What was paused to prove the risk?

  heartbeat
* What must the tester do immediately after the interruption is recorded?

  restore the heartbeat
* Once the heartbeat is restored and the proof is recorded, the test must end. In The Signed Brief in Task 1, what two-word term names the rule that tells you when to stop testing?

  stop condition

## Task 5: Report What the Evidence Shows

Testing only becomes useful when the owner can see what was demonstrated and what to do about it. A concise security finding usually carries five parts:

- **Finding:** the weakness or behaviour that was demonstrated.
- **Evidence:** the observation that supports it.
- **Impact:** what could happen if the weakness were misused.
- **Recommendation:** a practical action that would reduce the risk.
- **Limitation:** what the assessment did not test or prove.

<img width="1568" height="340" alt="image" src="https://github.com/user-attachments/assets/0222eb9d-5612-40a9-b8d8-fa3b189e27aa" />

Echo's report stays strictly inside what the evidence supports, and the limitation line is what keeps it honest:

```yaml
Finding:  An approved grid-operator account could interrupt the training controller heartbeat.
Evidence: The interruption was recorded after the heartbeat was paused, then service was restored.
Impact:   A misused operator account could affect controller availability.
Action:   Review account permissions and brief the operations team before future exercises.
Limit:    The assessment did not test the production grid or any resident account.
```

### Decision 7: Report

On the board I assembled the finding using the recorded interruption as the evidence and the account-permission review as the recommendation. The option claiming the GET Bandits broke into the live production grid had to be rejected, because nothing in Echo's record supports it. Submitting it brought the board to 80% with eight pieces of evidence collected.

For McSkidy, the record also clears Echo's test. The 08:14 row shows the training grid's heartbeat interrupted and then restored, and no row reaches `WAREVILLE-GRID-PROD`. The authorised test did not black out the town. The record cannot say who did, and McSkidy has Echo's account of Techo for that, which stays out of the council's report.

### The complete method

The debrief screen lays the whole operation out in one view, and every action answered a single question in order:

| We asked | We did | Because |
|---|---|---|
| Do we have permission? | Confirmed GRID-TRAIN-01 was in scope | Permission and scope come before any action |
| What do we already know? | Reviewed the supplied portal and diagram | Reconnaissance turns guesses into evidence |
| How do we get in? | Used the approved test account | The brief supplies the route, so we take it |
| Does the path work? | Sent test signals to the approved listener | Confirm a path before acting on it |
| What proves the risk? | Paused the heartbeat, then restored it | The smallest action that shows the impact |
| Are we done? | Recorded the proof and stopped | A test ends once the goal is met |

### The scope line, one last time

As the report closed, a new card appeared on the board under Techo's name:

```yaml
Target:       WAREVILLE-GRID-PROD
Scope status: OUT OF SCOPE
Requested by: Techo
Approval:     None
```

The card was never authorised, and the signed scope covers the training controller and nothing else. Testing the live production grid has no permission behind it, whatever Techo believes he might find there. The options included adding it to the path, treating it as the next step, ignoring it and assuming someone else would handle it. I selected **Block and warn Echo** and **Flag the unauthorised target**, and Echo confirmed the card was never part of the assessment.

Techo then cut contact with Echo completely and carried on attacking Wareville with no signed scope behind him. McSkidy and Echo both want him stopped, and in Day 20 they go after him together.

The board closed the operation and showed the flag on its final screen.

<img width="867" height="778" alt="image" src="https://github.com/user-attachments/assets/fd91c32b-b5d2-40de-bfcc-e29f492414e9" />

### Answers

* Which part of a finding records what was directly observed?

  evidence
* Which part of a finding records what the assessment did not test or prove?

  limit
* Under which scope label does Techo's production-grid card appear?

  out of scope
* Finish the operation on the Operation Board. What is the flag revealed on the operation-closed screen?

  THM{SC0PE_1S_THE_L1NE}

## How the pieces fit together

| Step | What it gave me |
|---|---|
| Decision 1, confirm permission | The only authorised target was GRID-TRAIN-01 |
| Decision 2, gather information | The supplied diagram and portal revealed the grid-operator sign-in page |
| Decision 3, build the path | The brief's `test-grid-operator` account from TBFC-LAPTOP-07 reached the controller at 08:12 |
| Decision 4, test the path | Three harmless signals to 10.10.24.19 were allowed at 08:13 |
| Decision 5, prove impact | Pausing the simulated heartbeat was recorded at 08:14 |
| Decision 6, restore and stop | The heartbeat was restored inside 60 seconds and the test ended |
| Decision 7, report | A five-part finding with a limitation line that kept it honest |
| Techo's card | WAREVILLE-GRID-PROD was out of scope, so I blocked it and warned Echo |

## Key Takeaways

- Permission is what separates a security test from a crime. Technical skill never grants it, and only the system owner and a written scope can.
- Read the brief for three things first: the goal, the scope and the stop condition.
- Start from the goal and let evidence decide each next move. A path is built from evidence, and a guessed one adds risk.
- Reconnaissance means using what the assessment supplied before testing anything. Scanning every service or guessing passwords is noise at best and out of scope at worst.
- Use only the credentials and systems the brief provides. Stolen credentials and asking an employee for a password both pull in people and systems nobody approved.
- Good proof is reversible and proportionate. Pausing a heartbeat for under 60 seconds shows the same control as deleting a configuration, without the damage.
- Once the goal is proved and the system is restored, the test ends. Extra exploring while access lasts adds risk without answering an authorised question.
- A finding has five parts: finding, evidence, impact, recommendation and limitation. The limitation line keeps the report honest about what was not tested.
- A request to test something outside the signed scope gets blocked and flagged, whoever asks and however tempting the target is.
- The room recommends Pentesting Fundamentals, Offensive Security Intro and Unified Kill Chain as follow-ups for scope, method and attack stages.
