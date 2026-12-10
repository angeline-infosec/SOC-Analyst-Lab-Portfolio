# [Let Myself In](https://tryhackme.com/room/sqli-aoc2026-doaxahxvpp) - TryHackMe

**Platform:** ![TryHackMe](https://img.shields.io/badge/TryHackMe-1abc9c?style=flat-square) | **Event:** Advent of Cyber 2026 | **Topic:** SQL injection, authentication bypass, parameterised queries

## Scenario

An email offering a fully paid December off landed in every inbox in Wareville at once, and the whole town packed up and left. Only McSkidy stayed behind, holding the fort alone from her SOC hall. She has spent weeks tracking the GET Bandits, the web application hackers behind the breaches and alerts across town, and now their signature has surfaced again against the Bank of Wareville Admin Portal: an authentication bypass that passes straight through the login page without a valid password. They also left a stash of their own files on the dashboard behind it, so McSkidy decides to get in the same way they did.

## Learning Objectives

- Understand what an authentication bypass is and why login pages are prime targets
- Understand what SQL injection is and why it is dangerous
- Bypass a login using a basic SQL injection payload
- Understand how parameterised queries prevent SQL injection

## Task 1: Introduction

There was no AttackBox or VM to start for this room, everything runs in the Split view browser. I clicked on View Site, and it opened the Bank of Wareville Admin Portal, marked as Authorised Personnel Only. It has a username field, a password field, a Log In button and a Query Preview panel underneath that shows the SQL query being built as you type.

<img width="653" height="723" alt="image" src="https://github.com/user-attachments/assets/7d2337db-3bdb-4c66-b469-cb912b77ebf9" />


## Task 2: Breaking In

### What an authentication bypass is

Most apps use a login to guard sensitive areas like admin panels, customer data, and payments. An authentication bypass lets an attacker slip past that login without a real username or password. It is one of the first things attackers try because one successful bypass often lands them straight in an admin account. Broken authentication has its own place in the [OWASP Top 10](https://owasp.org/Top10/A07_2021-Identification_and_Authentication_Failures/).

The room lists a few ways to do it:

- **Default or weak credentials:** leftover accounts like `admin` / `admin` that nobody changed.
- **Logic flaws:** browsing straight to a page that never checks whether you logged in, or tampering with a value like `isAdmin=false` on its way to the server.
- **Session and token tricks:** guessing, replaying or forging the cookie or token the app uses to remember who you are.
- **SQL injection:** feeding the login form input that rewrites the database query behind it, so the query approves you anyway. This is the focus of the room.

These are not only classroom examples. The room mentions CVE-2022-1388, a flaw in F5 BIG-IP that let unauthenticated attackers bypass authentication on the iControl REST interface ([NVD](https://nvd.nist.gov/vuln/detail/CVE-2022-1388), [CISA advisory AA22-138A](https://us-cert.cisa.gov/ncas/alerts/aa22-138a)). That one is not SQL injection, it only shows how much damage a login bypass can do.

### What SQL injection is

Most web apps keep their data (usernames, passwords, balances) in a database and talk to it using SQL. When you log in, the application takes what you typed and drops it straight into a query like this:

```sql
SELECT * FROM users WHERE username = 'mcskidy' AND password = 'letmein';
```

If the database finds a matching row, you are in. The trouble starts when the app trusts your input too much. If it does not sanitise what you type (clean and check it so it cannot be treated as code), you can smuggle your own SQL into the fields and change what the query does.

The room's example is typing `' OR 1=1 --` into the username box, which turns the query into:

```sql
SELECT * FROM users WHERE username = '' OR 1=1 -- ' AND password = '';
```

Broken down piece by piece:

- `username = ''`: the opening `'` I typed closes the username early, leaving it empty.
- `OR 1=1`: `1=1` is always true (a tautology), and joining it with `OR` makes the whole condition true no matter what the username or password is.
- `-- ' AND password = ''`: the `--` starts a SQL comment, so the database throws away everything after it, the password check included.

The query no longer asks for the user whose username and password both match. It now matches every row in the table, the app sees rows come back, assumes the login worked and lets you in.

<img width="600" height="700" alt="image" src="https://github.com/user-attachments/assets/cb137e8b-f2ee-46c6-98d0-c0b1efb65268" />

I have covered the other types of SQL injection (union-based, blind, time-based and out-of-band) in my earlier notes, so this room is the simplest case of the same:

- [SQL Injection Introduction](https://github.com/angeline-infosec/offensive-techniques-red-team-labs/blob/main/SQL-Injection/SQL-Injection.md) (theory and payload cheat sheet): [my notes](NOTES-LINK)
- [SQL Injection Lab write-up](https://github.com/angeline-infosec/offensive-techniques-red-team-labs/blob/main/SQL-Injection/SQL-Injection-Lab.md) (second-order injection, UPDATE statements, blind injection with sqlmap)
- [SQL Injection practical lab](https://github.com/angeline-infosec/notes/blob/main/Web/SQL-Injection-Practical.md) (union, authentication bypass, boolean and time-based levels)

### Picking the lock

The Query Preview panel shows how my input gets chained into the query, so I started by typing ordinary text into both fields and watching where it landed. It sits inside single quotes, and nothing stops me from closing those quotes myself.

Since this is the most basic kind of SQL injection, I tried the simplest payload. I entered my own username, `mcskidy`, and used `' OR 1=1` as the password. The preview then showed:

```sql
SELECT * FROM users WHERE username = 'mcskidy' AND password = '' OR 1=1';
```

<img width="570" height="261" alt="image" src="https://github.com/user-attachments/assets/a2941b57-d56a-48b2-886a-1e18a4d71184" />

In SQL, `AND` is evaluated before `OR`, so this reads as `(username = 'mcskidy' AND password = '') OR 1=1`. I do not know the password, so the first half is false, but `1=1` is always true, which makes the whole condition true for every row. That is why the login accepted it.

One thing I noticed is the leftover `'` after `1=1` in the preview. On a real database that would normally cause a syntax error, so I think the preview is only a display and the real query on the server is built differently. This is my observation, and I haven't confirmed it. The room's own example uses the `--` comment in the username field instead, which avoids the leftover quote.

The portal opened onto the admin dashboard with the message "Authentication bypassed! You're in, McSkidy" and the flag.

<img width="932" height="597" alt="image" src="https://github.com/user-attachments/assets/d5da2dfa-dc81-4f35-8bc3-640c808290b3" />


### What was behind the login

The dashboard also had the GET Bandits' Operation Files, a log of the endpoints the crew has been hitting across Wareville:


<img width="863" height="467" alt="image" src="https://github.com/user-attachments/assets/340cd3b3-a7dc-42dd-8f22-6029050ffab1" />


Two of the three targets were hit through a login and one through a search box, so the Bandits go after any input that reaches a database. The room describes their methods as crude but effective, and my bypass took one attempt, so I agree with that.

### How the bank should have built it

The dashboard ends with a comparison of the vulnerable code and a safer version.

Vulnerable:

```python
query = "SELECT * FROM users WHERE username = '" + username + "' AND password = '" + password + "'"
cursor.execute(query)
```

Secure:

```python
query = "SELECT * FROM users WHERE username = %s AND password = %s"
cursor.execute(query, (username, password))
```

The vulnerable version concatenates user input directly into the query string, so the database cannot tell my input apart from the query itself. The secure version uses parameterised queries (also called prepared statements). The query structure is fixed first and the input is passed in separately, so it is always treated as data and never as SQL. With that in place, `' OR 1=1 --` would just be stored as a very odd username. More detail is in the [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html).

<img width="860" height="708" alt="image" src="https://github.com/user-attachments/assets/c00fd4e2-73ce-49fd-985a-8a8af229ea13" />

## Payloads

| Goal | Payload | Where I used it |
|---|---|---|
| Bypass login (room example) | `' OR 1=1 --` | Username field, as explained in the room |
| Bypass login for a known user | `' OR 1=1` | Password field, with `mcskidy` as the username |

## Key Takeaways

- An authentication bypass gets an attacker past a login without valid credentials, and a login page is a prime target because one success often means an admin account.
- SQL injection happens when the app drops user input straight into a query without sanitising it, so the database runs the input as part of the query.
- `OR 1=1` makes the condition always true, and `--` comments out whatever comes after it, such as the password check.
- Parameterised queries (prepared statements) are the fix. They keep the query structure and the user input separate, so input is only ever data.
- The Query Preview panel is something that should never ship to production, because it hands an attacker the exact query structure.
- The GET Bandits are the same crew from Behind Every Door. This is my own inference, but it is another room in this event where a web login or a hidden page was the way in.
- From the defender side, a login attempt with quotes, `OR 1=1` or `--` in the username or password is easy to spot in web logs. This is my own note and not from the room.
