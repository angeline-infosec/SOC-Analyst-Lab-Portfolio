# Who's Home?

**Platform:** ![TryHackMe](https://img.shields.io/badge/TryHackMe-1abc9c?style=flat-square) | **Event:** Advent of Cyber 2026 |
 **Focus:** Windows user accounts, groups, and Event Viewer


## Scenario

Wareville has emptied out, but McSkidy's SOC shows signs of activity on the Wareville Workstation. The task is to review the accounts on the machine, work out who has been active, and disable the one that shouldn't be there.

## Concepts

- The operating system sits between the user and the hardware and keeps the list of accounts that may use the machine.
- Standard users belong to the **Users** group. Administrators belong to the **Administrators** group and can install software, change settings, and create or disable accounts.
- The built-in **Administrator** and **Guest** accounts exist on every Windows machine and are usually unused or disabled, so activity on either deserves a closer look.
- Two Security log events matter here: **4720** (a user account was created) and **4624** (an account logged in successfully).
- Logon types tell you how someone connected, for example 2 is local, 5 is a service, and 10 is remote.

## Investigation

### 1. Who has access?

Local Users and Groups lists eight accounts: Administrator, betti_user, buzz, Guest, holly, McSkidy_Admin, svc_backup and vihari. The Administrators group contains four of them: Administrator, betti_user, McSkidy_Admin and vihari.

### 2. Who is new?

Filtering the Security log on 4720 shows three account creations.

| Date and time | Created by | New account |
|---------------|------------|-------------|
| 30/11/2026 10:05:22 | vihari | buzz |
| 29/11/2026 23:47:36 | Administrator | betti_user |
| 18/11/2026 11:20:14 | vihari | holly |

### 3. Who was active last night?

The workstation emptied at 18:00 on 30 Nov and McSkidy logged in at 08:00 on 1 Dec. Filtering on 4624 gives 12 logons, and these four fall inside that window.

| Date and time | Account | Logon type | Comment |
|---------------|---------|------------|---------|
| 30/11/2026 22:15:31 | vihari | 10 (Remote) | Remote logon after hours, explained by an HR email about holiday remote monitoring |
| 01/12/2026 02:00:03 | svc_backup | 5 (Service) | Matches the nightly backup at 2am on the notice board |
| 01/12/2026 03:12:47 | betti_user | 10 (Remote) | Remote logon in the middle of the night |
| 01/12/2026 08:00:12 | McSkidy_Admin | 2 (Local) | McSkidy's own login |

### 4. Check the alibis

The notice board explains most of the activity. There's a new intern, the backups run at 2 am every night, and a reminder from the IT lead says the built-in Administrator account is for emergencies only.

betti_user has no explanation anywhere and stands out for these reasons:

- It was created by the built-in Administrator account, while the other two accounts were created by the IT lead Vihari, from his own account.
- The creation happened at 23:47 at night.
- It is also conveniently a member of the Administrators group.
- It logged in remotely at 03:12 while the office was empty.

Correlating these events suggests that the Administrator account was used outside its emergency purpose to create a new admin/acc. That's my conclusion from the log and the notice board.

The IT lead's account also logged in remotely at 22:15 on 30 Nov, after the office emptied, and it is a member of the Administrators group. That looked odd at first, but an HR email in the mailbox clarified that the IT lead will be logging in remotely over the holidays to monitor the systems. This gives the logon a legitimate explanation, so I cleared it. The email explains the pattern of activity, but it cannot prove that the person behind that particular logon was the IT lead, which is a limit of alibi checks in general.

Two earlier logons on 29 Nov complete the picture. Putting the events in order gives this sequence.

| Date and time | Event | What happened |
|---------------|-------|---------------|
| 29/11/2026 23:41:09 | 4624 | Administrator logs in, logon type 10 (Remote) |
| 29/11/2026 23:47:36 | 4720 | Administrator creates betti_user |
| 29/11/2026 23:52:10 | 4624 | betti_user logs in, logon type 10 (Remote) |
| 01/12/2026 03:12:47 | 4624 | betti_user logs in again, logon type 10 (Remote) |

The built-in Administrator account, which is meant for emergencies only, logged in remotely at night, created a new account about six and a half minutes later, and that account logged in remotely about four and a half minutes after being created. All of this happened within about eleven minutes, and it is the strongest evidence in the room because it ties the Administrator account's activity directly to the new account. My inference is that one person did all three steps from the timing, since the events don't show where the connections came from.

The Security log holds only 15 events, which are the three creations and the 12 logons, so it contains no record of who added betti_user to the Administrators group. I am inferring that the same actor who created the account also gave it admin rights. In a real investigation I would look for event 4732, which Microsoft documents as a member being added to a security-enabled local group.

### 5. Lock them out

In Local Users and Groups, open the account's properties and tick **Account is disabled**. This blocks the account without deleting it, which keeps it available as evidence. This gave me the flag to the room. 

## Looking for the root cause

The mailbox contains a message McSkidy flagged as phishing, a "paid holiday" offer received on 30 Nov at 07:58. 

Its indicators od Compromise/Phishing are:

- The From and Reply-To addresses use different domains, and both differ from the company's own domain.
- An offer that is too good to be true, with a deadline of 23:59 the same night.
- A request to keep the offer secret until it has been claimed.
- A link asking the recipient to confirm details with their usual work login, which suggests credential harvesting.

I first wondered whether this email explained how the attacker got in, but the timeline doesn't support that. The betti_user account was created on 29 Nov at 23:47, which was **before** this email arrived. So the attacker already had Administrator-level access by the time this email was sent, and the email can't be what provided it. This is my reading of the timestamps. The room hints that the root cause is related to passwords, and the next day should cover it.

## Takeaways

- Review accounts, group membership and account creation events together, since each one alone can look normal.
- Check who performed an action as well as what was done. An account created by the wrong account is a signal.
- Logon type and time of day add context to a 4624 event.
- Disable suspicious accounts instead of deleting them, so the evidence stays intact.
- Compare timestamps before assigning a cause to an incident.
