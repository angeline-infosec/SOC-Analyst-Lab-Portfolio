# [Gone Phishing](https://tryhackme.com/room/phishing-aoc2026-o2380uhfet) - TryHackMe 

Platform: ![TryHackMe](https://img.shields.io/badge/TryHackMe-1abc9c?style=flat-square) | **Event:** Advent of Cyber 2026 | **Topic:** Phishing, social  engineering and reading red flags in emails

## Scenario

McSkidy runs the SOC for TBFC, whose headquarters sit on `wareville.thm`. On December 1st she wakes up to an empty town and a SOC wall full of alerts about malicious traffic. The day before, every resident received a personalised email offering the whole of December off, fully paid, and every one of them believed it and left. Nobody broke a firewall or cracked a password. One phishing email emptied Wareville, and the task is to learn why it worked and how to spot the next one.

## Learning Objectives

- Understand what phishing is and why it fools almost everyone it reaches
- Learn the red flags that separate a genuine email from a convincing fake
- Work a live inbox and decide which emails are real and which are phishing

## Task 1: Introduction

The room opens with a quick test. The "You've won a prize!" button shows a Daily Prize Draw card announcing an iPhone 17 Pro Max, with a countdown timer and a "Claim my iPhone 17 Pro Max" button.

<img width="910" height="842" alt="image" src="https://github.com/user-attachments/assets/aecd94d5-2b67-4c9c-af83-df025de4b7dc" />


**Does this email appear legitimate?** 

No, it is an obvious phishing attempt. 

The room points out three things that gave it away:

- **The source:** real TryHackMe prizes show up in your dashboard, not inside a task.
- **The urgency:** a countdown timer is a pressure tactic and not a feature of real prize draws.
- **The ask:** any prize that makes you "confirm your details" is a red flag.

## Task 2: Why Phishing Works

The lab room starts with a real case. Between 2013 and 2015, Google and Facebook wired more than 120 million dollars to a man in Lithuania. He never attacked their firewalls. He registered a company in Latvia with the same name as Quanta Computer, a real supplier both firms already paid, and then emailed invoices to the staff who handled those payments, backed by forged contracts and counterfeit stamps. The paperwork looked legit and expected, so it naturally got paid.

This is a source linked by the room: [US Attorney SDNY press release](https://www.justice.gov/usao-sdny/pr/lithuanian-man-sentenced-5-years-prison-theft-over-120-million-fraudulent-business)

### Phishing is persuasion, not hacking

Phishing is a malicious scam delivered electronically, usually by email, that tricks a person into doing something the attacker wants, such as clicking a malicious link/attachment, typing a password or approving a payment. The key word here is a person. It defeats a busy and trusting human not a firewall or crack code. That makes phishing a form of **social engineering**, which means manipulating people instead of machines. The room compares it to a con artist in a maintenance uniform who gets a door held open without picking any lock.

### The levers that moved a whole town

My own inference about how attackers use cognitive load to get a footing, for example, They use more than two "levers" (urgency + Fear) to make the victim fall for these scams. 

| Lever | How it works | In the Wareville email |
|---|---|---|
| Authority | We tend to comply with requests that seem to come from someone in charge | It claimed to come from the reader's own employer |
| Tempting offer | A generous, unexpected gift lowers our guard and makes us want it to be real | A fully paid December off |
| Urgency | Time pressure pushes people to react instead of pausing to check | Act before the offer disappears |

### Why scale no longer gives it away

Mass scams used to be recognisable because the same clumsy email hit thousands of inboxes. AI has removed that since an attacker can now generate thousands of unique and personalised variants in one campaign, each with the right name and employer. That is how one operation reached every inbox in Wareville, and why the number of people getting an email is no longer a reliable clue.

### Phishing campaign lifecycle

Every campaign follows the same short sequence:

<img width="600" height="508" alt="image" src="https://github.com/user-attachments/assets/4c00b080-c50b-413f-8ec3-81c067e4b27a" />


Spam filters and email checks reject a lot of bad mail, but they are not perfect, and the polished AI-written phishing gets through. That makes the reader the last line of defence.

Try it yourself: the lure says "Wareville is giving you the entire December off, fully paid!" The lever it pulls is a **tempting offer**.

## Task 3: Reading the Red Flags

This task opens with a second real case from March 2016. A senior staffer on a US presidential campaign got an email that looked like a routine Google security alert, urging him to change his password through a button. It was forwarded to the campaign's help desk, which replied that it was legitimate. The aide later said he had meant to type illegitimate. The button was clicked, the password went into a lookalike login page and the private Gmail messages were published. The check happened, but returned the wrong answer. 

Another source linked by the room: [CNN fact sheet](https://edition.cnn.com/us/2016-presidential-campaign-hacking-fast-facts) 

### The five red flags

The persuasion levers leave fingerprints, and these are some of them to check.

1. **Real sender versus display name.** The friendly name at the top is only a label the sender chooses so anyone can set it to `TBFC HR`. Expand it to see the real address. A TBFC label on a stranger's address is the first flag.
2. **Lookalike domains.** Attackers register domains that resemble the real one. Examples from the room: `wareviIle.thm` (capital `I` in place of lowercase `l`), `wareville-hr.thm` (added the word hr) and `warevile.thm` (dropped letter).
3. **Masked links.** The text you see there is not necessarily where the link could go. A button reading "Confirm my holiday" can point to anywhere. Hover the cursor and always double-check. 
4. **Urgency and pressure.** Real organisations don't really demand action within minutes or a few hours, the pressure exists to stop you from thinking.
5. **Generic greetings.** "Dear Customer" instead of your name often means the same message has been sent to multiple people.

**An old rule that no longer holds:** bad spelling anf grammar used to give scams away, but attackers now use AI to write flawless, personalised messages, so good grammar doesn't mean it's legit or trusted.

### Checking a link before you click

- **Desktop:** hover over the link and read the true destination in the bottom corner of the browser.
- **Phone:** press and hold (long-press) to preview the address in a popup.
- If the domain does not match the text you were promised or looked like, do not click.
- If the request is unexpected, confirm it through a second channel, for example by calling a number you already trust and never one from the suspicious message.

The order matters: verify the source, then the destination, then the request. In the 2016 case, the sender looked like Google's, the greeting used his first name and the grammar was clean, but the button pointed at a shortened `bit.ly` link, and no genuine Google security alert sends you to a link shortener. When four signals look fine, the fifth can still decide it.


## Task 4: The Verdict

I clicked the View Site button, and it puts me in McSkidy's chair. The rule given at the start is that every real TBFC email comes from `wareville.thm`, and if an address or link does not end there, be suspicious. There are 11 emails, you get 2 lives, and a wrong call costs one. After each answer, the inbox explains the red flags.

The room has a few notes to remember:

- Not every alarming email is a scam. A genuine message can have a scary subject and demand quick action and still be real.
- A polished email with perfect grammar can still be fake.
- A lookalike domain or a mismatched link gives most scams away before tone or spelling does, so judge the sender and the destination.
- Some phishing arrives from a real, correct address because the sender's mailbox was stolen first. An unexpected request still needs a second channel even when the sender and link both check out.

### My approach

Besides the `wareville.thm` rule, I also looked at the cognitive load in each message, meaning which emotional pressures it stacks together in most phishing mails. 

The combinations I watch for are urgency + fear, too good to be true + urgency, fear + secrecy, and authority + urgency. A message that stacks two or more of these is built to make you react before you have the space to think. 

The Pressure pattern column below is my own reading and not part of the room's feedback.

### The 11 emails

| # | Sender | Subject | Verdict | Pressure pattern  | Why |
|---|---|---|---|---|---|
| 1 | `claims@perks-giveaway-now.thm` | Final Reminder: Claim Your Free Dash Cam Today | Phishing | Too good to be true + urgency | "Final reminder" implies an earlier message you never got, which makes the deadline manufactured. The domain has nothing to do with `wareville.thm`. Free hardware with no purchase is an offer that should raise an eyebrow. |
| 2 | `hr@wareville.thm` | 2027 Benefits Enrollment Is Now Open | Legitimate | None | Display name and address match, the link text and destination are the same domain and the tone is calm with a deadline weeks away. |
| 3 | `billing@tbfc-perks-reactivate.net` | Your TBFC Perks Membership Has Been Suspended | Phishing | Fear + small cost | Borrows TBFC's name for authority, but the address is `tbfc-perks-reactivate.net`. A tiny charge ($1.99) is easy to wave through without checking who is asking for card details. |
| 4 | `admin@tbfc-helpdesk-support.thm` | System Maintenance Notice: Your Account Will Be Suspended | Phishing | Fear + urgency + authority | "Dear User" instead of a name, a verify link to `tbfc-helpdesk-support.thm`, and a suspension threatened within hours when a real IT team would warn days ahead. |
| 5 | `marcus.reyes.bizdev@gmail.thm` | Business Development Opportunity | Phishing | Opportunity bait | A business offer from a personal Gmail address and not a company domain. "Hope you're doing well" reads as personal but likely went to a long list, and asking for a resume by reply before any hiring process is a shortcut nobody legitimate needs. |
| 6 | `noreply-events@zoom-webinars.us` | Social Media Manager Opportunity, Google AI | Phishing | Reward + urgency | Claims to be the Google AI talent team but the address is a `zoom-webinars.us` webinar system, not a Google domain. "Hi there" means it went to a list. |
| 7 | `diane.okafor.cfo@outlook-mail.thm` | Quick Favor, Need This Handled Today | Phishing | Authority + urgency + secrecy | A classic executive impersonation scam asking for gift cards. The address is free webmail and not a TBFC one, and "handle it today" and "keep this between us" are pressure tactics meant to stop you checking with anyone. |
| 8 | `helpdesk@wareville.thm` | Scheduled Maintenance This Weekend, No Action Needed | Legitimate | None | Same "maintenance" pretext as email 4, but sender and link both resolve to `wareville.thm`, you are addressed by name and the body asks for nothing. |
| 9 | `security@wareville.thm` | Friendly Reminder: Stay Alert for Phishing This Season | Legitimate | None | Genuine sender matching the display name, no link and no request, and its advice is the same advice this exercise teaches. |
| 10 | `delivery@warevile-post.thm` | Missed Delivery: Your Package Needs a Redelivery Fee | Phishing | Urgency + small fee | `warevile-post.thm` is missing a letter from wareville. Couriers do not email a payment link to release a held package, and "Dear Customer" with no tracking detail points to a wide list. |
| 11 | `townhall@warevile.thm` | You've Earned It: A Fully Paid December Off! | Phishing | Tempting offer + authority + urgency | The domain drops a letter from wareville, the news would never arrive as a surprise email, "click before this Friday" puts a deadline on a gift, and the button says "Confirm My Holiday" but points at `tbfc-holiday-2026.thm`. This is the email that emptied the town. |

Emails 4 and 8 both use maintenance as the subject, and the only things that separate them are the sender domain and whether the message asks you to do something.

**Flag:** `THM{********************}` 

## Key Takeaways

- Phishing is social engineering. It targets human judgment, and no software flaw is involved.
- Attackers stack authority, a tempting offer and urgency, so treat any message that pulls two or more of these as suspect.
- AI has removed the old tells. Mass sending, bad grammar and clumsy wording no longer identify a scam.
- Run the checks in order: verify the source, then the destination, then the request.
- Hover over links (long-press on mobile) before clicking, and read the real sender address and not the display name.
- Confirm unexpected requests through a second channel you already trust, even when the sender and link look right, because the mailbox may have been stolen.
- A scary or urgent tone does not make an email fake, and a polite one does not make it real. Judge the sender and the destination.
- Spam filters help but are not perfect, so the reader is the last line of defence. Report before you click.

## Further Reading

- [Phishing Basics](https://tryhackme.com/room/phishingbasics)
- [Phishing Analysis Fundamentals](https://tryhackme.com/room/phishingemails1tryoe)
- [Phishing Emails in Action](https://tryhackme.com/room/phishingemails2rytmuv)
