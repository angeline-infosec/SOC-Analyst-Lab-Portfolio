# [Next Door Neighbour](https://tryhackme.com/room/idor-aoc2026-n8fbmwsa5v) - TryHackMe

**Platform:** ![TryHackMe](https://img.shields.io/badge/TryHackMe-1abc9c?style=flat-square) | **Event:** Advent of Cyber 2026 | **Topic:** IDOR, enumeration, authentication vs authorisation

## Scenario

McSkidy knows who she is dealing with now. The web focus, the way they work through a site endpoint by endpoint and the sheer cheek of it all point to the GET Bandits. The next question is how much damage they have already done, and the Gazette's subscriber portal is where she is most worried. Thousands of Wareville residents have accounts on it, with names, addresses and payment details inside.

She still has her own subscriber login, so rather than wait to find out what the bandits managed, she logs in as herself and tries the first thing they would have tried.

## Learning Objectives

- Understand what an IDOR is and why it happens
- Spot a number in a web address that you are allowed to change
- Read another user's private data by changing it
- Understand why hiding the number does not fix anything

## Task 1: The Portal Has Been Busy

I clicked on Start Machine, grabbed the IP address (10.48.181.185), started the VPN on my lab machine and ran an nmap scan as usual:

```shell-session
nmap -sCV 10.48.181.185 -Pn
```

<img width="825" height="347" alt="image" src="https://github.com/user-attachments/assets/1b127c0d-e113-4706-be74-753b4254ba51" />

The scan showed two open ports:

 22-SSH and 80-HTTP 

The http-title on port 80 was "Sign in - Gazette Subscribers", so the web page was a login portal. The scan also showed that the `PHPSESSID` cookie does not have the `httponly` flag set. The room doesn't mention this, so it is my observation.

## Task 2: One Number Away

### The Coat Check

The room explains the idea with a hotel coat check. You hand over your coat, the attendant gives you ticket number 42, and your coat goes on hook 42. When you come back, you hand over the ticket and the attendant fetches whatever is on hook 42.

Now picture an attendant who never looks at your face. You walk up, say "forty-three please," and they hand you somebody else's coat without a second thought. You did not pick a lock or sneak past anyone. You asked politely for something that was not yours, and nobody checked. Websites apparently do this constantly.

### What an IDOR is

**IDOR** stands for **Insecure Direct Object Reference**. Websites keep your data in numbered slots and often put that number straight into the web address, so the site knows which one to fetch. That number is the coat check ticket.

It becomes an IDOR when the site fetches whatever number you ask for without checking whether it is yours. The number sits in the address bar, and you are free to type anything you like in there.

### Your own account first

I visited http://10.48.181.185/ and it was The Wareville Gazette Subscriber Portal, a plain sign-in page.

<img width="1568" height="573" alt="image" src="https://github.com/user-attachments/assets/f4a5f4fd-b5ba-4dbf-bd26-38897fac017a" />


I signed in with McSkidy's subscriber details from the room:

```
mcskidy:h0meAl0ne2026
```

and landed on her account page:

<img width="897" height="630" alt="image" src="https://github.com/user-attachments/assets/7a3a8d0e-7ae2-4fd9-8187-b63761557ff7" />

All of this is information she is entitled to see but no one else. 

### The address bar

Looking at the link at the top of the browser, it seemed suspicious:

```http
http://10.48.181.185/account.php?user_id=54
```

<img width="695" height="28" alt="image" src="https://github.com/user-attachments/assets/6a1eae42-daa2-4425-a300-6a46db5c2436" />


A web address carries instructions as well as a location. Everything before the `?` says which page you want, and everything after it tells that page what to show. Each instruction is a name and a value joined by `=`, and that pairing is called a **parameter**.

Here the name is `user_id` and the value is `54`, which is McSkidy's slot number. The page is not showing her account because she signed in as herself. It is showing her account because the address says `54`.

So the number was sitting there in plaintext and I could change it to look at other people's content. So I decided to try that.

### Changing one number

I changed `54` to `1`. The room says accounts are created in order, so the smallest numbers are the oldest accounts, which usually belong to the people who set the whole thing up.

<img width="706" height="520" alt="image" src="https://github.com/user-attachments/assets/1c9851a7-9fba-420c-b34b-10aa1710d469" />

It was Wendell Barlowe's account. His private account notes had a message about what has been happening in Wareville and a portal recovery key, the flag. 

The note said that every household that clicked had somebody named on the Gazette's own staff page, and every one of those emails quoted something the Gazette had already published. Whoever is doing this read the town first and then wrote to it. He had raised it with the council twice and been told both times not to alarm anyone. This ties straight back to the Open House room, where the staff page, the archive and the PDF metadata gave the attacker everything for those emails.

That is the whole break-in. There were no tools, no payload and nothing that would look unusual in a log. I asked for a different number, and the site gave it to me without confirming authentication and authorization. 

I also tried a few other numbers out of curiosity:

| user_id | Name | Subscription |
|---|---|---|
| 50 | Sadie Nkemdi | Print, daily |
| 30 | Fenella Ferris | Print, daily |

Every number I tried loaded a different person's account.

### Enumeration

**Enumeration** means trying every number in turn to see what comes back. I did it by hand for a few accounts, but an attacker would write a short script that requests every number from 1 upwards and saves whatever comes back.

A site with fifty thousand subscribers could be emptied in a couple of minutes this way. The room says this is how real-world breaches of millions of customer records have happened.

### So why did that work?

McSkidy logged in properly with her own real password, so why did the site let her read someone else's account?

The missing check was there in both requests, not only the second one. When I asked for account 54, the site showed it to me without confirming it was mine. It just happened to be mine. The flaw was there the whole time but nobody noticed or was it ever alarmed until I asked for something I should not have.

When you ask for something from a website, especially something that has to do with another client's information, two things need to be checked:

| Check | Question it answers | How it happens |
|---|---|---|
| **Authentication** | "Who are you?" | You log in |
| **Authorisation** | "Are you allowed to have this specific thing?" | The site has to check this by itself every single time |

The Gazette portal does the first check and skips the second. It confirms you are logged in as somebody, then trusts the number in the address bar to decide what to show you. Being logged in as one user gets treated as permission to see any user. As McSkidy puts it, they checked her ticket and never checked her face.


## Task 3: Hiding the Number Is Not a Fix

When a developer finds out their site has an IDOR, the tempting fix is to make the number harder to read. It does not work, and the room explains why.

### Attempt 1: disguise the number

Instead of `user_id=54`, the site sends `user_id=NTQ=`, which looks like it means something. But `NTQ=` is just the number 54 written in **Base64**, a way of rewriting data using a limited set of characters. It is a disguise and not a lock. Anything in Base64 can be turned straight back with no password, either with the `base64 -d` command or by pasting it into CyberChef.

So the attacker decodes it, gets 54, adds one, encodes 55 and carries on as before. All the disguise bought was about ten seconds.

### Attempt 2: long random identifiers

Instead of counting 1, 2, 3, the site gives every account a long random identifier, so there is no next number to guess. This genuinely helps and is worth doing, but it is still not a fix. If an attacker gets hold of a valid identifier some other way, such as a shared link or a forwarded email, the site will hand over that account just as happily as before. Guessing got harder, but asking did not.

### The real fix

The only thing that closes an IDOR is the site checking, every single time, that the account you are asking for is yours before it sends anything back. The check has to happen on the server, where you cannot touch it, because anything the browser is trusted to enforce can be ignored.

McSkidy writes it up and sends it to the Gazette. One site, one hole, and she found it before the bandits finished with it. But if the portal was this easy, she wonders what the rest of the town looks like.

## How the pieces fit together

| Piece | What it showed |
|---|---|
| `user_id=54` in the address bar | The site picks the account from a number I control |
| Changing it to `1` | The site never checks whether the account is mine |
| Trying 50 and 30 | Every number returns a different person's account |
| Base64 and random IDs | Disguises that slow an attacker down without closing the hole |

## Tools and commands

| Goal | Command or tool |
|---|---|
| Scan the target for open ports and services | `nmap -sCV <ip> -Pn` |
| Test for an IDOR | Change the number in the address bar |
| Decode a Base64 value | `base64 -d` or CyberChef |
| Check many numbers quickly | A short script that requests each number (enumeration) |

## Key Takeaways

- An **IDOR** happens when a site fetches whatever number you ask for without checking that it belongs to you.
- A web address carries instructions as well as a location. The part after `?` is made of parameters, each a name and a value joined by `=`.
- Being logged in is not the same as being allowed. **Authentication** asks who you are and **authorisation** asks whether you may have this specific thing.
- The missing check was present in my own account request too. Nothing showed the flaw until I asked for someone else's data.
- **Enumeration** turns one IDOR into a full data dump, because every number can be requested in turn.
- Base64 is a disguise and not protection, since anyone can decode it in seconds.
- Random identifiers make guessing harder, but a leaked identifier still works. Only a server-side ownership check fixes an IDOR.
- This room links back to Open House. The Gazette's own note says the attacker read the town first and wrote to it afterwards, which matches what that room showed.
