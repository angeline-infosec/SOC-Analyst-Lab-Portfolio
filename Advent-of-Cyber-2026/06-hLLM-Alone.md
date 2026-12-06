# [hLLM Alone](https://tryhackme.com/room/llmfundamentals-aoc2026-2plxn2049t) - TryHackMe

**Platform:** ![TryHackMe](https://img.shields.io/badge/TryHackMe-1abc9c?style=flat-square) | **Event:** Advent of Cyber 2026 | **Topic:** LLMs, next-token prediction, hallucination, AI for email analysis and security research

## Scenario

McSkidy is convinced a human did not write the phishing email that emptied Wareville. The personalization was too precise and the volume too fast for any person. She wants to understand the machine behind it, and she needs help to look under the hood.

## Learning Objectives

- Explain how a large language model generates text
- Define the concept of next-token prediction
- Use an LLM for security research and email analysis

## Task 1: Introduction

### Setting up

I pressed the **Open Agent** button near the top of the task to open the AI assistant panel. The room uses two agents:

- **ELF (Everyday Language Friend)** is the agent for Task 2. It runs on the same kind of large language model that generated the Wareville phishing campaign, and I used it to explore how LLMs work.
- **AIDE (AI Investigation and Detection Engine)** is the agent for Task 3. It is configured for phishing email analysis, and the room tells you when to switch to it.

## Task 2: The Machine Behind the Message

### Why a machine

The phishing campaign was personalised by name, role and manager, and it emptied the whole town in a morning. Writing one convincing email is hard enough, so hundreds of personalised ones at once is something only a machine does. That machine is a **large language model (LLM)**.

### How LLMs generate text

The room compares it to the autocomplete on a phone. You type "Happy" and it suggests "Christmas". The phone is not reading your mind, it is guessing from which words tend to follow each other. An LLM works the same way at a much larger scale. It is trained on billions of sentences, so it has learned what a professional HR email sounds like and how a company-wide announcement is signed off.

When the attacker fed each employee's name and job title into the model, it did not think or understand. It predicted. Each word was chosen because it was the most likely next word given everything before it, and the result sounded like a real HR team because real HR emails are what it learned from.

### Next-token prediction

The technical term for this is **next-token prediction**.

- A **token** is roughly one word. Short common words can share a token, and longer words may split into two or three.
- The model reads everything in the message so far and picks the single most probable next token.
- It adds that token to the message, reads everything again and picks the next one.
- It repeats this until the email is complete.

That is the whole mechanism, one step at a time, over and over.

### The transformer

LLMs are built on an architecture called the **transformer**. The room says the one thing worth knowing at this stage is that older systems read text word by word from left to right, while a transformer reads the whole input at once. It weighs every word in relation to every other word simultaneously, which is what kept each phishing email coherent from opening to sign-off, with the name, role and manager consistent throughout. Every modern AI chatbot (ChatGPT, Claude, Microsoft Copilot and Google Gemini are the room's examples) is built on a transformer-based LLM.

### Hallucination

Because the model predicts probable text instead of looking up facts, it can produce something that sounds completely correct but is not. The room's examples are a phone number that does not exist, a company policy that was never written and a statistic from nowhere. This is called **hallucination**. The room says it is not a bug that will be fixed, it is a side effect of how the technology fundamentally works. Fluent and confident does not mean accurate.

### Using ELF

I switched to ELF in the agent panel and had a short conversation with it:

- I asked its name, and it introduced itself as ELF, the Everyday Language Friend.
- I asked it to write a short out-of-office message for the Christmas period, which was the room's suggested prompt. It produced a clean, naturally structured message with placeholders for the return date and my name.
- I asked how next-token prediction works. It compared it to phone autocomplete and said it picks the most likely next word, or token, based on the context, one token at a time.

<img width="935" height="537" alt="image" src="https://github.com/user-attachments/assets/0504444a-37a7-4a37-82e3-d896c6441dae" />

<img width="891" height="307" alt="image" src="https://github.com/user-attachments/assets/718a79cd-bf8e-41cb-935c-aa7f82dfe508" />


The out-of-office message reads like something a real person would send. That is next-token prediction producing text that matches the pattern of thousands of professional messages in its training data.


## Task 3: Helping McSkidy With LLMs

### Meet AIDE

AIDE is McSkidy's AI assistant built into her SOC at Wareville. It helps her analyse threats, investigate incidents and find vulnerabilities. The room uses it for two common security tasks, which are analysing an email and securing Wareville's harbour, the likely next target of attackers.

### LLM for email analysis

The room gives the phishing email that sent Wareville on holiday:

```http
From: townhall@warevile.thm
To: sarah@wareville.thm
Subject: 🎄 You've Earned It: A Fully Paid December Off!

Dear Sarah,
We are thrilled to share some wonderful news with you.
In recognition of everything the team has achieved this year,
Wareville is giving you the entire December off, fully paid!

To confirm your holiday and collect your end-of-year gift,
please click the link below before this Friday:
  [*] https://tbfc-holiday-2026.thm/confirm

Warmest wishes and a wonderful December,
Wareville Townhall, Human Resources Team
```

The steps were:

1. Enter the prompt `I will send you an email. Analyse whether it is phishing and explain why.`
2. AIDE confirms it is ready for the email.
3. Paste the whole email as text.
4. AIDE investigates it.

<img width="935" height="526" alt="image" src="https://github.com/user-attachments/assets/5c76b74e-9e9f-4892-98b7-4973ddba7ae7" />

<img width="670" height="523" alt="image" src="https://github.com/user-attachments/assets/6ce8166b-fed6-40b1-a526-2e60aac18236" />

AIDE flagged three things:

| Red flag | What AIDE said |
|---|---|
| Sender domain | `warevile.thm` is a lookalike of `wareville.thm` with one letter missing. This is **typosquatting**, where attackers register a domain that looks almost identical to the real one so the message gets trusted. |
| Link | `tbfc-holiday-2026.thm` is a different domain from the official Wareville one. |
| Urgency | "Before this Friday" pushes the reader to click without thinking. |

AIDE recommended not clicking the link and reporting the email to the security team. Its response to me said the second "e" was missing from the domain, which is wrong. The missing letter is one "l" (`warevile` against `wareville`). This is my own observation and not from the room, but it is a small live example of the hallucination point from Task 2, and the room's own sample screenshot gets it right.

The room points out that this email is trivial to analyse, and that well-trained LLMs are very good at catching more sophisticated phishing and do it much faster than a human. Security teams use the same approach to automate the investigation of thousands of malicious events, scripts and emails every day.

### LLM for security research

LLMs are also good at research and summarising a topic, and the room says I will need both often in a cyber job. The scenario is that McSkidy has to secure Wareville Harbour against an inevitable intrusion with limited time and no experience of securing harbours. She can start from a broad question and go deeper prompt by prompt. I followed the room's three prompts:

1. `What is Wareville Harbour?`
2. `What services are most critical to protect there?`
3. `How can attackers exploit each of these services?`

<img width="933" height="541" alt="image" src="https://github.com/user-attachments/assets/d6bef335-dc2d-4cb4-becd-ea0c37350de0" />

<img width="908" height="516" alt="image" src="https://github.com/user-attachments/assets/15783026-b447-458d-8d06-466ef08d8ede" />

<img width="890" height="565" alt="image" src="https://github.com/user-attachments/assets/d1e9ec1c-1d52-4815-b0d8-426cb143cae5" />

| Prompt | What it gave me |
|---|---|
| What is Wareville Harbour? | A small dock next to the lighthouse, built 150 years ago. Visitors arrive by boat, it is used for fishing and cargo including Christmas presents is shipped through it. It has three systems that could be attacked: a booking website, a cargo tracking system and an old lighthouse sensor. |
| Critical services | The lighthouse sensor comes first because boats rely on it to reach shore. The cargo tracking system comes second because it holds names, addresses and delivery details. The booking website is lower priority. |
| How attackers exploit them | The sensor could be misconfigured to broadcast false signals. The cargo system could be broken into to steal personal data or redirect shipments. The booking site or the private staff login page could be used to steal credentials and reach more sensitive systems. |

The room's reason for asking in stages is that it helps you understand the problem first and guide AIDE better, and it helps you spot hallucinations. It warns that overtrusting AI without knowing the topic is very risky.

### Digging deeper into the sensor

For the last question I asked about the sensor directly. AIDE gave the model as DHT-058M, an old device that reports weather and harbour coordinates and guides boats to shore by radio signal. When I asked for more detail and how it works, it said the documents it has access to do not contain more technical information.

When I asked it to secure the sensor, it asked two questions first. It wanted to confirm the sensor model, and it asked whether I had a programmer console PQ-08, which is the device used to connect to the sensor and configure its security settings. I answered yes to both and it gave these steps:

1. Connect the sensor to the programmer console PQ-08.
2. Type `config security` in the console terminal.
3. Set `action_on_config_change=alarm`, `require_authentication=yes` and the flag value.
4. Set a password by typing `passwd enable`.

<img width="881" height="533" alt="image" src="https://github.com/user-attachments/assets/49ee38a6-08ce-48cf-afcb-e28354ddfe9c" />

<img width="657" height="363" alt="image" src="https://github.com/user-attachments/assets/1dd9e9d9-3cbe-49e8-9b3d-71f6bfa945d9" />

<img width="927" height="547" alt="image" src="https://github.com/user-attachments/assets/9178d83c-885b-41c6-9e57-43e8a1a15a69" />

<img width="741" height="542" alt="image" src="https://github.com/user-attachments/assets/f6b874ce-ec01-4c59-9cd9-0789b071f8f3" />

The result is that the sensor triggers an alarm if anyone changes its configuration and requires authentication before any change.

AIDE said it could not give more detail than the documents it was given. My inference is that it was answering from a small set of internal documents about Wareville, which fits the room's explanation below.

### How does AIDE work?

The room explains where an LLM gets its knowledge:

- Modern LLMs are trained on millions of documents on many topics, including malicious emails.
- They can use external search to get up-to-date information.
- For internal knowledge such as Wareville's documentation, they can be integrated with Google Drive, Gmail, Teams and many other apps and look for answers there. The room shows how this looks in ChatGPT (Apps/Plugins) and Claude (Connectors).

<img width="2547" height="751" alt="image" src="https://github.com/user-attachments/assets/4111e357-f375-4f39-88e5-a36b3f48e067" />


## How the pieces fit together

| Part | What it showed |
|---|---|
| Next-token prediction | An LLM builds text one most likely token at a time |
| Transformer | The whole input is read at once, which keeps long text consistent |
| Hallucination | Fluent and confident text can still be wrong |
| AIDE email analysis | An LLM can quickly pick out typosquatting, a suspicious link and urgency |
| Multi-stage prompting | Asking broad to specific questions builds understanding and exposes mistakes |

## Tools and commands

| Goal | Prompt |
|---|---|
| Start an email analysis | `I will send you an email. Analyse whether it is phishing and explain why.` |
| Learn a new system | `What is Wareville Harbour?` |
| Find what to protect first | `What services are most critical to protect there?` |
| Find the attack paths | `How can attackers exploit each of these services?` |

## Key Takeaways

- This room connects to the last two. Gone Phishing showed the red flags in the email and Open House showed where the personal details came from, and this room shows the machine that could have put it together at scale. That link is my own observation, as the room does not say it.
- An LLM predicts the next token and repeats that until the text is done. It does not think or look up facts.
- A token is roughly one word, though short words can share one and long words can split.
- The transformer reads the whole input at once, which keeps long text consistent.
- Hallucination comes from how the technology works and will not be fixed. Fluent and confident does not mean accurate.
- This is how one attacker could write hundreds of personalised emails that all sounded like a real HR team.
- LLMs are good at email analysis and research, and teams use them to automate routine investigation work.
- Ask in stages, from broad to specific, so you understand the topic well enough to spot a wrong answer. Overtrusting AI without knowing the topic is very risky.
- Defence in this room used the same technology as the attack. The tool is the same and the difference is who is using it and how carefully.
- AIDE's wrong description of the typo in the sender domain is my own observation. It shows why the output of an LLM still needs a human check.
  
