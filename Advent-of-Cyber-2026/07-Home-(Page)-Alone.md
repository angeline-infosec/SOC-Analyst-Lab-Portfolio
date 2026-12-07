# [Home (Page) Alone](https://tryhackme.com/room/webbasics-aoc2026-hap1rzb4an) - TryHackMe

**Platform:** ![TryHackMe](https://img.shields.io/badge/TryHackMe-1abc9c?style=flat-square) | **Event:** Advent of Cyber 2026 | **Topic:** HTML, CSS, JavaScript, DNS and HTTP

## Scenario

Home alone in an empty Wareville, McSkidy isn't ready to panic. Last week on Day 6, she used an LLM to investigate the email that sent Wareville away on holiday. Today, it's time to focus on the suspicious URL buried inside it. By taking it apart and learning how the website really works, we will uncover who was behind the phishing email and learn many things along the way.

## Learning Objectives

- Learn the building blocks of a web page: HTML, CSS, and JS
- Explore how the World Wide Web works behind the scenes
- Investigate the URL and get closer to uncovering the AoC mystery

## Task 1: Introduction

The email that sent the whole town on "holiday" has a link in it, `https://tbfc-holiday-2026.thm/confirm`, and in this room we investigate the link.


## Task 2: How a Web Page Is Made

The email probably ahd two objectives. To leave the town undefended with McSkidy home alone, and lure everyone into clicking the link, and the attackers had already disabled the real site but McSkidy saved a copy in the TBFC office, so I opened it safely.

I clicked View Site and a tool called "How Websites Really Work" opened with three tabs:

<img width="638" height="627" alt="image" src="https://github.com/user-attachments/assets/53b5369a-b73c-4e4d-874b-f7232a37aaa7" />


| Tab | What it shows |
|---|---|
| The Site | The page a victim sees, a festive HR portal quietly harvesting credentials |
| The Code | The HTML behind that page, annotated line by line |
| The Request | The DNS lookup and HTTP conversation the browser needs to load it |

<img width="1960" height="903" alt="image" src="https://github.com/user-attachments/assets/7e882f17-4d4c-414c-be94-e138c8c466ae" />

<img width="1221" height="642" alt="image" src="https://github.com/user-attachments/assets/68a6c7ad-744f-4f14-8cdf-3c4f7857bf26" />

<img width="1207" height="762" alt="image" src="https://github.com/user-attachments/assets/a380379c-c6b9-474e-aa43-bed0000e2d75" />


### The three pillars of a website

| Language | Job | Example |
|---|---|---|
| HTML | Structure of the page, written in tags | `<h1>`, `<p>`, `<img>` |
| CSS | Style of the page, written in rules | `h1 { color: red; }` |
| JavaScript | Interactivity and animation | Pop-ups, notifications, apps like TryHackMe |

The whole page sits inside `<html>`, which holds `<head>` (title, styles, JavaScript) and `<body>` (what you actually see). CSS rules go inside a `<style>` tag. A simple phishing page like this one does not need JavaScript.

### The Site tab

The first tab showed the **TBFC Holiday Gift Portal**. It asks for a name, department, the systems used daily, the team's security tools and, in a red box, the user's **current system password**.

<img width="953" height="870" alt="image" src="https://github.com/user-attachments/assets/459fe036-5d05-4570-94dc-275fd948ddc8" />


### The Code tab

The second tab showed the HTML the browser builds the page from:

```html
<!DOCTYPE html>
<html>

  <head>
    <title>TBFC Holiday Gift Portal</title>
    <style>
      body   { background: #fdf6e3; font-family: Arial; }
      h1     { color: #1a4731; }
      button { background: #c9a84c; color: #1a4731; }
    </style>
  </head>

  <body>
    <h1>🎄 TBFC Holiday Gift Portal</h1>
    <p>Please confirm your details below.</p>

    <form method="POST" action="/submit">

      <label>Full Name</label>
      <input type="text" value="Sarah" />

      <label>Department / Team</label>
      <input type="text" />

      <label>Which systems and applications do you use daily?</label>
      <textarea rows="2"></textarea>

      <label>For account verification, please enter your current system password</label>
      <input type="password" />

      <label>What security tools does your team use?</label>
      <textarea rows="2"></textarea>
      <small>Our IT team uses this to ensure your systems stay correctly configured during your time off.</small>

      <button type="submit">Claim My Gift →</button>

    </form>
  </body>

</html>
```

| Line | What it is | What it means |
|---|---|---|
| 1 | `<!DOCTYPE html>` | Tells the browser this is a web page. Without it, browsers guess and often guess wrong |
| 6-10 | `<style>` block | CSS for colours, fonts and layout. It makes the page look like a professional HR portal |
| 17 | `method="POST"` | POST sends data to the server when the form is submitted. GET only fetches a page |
| 28-29 | `type="password"` | A real HR form never asks for your system password. This field should have stopped everyone |
| 35 | `type="submit"` | Clicking "Claim My Gift" sends everything in the form to the server |

Once a user clicks the button, everything they typed goes to the attackers. The tools employees use, the security software installed, their roles and their password. They want as much confidential information about Wareville and TBFC as possible while McSkidy is home alone.

### Trying it myself

The room gave the simplest HTML page, to save as `webpage.html` and open in a browser to see the webpage it produced, I tried it in my own way. 

I liked how the portal looks, so I copied its HTML and styling, made it my own, saved it as an `Hi.html` file and opened it in my browser. It rendered straight away, because a web page is just a text file that the browser reads and draws.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <title>CyberSecurity Student Portal</title>
  <style>
    body   { background: #fdf6e3; font-family: Arial; max-width: 500px; margin: 40px auto; text-align: center; }
    h1     { color: #1a4731; }
    label  { display: block; text-align: left; font-weight: bold; }
    input  { width: 100%; padding: 8px; margin: 6px 0 16px; box-sizing: border-box; }
    button { background: #c9a84c; color: #1a4731; border: none; padding: 10px 20px; font-weight: bold; cursor: pointer; }
  </style>
</head>
<body>
  <img src="https://tryhackme.com/img/favicon.png" width="100px">
  <h1>🎓 I'm a CyberSecurity Student!</h1>
  <p>Huh, where are the jobs!?!</p>

  <form>
    <label>Name</label>
    <input type="text" placeholder="Your name" />

    <label>Dream job</label>
    <input type="text" placeholder="Any job. Please." />

    <button type="button">Apply Anywhere →</button>
  </form>
</body>
</html>
```

<img width="995" height="653" alt="image" src="https://github.com/user-attachments/assets/3b3d29c0-0505-4c26-90e3-a32adeef00d3" />


## Task 3: GET Bandits and Their Site

The **GET Bandits**, named for their specialty in web applications and cyber attacks, are supposedly a duo. The green **Echo** and the red **Techno**. They are surely behind the phishing email, the website and the whole operation.

<img width="1800" height="1050" alt="image" src="https://github.com/user-attachments/assets/1ef158d5-460d-48e1-9782-1fd3d5b4c89a" />


### DNS

Before the browser can load anything, it has to find the website. **DNS** is the protocol that translates domain names like `tbfc-holiday-2026.thm` into IP addresses like `10.10.87.42`. Machines only understand IP addresses, so this happens every time you open any website.

| Step | From | To | What happens |
|---|---|---|---|
| 1 | Your browser | DNS resolver | Asks "what is the address for `tbfc-holiday-2026.thm`?" |
| 2 | DNS resolver | Your browser | Replies with the server's IP, `10.10.87.42` |
| 3 | Your browser | Web server | Connects to that IP and requests the page |


### HTTP requests and responses

Browsers and websites talk using **HTTP**. The browser sends a **request** ("give me the `/confirm` page") and the website sends back a **response** with the HTML, CSS and JavaScript. 

The whole process:

1. You open the URL, such as `https://tbfc-holiday-2026.thm/confirm`
2. Your browser resolves `tbfc-holiday-2026.thm` to `10.10.87.42`
3. Your browser connects to that IP address
4. Your browser picks the page from the URL: `/confirm`
5. Your browser requests the page via HTTP
6. The website responds with the web page content

**HTTPS** is the secure version of HTTP. Requests and responses work the same, but the traffic is encrypted so no one can spy on it.

When someone in Wareville opened the page, their browser made a **GET** request. When they clicked "Claim My Gift", it made a **POST** request that sent their data to the same server.

| Method | When it is used |
|---|---|
| GET | Opening a page in a web browser |
| POST | Logging in, sending a form, adding a comment and so on |
| DELETE | Deleting a comment, user and so on |

Along with the page and method, the browser sends **headers**, lines that clarify the request (for example, `User-Agent` describes your browser and OS). The server replies with the data, its own headers and a **status code**, such as `200` (OK) or `404` (Not Found). Status codes show whether something worked, and they are also used to monitor for cyber attacks.

### The Request tab

| Request (browser → server) | Meaning |
|---|---|
| `GET /confirm HTTP/1.1` | A request to GET the confirm page |
| `Host: tbfc-holiday-2026.thm` | Domain you requested to access |
| `User-Agent: Mozilla/5.0` | The identifier of your web browser |
| `Accept: text/html` | Formats your browser accepts |

| Response (server → browser) | Meaning |
|---|---|
| `HTTP/1.1 200 OK` | Server's status code |
| `Content-Type: text/html` | The body is an HTML page |
| `Content-Length: 1842` | Size of the HTML page in bytes |
| `Set-Cookie: session=abc123; HttpOnly` | Server stores a record in your browser |

<img width="1207" height="762" alt="image" src="https://github.com/user-attachments/assets/21724ce9-4372-4b07-9d31-a4937834166a" />


Reading and understanding the room was enough to answer the questions. This was the easiest room in AoC 2026 so far, and a lot of it, like DNS and how HTTP requests work, I had already covered in my CCNA training.

## Key Takeaways

- A web page is built from HTML (structure), CSS (style) and JavaScript (behaviour).
- A phishing page does not need to be complicated. A simple HTML form with a convincing design and a password field was enough to fool a whole town.
- DNS turns a domain name into an IP address, then HTTP is how the browser asks for the page and gets it back.
- GET fetches a page and POST sends your data to the server, so the "Claim My Gift" button is what sent everything to the attackers.
- A real HR form will never ask for your system password.
- HTTPS only means the traffic is encrypted. It does not mean the site is trustworthy.
- Headers like `User-Agent` and status codes like 200 and 404 are what analysts read to understand what happened and to spot attacks.
