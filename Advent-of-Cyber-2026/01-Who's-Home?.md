The event starts in a min. 
There we go,
Who's Home?
McSkidy isn't alone in Wareville. Can she find out who's home by assessing user accounts?

McSkidy stops and takes a deep breath. She has managed to regain access to her SOC (Security Operations Centre), but it seems her worries were true... she's HOME ALONE! With everyone gone, she would expect the cyberspace across Wareville to be silent, but that's not quite the case. From her SOC she has detected signs that she's not quite alone here. This could mean either one of her townspeople also did not fall for the suspicious holiday offer, or... we have an unwanted guest in Wareville. One that means the town harm, and McSkidy is the only one able to stand in their way. Time to get your detective hat on, or a Santa hat if you wish; it is Christmas after all. Whatever you're sporting on your head, it's time to put it to use and figure out who's active by assessing User Accounts. However, before we discuss user accounts we must first understand operating systems.

Learning Objectives
By the end of this room, you will be able to:

* Understand what an operating system does and why it keeps track of user accounts.
* Tell the difference between standard user and administrator accounts, and explain how groups and built-in accounts fit in.
* Use Local Users and Groups and Event Viewer to review accounts, account creations and logins.
* Spot a suspicious account and disable it.

Operating Systems
In our prologue we helped identify which hardware is good for what task. Well, hardware can't do much on its own; something needs to tell it what to do. That's the job of the operating system (OS), the software that sits between you and the hardware. Every time you open an app or save a file, you're asking the OS, and the OS makes it happen.
Common operating systems you may be familiar with include Windows, macOS and Linux (very important in the world of cyber security; stick with your AoC journey to learn more!). McSkidy's workstation runs on an OS called ElfOS, exclusively available in Wareville, but it's closest to Windows, so our examples will be from Windows.
The OS keeps a list of everyone allowed to use the machine, checks who you are when you log in and controls what you can access. Each person on that list has a user account, and if someone is on the Wareville Workstation who shouldn't be, their account is where we'll find them.

Answer the questions below
What tells hardware what to do?
Operating System



User Accounts
A user account is your ID badge for a computer. It's made up of a username (who you are) and a password (proof that it's really you). Each account also gets its own files, settings and desktop, so one person's stuff stays separate from everyone else's.
One thing worth knowing: accounts don't disappear when people leave. Wareville may be empty, but every resident's account is still sitting on the Wareville Workstation. Any one of them could be used by someone who shouldn't have it, which is exactly why McSkidy needs to check them.
Not All Accounts Are Equal
Not everyone gets the same ID badge when signing up. On Windows, there are two main types of account:

* Standard users get an account which can use apps and manage their own files, but can't change how the machine is set up.
* Administrators get the master key. They can install software, change settings, and create, change or disable other accounts.

What decides which account you get? Groups. Windows puts accounts into groups: standard users go in the Users group, and admins go in the Administrators group. Give someone the master key who shouldn't have it, and they can do almost anything to the machine.
Windows also comes with a couple of built-in accounts, Administrator and Guest, which exist on every machine. Administrator is meant for setup and recovery and Guest for occasional visitors; both are usually left unused or disabled, so if one of them is suddenly busy, that's worth a closer look. Accounts which are inactive or considered malicious should be disabled.

Checking the Accounts
Windows gives administrators two useful tools for keeping an eye on accounts.
Local Users and Groups shows every account on the machine.

Open an account's Properties to see:

* General: account details, and the Account is disabled checkbox, which disables an account without deleting it.
* Member Of: which groups the account belongs to, which tells you whether it's an admin.


Event Viewer is the machine's diary. Windows records important events as they happen, each with an Event ID. Two are worth knowing today:

* 4720: a user account was created
* 4624: an account successfully logged in


Between these two tools, you can find out who has access, what they can do, when their account appeared and when they last logged in. That's everything McSkidy needs to find her unwanted guest.


Answer the questions below
Which group gives an account full control of a Windows machine?
Administrators
Which tool shows a record of events on a Windows machine?
Event Viewer
What Event ID shows a successful login?
4624

Click the green View Site button to access the Wareville Workstation. Click Power On and McSkidy will log in to her admin account. The workstation runs ElfOS, which works just like Windows and uses the same Event IDs.


Your job is to find the account that shouldn't be there. Follow the steps below.
Step 1: Who Has Access?
Double-click Local Users and Groups on the desktop. The Users folder lists every account on the machine.
Step 2: Who Are the Admins?
Click the Groups folder, then double-click Administrators to see its members. These accounts hold the master key.
Step 3: Who's New?
Double-click Event Viewer on the desktop. The Security log opens by default. Click Filter Current Log..., type 4720 in the Event ID box and click OK. You'll now only see accounts being created. Click each event to see who created which account in the details pane underneath, and note down each new account name.
Step 4: Who Was Active Last Night?
Click Filter Current Log... again, change the Event ID to 4624 and click OK. Wareville emptied at 18:00 on 30 Nov, so any login between then and McSkidy's own login at 08:00 on 1 Dec happened last night. Click each one and note down the account name.
Note: the lab shows dates as day/month, so 01/12/2026 is 1 December 2026, not 12 January.
Step 5: Check the Alibis
Every account you noted in Steps 3 and 4 is a suspect. Open the Notice Board and Mail from the desktop, and look for a good reason for each suspect to be there. If a suspect has a good reason, they're innocent. The one with no explanation at all is our unwanted guest.
Step 6: Lock Them Out
Back in Local Users and Groups, double-click the suspicious account. On the General tab, tick Account is disabled and click Apply. If you pick the wrong account, don't worry: you'll get a warning and it will be switched back on. Pick the right one and you'll get the flag!
Got some free time? Snoop around the workstation and you can find out how this malicious user got admin access in the first place. Spoiler: the root cause is related to passwords! Come back tomorrow to learn all about password security.

Answer the questions below
Who is the Employee of the Month?
vihari
Who is the new intern?
buzz
What is the flag you receive after disabling the imposter's account?
THM{b3tt1_d4ngs_l0ck3d_0ut}

To answer the qns in this lab, 

Step 1: Who Has Access?
I Double-clicked Local Users and Groups on the desktop. The Users folder lists every account on the machine:
Administrator		Built-in account for administering the computer
betti_user	Betti Dangs	
buzz	Buzz	
Guest		Built-in account for guest access to the computer
holly	Holly	Town Records
McSkidy_Admin	McSkidy	SOC Lead
svc_backup		Nightly backup service account
vihari	Vihari	IT Lead

Step 2: Who Are the Admins?

* Administrator
* betti_user
* McSkidy_Admin
* vihari


Step 3: Who's New?
Double-clicked Event Viewer on the desktop. The Security log opens by default. Click Filter Current Log..., type 4720  and there were 3 account creation events:
Audit Success	30/11/2026 10:05:22	4720	User Account Management
Audit Success	29/11/2026 23:47:36	4720	User Account Management
Audit Success	18/11/2026 11:20:14	4720	User Account Management
The most recent one on 30th nov details:
A user account was created.

Subject:
	Account Name:		vihari

New Account:
	Account Name:		buzz
Log Name:
Security
Source:
ElfOS-Security-Auditing
Logged:
30/11/2026 10:05:22
Event ID:
4720
Task Category:
User Account Management
Level:
Information
Keywords:
Audit Success
Computer:
MCSKIDY-PC
Admin Vihari created an account named buzz
Then on 29th nov another acc was created by the Administrator (Built-in account for administering the computer) account was named betti_user. Details:
A user account was created.

Subject:
	Account Name:		Administrator

New Account:
	Account Name:		betti_user
Log Name:
Security
Source:
ElfOS-Security-Auditing
Logged:
29/11/2026 23:47:36
Event ID:
4720
Task Category:
User Account Management
Level:
Information
Keywords:
Audit Success
Computer:
MCSKIDY-PC

Step 4: Who Was Active Last Night?
I clicked Filter Current Log, changed the Event ID to 4624 and there were 12 events:
Audit Success	01/12/2026 08:00:12	4624	Logon
Audit Success	01/12/2026 03:12:47	4624	Logon
Audit Success	01/12/2026 02:00:03	4624	Logon
Audit Success	30/11/2026 22:15:31	4624	Logon
Audit Success	30/11/2026 09:58:40	4624	Logon
Audit Success	30/11/2026 08:47:15	4624	Logon
Audit Success	30/11/2026 08:30:02	4624	Logon
Audit Success	30/11/2026 02:00:04	4624	Logon
Audit Success	29/11/2026 23:52:10	4624	Logon
Audit Success	29/11/2026 23:41:09	4624	Logon
Audit Success	29/11/2026 02:00:02	4624	Logon
Audit Success	28/11/2026 02:00:05	4624	Logon

but according to the room, Wareville emptied at 18:00 on 30 Nov, so any login between then and McSkidy's own login at 08:00 on 1 Dec happened last night. 

I looked at some of the most recent logs after 30th nov.
@	01/12/2026 02:00:03, a svc-backup process was running probably an automated task/service:
An account was successfully logged on.

Logon Information:
	Logon Type:		5 (Service)

New Logon:
	Account Name:		svc_backup
Log Name:
Security
Source:
ElfOS-Security-Auditing
Logged:
01/12/2026 02:00:03
Event ID:
4624
Task Category:
Logon
Level:
Information
Keywords:
Audit Success
Computer:
MCSKIDY-PC
and @01/12/2026 03:12:47 betti_user seemed to login remotely (sus):
An account was successfully logged on.

Logon Information:
	Logon Type:		10 (Remote)

New Logon:
	Account Name:		betti_user
Log Name:
Security
Source:
ElfOS-Security-Auditing
Logged:
01/12/2026 03:12:47
Event ID:
4624
Task Category:
Logon
Level:
Information
Keywords:
Audit Success
Computer:
MCSKIDY-PC
Finally @01/12/2026 08:00:12, McSkidy_Admin logged on locally.
An account was successfully logged on.

Logon Information:
	Logon Type:		2 (Local)

New Logon:
	Account Name:		McSkidy_Admin
Log Name:
Security
Source:
ElfOS-Security-Auditing
Logged:
01/12/2026 08:00:12
Event ID:
4624
Task Category:
Logon
Level:
Information
Keywords:
Audit Success
Computer:
MCSKIDY-PC


Step 5: Check the Alibis
I opened the notice board and noticed some important things 
The new intern was buzz. 
It's noted that backups run every night at 2 am which was one of the logged on events from before, that was a legitimate task at 2 am.
Probably the most important thing here is the note that says: 
Reminder: the built-in Administrator account is for emergencies ONLY. Nobody should be using it! – Vihari
We noticed before the Administrators group included the following users:

* Administrator
* betti_user
* McSkidy_Admin
* vihari

Vihari notes that it should be only used for emergencies, earlier one of the events/users logged on at odd times included Betti_user. Looking into the account creation details of betti_user, that specific account was created by Administrator account, although nothing suspicious in itself, it stood out since the other new accounts holly and buzz were both created by admin vihari. That makes betti_user the odd one out. Since that suggests account creation is not one of those situations the administrator account is used. 
With this information, I immediately opened the local users and groups menu openedto betti_user's properties under users and disabled the account which gave me the flag: THM{b3tt1_d4ngs_l0ck3d_0ut}

Opened the mail to find out that Vihari was the employee of the month. All questions are answered. Now I'm going to look for any clues that could suggest how the adversary got into privileged acc access.

Among other emails, I noticed there's a mail that Mcskidy flagged as Phishing:
Flagged by McSkidy: phishing
McSkidy, December is on us. Claim your paid holiday before midnight
From:
TBFC People & Culture <rewards@tbfc-holidays.example>
Reply-To:
noreply@tbfc-holiday-rewards.example
To:
McSkidy <mcskidy@tbfc.example>
Date:
30 Nov, 07:58
Hi McSkidy,
What a year it's been in Security Operations! Santa told us how much you put into the Wareville security overhaul, and we noticed every one of those late nights.
So we're doing something we've never done before.
All of December is yours: fully paid, fully covered, no work, no catch.
As part of our Season of Thanks initiative, every eligible employee in Wareville will get:

* A fully paid holiday to the destination of your choice (we know you've had your eye on HopSec Island)
* Your full December salary paid as normal, plus a festive bonus
* Total disconnection. Out-of-office is switched on automatically, so you won't need to check in, log on or think about work until 2 January.

Places are limited and given out on a first-come, first-served basis. To lock in your holiday, confirm your details using your usual work login before 23:59 tonight:
Claim My December
If you don't claim by the deadline, your place goes to a colleague on the waiting list, and we'd hate for you to miss out after everything you've done this year.
Please keep this offer to yourself until you've claimed. We want to surprise the rest of the team!
Warmest wishes for the season,
The TBFC People & Culture Team
The Best Festival Company · Wareville
This is an automated message. Please don't reply. If the link doesn't work, copy and paste it into your browser. Ale Enforcement staff are also eligible.

ElfOS blocked this link. McSkidy flagged this email as phishing, and the link really goes to https://tbfc-holiday-rewards.example/claim-december?user=mcskidy.

This was an obvious phishing email. The From and reply-to address don't match. There's an impossible, too good to be true offer provided while stressing on the time limit and if not claimed, it could be missed, which poses a sense of emergency. The domain name seems to be legit, so it might be spoofed. They're also asking to keep the mail a "secret," which is suspicious by itself. They're asking to login using the usual work login, which could suggest a credential harvesting attempt. 

Could this be it? Mcskidy is probably not the only one who got sent this email, maybe someone else clicked on the phishing link and entered their credentials. We know someone accessed the Administrator account and created the betti_user account, and added them to the administrator group which then logged in remotely at a suspicious time, triggering the alert. I wonder this was it. We'll find out tomorror ig. 
I am Mcskidy? lol
