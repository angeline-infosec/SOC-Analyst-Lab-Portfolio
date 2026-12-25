# [IAM Home Alone](https://tryhackme.com/room/awssecurity-aoc2026-qajqc5u42z) - TryHackMe


**Platform:** ![TryHackMe](https://img.shields.io/badge/TryHackMe-1abc9c?style=flat-square) | **Event:** Advent of Cyber 2026 | **Topic:** AWS IAM enumeration, role switching, S3 and Lambda

## Scenario

McSkidy and Echo have worked out that Techo is hiding at the Power Plant. The plant's systems are in lockdown, the controls are in a cloud account, and Techo has locked them out. McSkidy remembers an old temporary account that might still work, so my job was to use it to get back in and unlock the plant.

## Learning Objectives

- Enumerate IAM users, policies and roles from the AWS Console
- Understand what role assumption ("Switch Role") does and perform it
- Read objects from an S3 bucket
- Run a function with the Lambda console Test feature

## Task 1: Introduction

### What is IAM?

IAM (Identity and Access Management) is the AWS service that controls who can access an account and what they can do in it, using users, groups, roles and policies.

### What is Lambda?

AWS Lambda runs a small piece of code on demand, without me having to manage a server.

### Starting the environment

I clicked **Cloud Details** at the top of the room and then **Generate Environment**. After a few minutes the environment was ready.

<img width="662" height="668" alt="image" src="https://github.com/user-attachments/assets/616a111b-8896-47a0-9f91-9400b6939e09" />


From the **Credentials** tab I opened the AWS Console link and signed in with the details given, keeping the region as `us-east-1`. Then I searched for **IAM** and opened it.

<img width="1516" height="784" alt="image" src="https://github.com/user-attachments/assets/ee41d22a-bdea-4207-bb06-aa89227514ec" />


The dashboard was full of **Access denied** alerts, this is expected, because the console tries to load account details automatically and my temporary user isn't allowed to read them.

## Task 2: Enumeration

Before doing anything, the idea is to look around and see what can be used.

An **IAM user** is an identity in an AWS account that a person or application can use. Permissions can be attached to a user directly or through a group.

I clicked **IAM users** in the left menu and found six users: `mcskidy`, `echo`, `techo`, `000000000000`, `111111111111` and my temporary user (599219321000), which is named after the account ID.

<img width="1548" height="661" alt="image" src="https://github.com/user-attachments/assets/cb539c3e-df7e-44e7-9844-6fe02b6ca78e" />


I opened `mcskidy` and found no policies at all. `mcskidy`, `echo` and `techo` were in no groups either, so they were locked out.

<img width="1568" height="754" alt="image" src="https://github.com/user-attachments/assets/404270c2-9b7d-40d1-9903-a0458c067bf3" />


Then I opened the temporary user 599219321000, went to **Permissions**, and expanded `TempUserPolicy`. It had an `sts:AssumeRole` entry for a single role.

```json
{
  "Action": ["sts:AssumeRole"],
  "Resource": "arn:aws:iam::599219321000:role/PowerPlantAuditRole",
  "Effect": "Allow",
  "Sid": "AssumeRoleA"
}
```

<img width="1568" height="636" alt="image" src="https://github.com/user-attachments/assets/013ff45f-0980-4cb1-a4dc-92464ebeb9d5" />


### Answers

* How many IAM users are there in total in this account?

  6

## Task 3: Finding A Way

A **role** is an identity with its own permissions but no password. I can't sign in as a role, I can only take it on temporarily if its **trust policy** allows it. The trust policy lists who can become the role, such as a user, another role or an AWS service.

I clicked **Roles** on the left-hand side panel, searched for `PowerPlantAuditRole`, and expanded its policy in the **Permissions** tab. It gave read access to an S3 bucket.


In **Trust relationships**, the trusted entity was my temporary user, so I was allowed to assume this role.

<img width="1568" height="631" alt="image" src="https://github.com/user-attachments/assets/888c09c6-7db1-418b-bbac-a304b6f06700" />


### Answers

* What is the name of the first role you found?

  PowerPlantAuditRole

## Task 4: Escalation

**Switch Role** is the console version of `sts:AssumeRole`. It swaps my current permissions for the role's permissions without logging me out, until I switch back or the session expires.

I clicked the account menu in the top right, chose **Switch Role**, entered the account ID and `PowerPlantAuditRole`, and gave it the display name "Escalate".

<img width="1145" height="732" alt="image" src="https://github.com/user-attachments/assets/1d700938-42e3-4597-b555-ffa740e89833" />


### Into the vault

**S3** stores files as **objects** inside **buckets**. With the right permissions, I can open a bucket like a folder and view or download what's inside.

I searched for S3 in the search bar and found one bucket, `wareville-powerplant-vault-599219321000`, with four files: `ops-access.txt`, `password.txt`, `powerplant-status.txt` and `techo-notes.txt`.

<img width="1568" height="695" alt="image" src="https://github.com/user-attachments/assets/4bd107ca-d9ef-442c-85c1-71748a7fa860" />

<img width="1568" height="586" alt="image" src="https://github.com/user-attachments/assets/56e9b852-a193-4fb7-bfe1-63679c01155e" />

I downloaded them all to review the contents, but the most important information was in `password.txt`, which contained `TechoWasHere99`, and `ops-access.txt`:

```
Ops role for PowerPlant systems: PowerPlantOpsRole
Assume it if you actually need to touch the controls.
```

<img width="763" height="472" alt="image" src="https://github.com/user-attachments/assets/15efa4ef-b389-4c1f-ba43-18277a6543bb" />


### Becoming Ops

I went back to IAM, Roles, and searched for `PowerPlantOpsRole` and read its policy, `PowerPlantOpsAccess`. It can list Lambda functions, and it can view and invoke only `PowerPlantUnlock`.
```
 {
            "Action": [
                "lambda:GetFunction",
                "lambda:GetFunctionConfiguration",
                "lambda:InvokeFunction"
            ],
            "Resource": "arn:aws:lambda:us-east-1:599219321000:function:PowerPlantUnlock",
            "Effect": "Allow",
            "Sid": "ReadAndInvokeLabLambdaOnly"
        }
```

<img width="1568" height="708" alt="image" src="https://github.com/user-attachments/assets/d13a5a9d-2eb2-4cfa-bdb8-d9dcdf3f3346" />


I don't have access to that role yet, I'm still at PowerPlantAuditRole:

```
"arn:aws:iam::599219321000:user/599219321000",
                    "arn:aws:iam::599219321000:role/PowerPlantAuditRole"
```

so I used **Switch Role** again, this time with `PowerPlantOpsRole`.

<img width="1097" height="735" alt="image" src="https://github.com/user-attachments/assets/e72e9b0d-bccf-4596-a30b-847aac29e6de" />


### Answers

* What is the access code you found inside the vault?

  TechoWasHere99

* What is the name of the second role, the one found in the vault file?

  PowerPlantOpsRole

## Task 5: Unlock

I searched for **Lambda** and opened the `PowerPlantUnlock` function.

<img width="1568" height="704" alt="image" src="https://github.com/user-attachments/assets/bad72d51-edad-45e2-9798-f2beb09c3efb" />


I clicked **Test**, clicked on Create a new test event and named it `PowerPlantTest`, left the code brackets empty, saved it and tested it. The result was `ACCESS DENIED` because there was no access code.

<img width="1022" height="443" alt="image" src="https://github.com/user-attachments/assets/114264eb-31da-4a72-8505-4a39b0cacfcd" />


I then added the code from the vault, the password.txt content: TechoWasHere99, saved and tested again.

```json
{
  "password": "TechoWasHere99"
}
```

The status changed to `ACCESS GRANTED`, and the reactor core, cooling system, turbine control, main gate and security doors were all unlocked.

<img width="1568" height="642" alt="image" src="https://github.com/user-attachments/assets/38e7be0b-5152-4951-b72f-d570153c3258" />

### Answers

* What is the flag returned once the Power Plant is unlocked?

  THM{th3_f1n4l_sh0wd0wn}

## Task 6: Epilogue

Access to the Power Plant was fully restored, and McSkidy and Echo headed there in case Techo was still inside.

Techo got in because his access was far bigger than it needed to be. 

The room suggests [Security Principles](https://tryhackme.com/room/securityprinciples) and [Cloud Security Pitfalls](https://tryhackme.com/room/cloudsecuritypitfalls) to learn how to prevent that.


### How to prevent this

- Remove temporary users and access keys once they are no longer needed.
- Give users and roles only the permissions their job needs, including the right to assume other roles.
- Keep trust policies tight and require MFA before a sensitive role can be assumed.
- Never leave passwords in text files in a bucket. A service such as AWS Secrets Manager is made for storing them.
- Keep secrets out of Lambda environment variables too. This function read its password from one, and anyone allowed to view the function's configuration can see those values.
- Watch CloudTrail for unusual role switching. Reading S3 objects and invoking Lambda functions are data events, which are not logged unless you turn them on.

## How the pieces fit together

| Step | What it gave me |
|---|---|
| IAM users and `TempUserPolicy` | Permission to assume `PowerPlantAuditRole` |
| Trust relationships | Confirmation that the role trusted my user |
| Switch to `PowerPlantAuditRole` | Read access to the S3 vault |
| `password.txt` and `ops-access.txt` | The access code and the second role name |
| Switch to `PowerPlantOpsRole` | Permission to invoke `PowerPlantUnlock` |
| Lambda test | The unlocked plant and the flag |

## Tools and commands

I did this room in the console. The room also gives CloudShell commands for the same steps.

| Goal | Command |
|---|---|
| Check who I'm acting as | `aws sts get-caller-identity` |
| List users and roles | `aws iam list-users`, `aws iam list-roles` |
| Read a role and its trust policy | `aws iam get-role --role-name <role>` |
| Assume a role | `aws sts assume-role --role-arn <arn> --role-session-name <name>` |
| List and copy bucket files | `aws s3 ls`, `aws s3 cp` |
| Run a Lambda function | `aws lambda invoke` |

`assume-role` returns a temporary access key, secret key and session token, which have to be exported as environment variables before later commands run as that role.

## Key Takeaways

- Start by enumerating. One `sts:AssumeRole` line was the way in.
- Assuming a role here needed both a permission on my user and a trust policy on the role that named my user.
- Passwords and role names shouldn't be left in readable files, because whoever can read the bucket gets the next step too.
- Least privilege means giving each identity only what it needs, and forgotten temporary accounts should be removed.
