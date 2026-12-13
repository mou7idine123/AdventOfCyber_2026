# Advent of Cyber 2026

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Category](https://img.shields.io/badge/Category-Password%20Security-blue)
![Day](https://img.shields.io/badge/Day-02-green)

This repository contains my write-ups, solutions, and key takeaways from the TryHackMe Advent of Cyber 2026 event.

---

## Day 2 — Key Under the Mat

### Challenge Overview

This challenge explores the risks associated with weak and reused passwords, how attackers exploit poor password practices to gain unauthorized access to systems, and how users can effectively manage and protect their credentials.

The challenge concludes with three practical exercises demonstrating common password-related security risks.

### Learning Objectives

- Understand the risks of weak and predictable passwords.
- Understand credential stuffing and password reuse.
- Learn how to create strong passwords.
- Understand the importance of password managers.
- Understand the role of multi-factor authentication (MFA).

---

## Task 2 — Weak Passwords

### Question 1

**Which attacker technique reuses the same leaked password across multiple services?**

**Answer:** Credential stuffing

Credential stuffing is an attack technique in which attackers use previously leaked credentials to gain unauthorized access to accounts on other platforms. This technique exploits the tendency of users to reuse passwords across multiple services.

<img width="1840" height="271" alt="Credential stuffing" src="https://github.com/user-attachments/assets/443afc56-c071-433a-afe8-03ea9eb6672b" />

### Question 2

**What is the name of the error users make when they create passwords such as `qwerty`, `tyuiop`?**

**Answer:** Keyboard patterns

Passwords based on predictable keyboard sequences are particularly vulnerable because attackers can easily guess them using common password lists and pattern-based attacks.

<img width="1802" height="149" alt="Keyboard patterns" src="https://github.com/user-attachments/assets/2975adf2-1068-4a0a-816c-3f1147e69efb" />

---

## Task 3 — Strong Passwords

### Question 1

**What is the most important best practice you should use in a password?**

**Answer:** Length

<img width="1802" height="149" alt="Password length" src="https://github.com/user-attachments/assets/c2887e26-3b3a-457a-8315-ddb550aa04e4" />

To create a strong and secure password, we should follow these recommendations:

- Use at least 16 characters whenever possible.
- Make passwords as unpredictable as possible.
- Use a unique password for every account.
- Avoid common words, predictable patterns, and personal information.
- Use randomly generated combinations of uppercase letters, lowercase letters, numbers, and special characters.

Password length and unpredictability are more important than complexity alone.

---

## Task 4 — Password Managers and MFA

### The Danger of Password Reuse

McSkidy's investigation revealed the real danger: the elves were reusing the same weak passwords across SleighTrack and their personal accounts.

Password reuse is one of the most dangerous password security mistakes. It is like using the same key for your house, your car, and your office. If someone obtains that key, everything becomes vulnerable.

When a website suffers a data breach, attackers can take the leaked credentials and attempt to use them across other services.

### Security Countermeasures

Two effective solutions to reduce these risks are:

- **Password Manager:** Generates and securely stores strong, unique passwords for different accounts.
- **Multi-Factor Authentication (MFA):** Adds an additional layer of security, making unauthorized access more difficult even when a password has been compromised.

### Question 1

**What is the name of the password you can't forget when you are using a password manager?**

**Answer:** Master password

A master password protects access to the password manager's vault. Therefore, it should be long, unique, and difficult to guess.

<img width="1802" height="149" alt="Master password" src="https://github.com/user-attachments/assets/68f0b920-2384-4351-8720-489619882786" />

---

## Task 5 — Practical Challenges

> [!WARNING]
> This section contains challenge flags.

### Challenge 1 — The Break-In

**What is the flag for The Break-In challenge?**

**Flag:**

```text
THM{Ch3ckl1st_B34ts_H4ck3rs}
```

### Challenge 2 — The Stalker's Notebook

**What is the flag for The Stalker's Notebook challenge?**

**Flag:**

```text
THM{Y0ur_P0st5_4r3_Clu35}
```

### Challenge 3 — The Spare Key

**What is the flag for The Spare Key challenge?**

**Flag:**

```text
THM{MFA_St0ps_Br34ch3s}
```

---

## Key Takeaways

| Security Risk | Recommended Protection |
|---|---|
| Weak passwords | Long and unpredictable passwords |
| Password reuse | Unique passwords for every account |
| Credential stuffing | Unique passwords and MFA |
| Keyboard patterns | Randomly generated passwords |
| Personal information exposure | Avoid personal details in passwords |
| Stolen credentials | Multi-factor authentication |
| Password management difficulties | Password manager |

---

## Conclusion

This challenge demonstrates that password security is a fundamental aspect of cybersecurity. Weak and reused passwords provide attackers with opportunities to compromise multiple accounts.

By using long, unique, and unpredictable passwords, combined with password managers and multi-factor authentication, users can significantly reduce the risk of unauthorized access.

---

**Platform:** TryHackMe

**Event:** Advent of Cyber 2026

**Day:** 02

**Challenge:** Key Under the Mat

**Status:** Completed


# Day 3 — Gone Phishing

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Category](https://img.shields.io/badge/Category-Social%20Engineering-blue)
![Day](https://img.shields.io/badge/Day-03-green)

## Challenge Overview

This challenge explores phishing, one of the most common social engineering techniques used by attackers to deceive people into revealing sensitive information or performing malicious actions.

Throughout this challenge, we learn why phishing is effective, how attackers exploit human psychology, how to identify suspicious emails, and how to protect ourselves against phishing attempts.

## Learning Objectives

- Understand phishing and social engineering.
- Identify psychological manipulation techniques.
- Recognize common phishing email red flags.
- Understand deceptive domains and masked links.
- Learn how to verify suspicious requests safely.
- Develop practical phishing detection skills.

---

## Task 2 — Why Phishing Works

Phishing does not necessarily exploit technical vulnerabilities. Instead, it exploits human behavior, emotions, trust, and decision-making.

Attackers commonly rely on three persuasion techniques:

- **Authority:** Impersonating a trusted organization or person.
- **Reward:** Offering an attractive opportunity or benefit.
- **Urgency:** Creating time pressure to prevent careful thinking.

### Question 1

**Phishing tricks a person into acting rather than breaking into software. What is the general category of attack this makes it?**

**Answer:** Social engineering

Social engineering is the manipulation of people into performing actions or revealing confidential information that benefits an attacker.

<img width="1802" height="149" alt="Social engineering" src="https://github.com/user-attachments/assets/43edcd37-5f26-4c2f-b0d0-d1338fd4ca51" />

### Question 2

**The Wareville email pushes readers to act before the offer disappears. Which persuasion lever does that time pressure create?**

**Answer:** Urgency

Attackers create a false sense of urgency to encourage victims to act immediately without verifying the legitimacy of the request.

<img width="1802" height="149" alt="Urgency" src="https://github.com/user-attachments/assets/d76f7d80-6bb0-4954-ae34-5de85621ebea" />

### Question 3

**The Google and Facebook fraud reached the staff who paid the invoices, never the security teams. Phishing therefore targets ______ rather than machines?**

**Answer:** People

Phishing primarily targets human behavior rather than technical vulnerabilities. Even organizations with advanced security systems can become victims of social engineering.

<img width="1802" height="149" alt="Human targets" src="https://github.com/user-attachments/assets/bc642d89-2c8a-4c49-9e39-f2e21791865b" />

---

## Task 3 — Identifying Phishing Emails

In the previous task, we learned that phishing relies on authority, attractive offers, and urgency.

These manipulation techniques often leave identifiable warning signs, commonly known as **red flags**.

Recognizing these indicators can help us identify suspicious emails before becoming victims.

### The Five Phishing Red Flags

#### 1. Real Sender vs. Display Name

The display name of an email is simply a label chosen by the sender. It does not guarantee the sender's identity.

For example, an attacker may use the display name `TBFC HR` while sending the email from an unrelated address.

Always inspect the sender's actual email address instead of trusting the display name alone.

#### 2. Lookalike Domains

Attackers may register domains that closely resemble legitimate domains to deceive recipients.

| Domain | Description |
|---|---|
| `wareville.thm` | Legitimate domain |
| `wareviIle.thm` | Character substitution |
| `wareville-hr.thm` | Additional word |
| `warevile.thm` | Missing character |

These deceptive domains are designed to appear legitimate at first glance.

This technique is commonly associated with typosquatting and domain impersonation.

#### 3. Masked Links

The visible text of a hyperlink does not necessarily represent its actual destination.

For example, a button labeled `Confirm my holiday` could redirect the victim to a malicious website.

Always preview the destination of a link before clicking it.

#### 4. Urgency and Pressure

Phishing emails frequently contain messages such as:

- "Act immediately!"
- "Your account will be suspended."
- "Confirm your information before midnight."
- "Claim your reward before it expires."

These messages are designed to create pressure and prevent the recipient from carefully evaluating the request.

#### 5. Generic Greetings

Generic greetings such as `Dear Customer` or `Dear Employee` may indicate that the same message has been distributed to a large number of potential victims.

Although generic greetings alone do not prove that an email is malicious, they can be an additional warning sign.

---

### Question 1

**On a desktop, what action lets you preview a link's true destination without clicking it?**

**Answer:** Hovering

Hovering the mouse cursor over a hyperlink generally allows the user to preview its actual destination without opening it.

<img width="1802" height="149" alt="Hovering over a link" src="https://github.com/user-attachments/assets/05c95b29-325d-4755-abd9-c5c246ec0294" />

### Question 2

**An email's display name reads TBFC HR, but the real address ends in `@wareviIle.thm` with a capital I (I) where the lowercase l (l) should be used instead. What kind of deceptive domain is this?**

**Answer:** Lookalike domain

A lookalike domain imitates a legitimate domain by using visually similar characters, additional words, or minor spelling modifications.

<img width="1802" height="167" alt="Lookalike domain" src="https://github.com/user-attachments/assets/92015043-3ea7-461f-9a4a-fb0c3e58cebe" />

### Question 3

**You get an unexpected, urgent request that claims to be from your employer. Before acting, you should confirm it through a separate, known-good route. What is this route called?**

**Answer:** Out-of-band verification

Out-of-band verification involves confirming a suspicious request through an independent and trusted communication channel.

For example, instead of replying to a suspicious email, an employee can contact their employer using a previously verified phone number or an official internal communication platform.

<img width="1802" height="167" alt="Out-of-band verification" src="https://github.com/user-attachments/assets/f55f5970-3779-4284-926e-72435b403d50" />

---

## Task 5 — Practical Challenge

> [!WARNING]
> This section contains the challenge flag.

The practical challenge focuses on applying phishing detection knowledge to identify suspicious messages and recognize social engineering attempts.

### Flag

```text
THM{wareville_mcskidy_last_line_of_defense}
```

---

## Security Recommendations

| Phishing Technique | Recommended Protection |
|---|---|
| Sender impersonation | Inspect the actual sender address |
| Lookalike domains | Carefully verify domain names |
| Masked links | Hover over links before clicking |
| Urgency and pressure | Evaluate requests before acting |
| Malicious attachments | Avoid opening unexpected attachments |
| Credential theft | Use multi-factor authentication |
| Fraudulent requests | Perform out-of-band verification |
| Social engineering | Provide cybersecurity awareness training |

---

## Key Takeaways

- Phishing targets human behavior rather than machines.
- A trusted display name does not guarantee a legitimate sender.
- Attackers exploit authority, urgency, trust, and rewards.
- Small differences in domain names can indicate impersonation.
- Suspicious requests should be verified through an independent communication channel.
- Phishing awareness is an essential component of cybersecurity.
- Technical security controls alone cannot eliminate social engineering risks.

---

## Conclusion

This challenge demonstrates that cybersecurity is not exclusively a technical problem. Human behavior plays a significant role in the success of cyberattacks.

Even organizations with advanced security infrastructure can become victims of phishing if their employees are manipulated into making unsafe decisions.

By recognizing phishing indicators, verifying suspicious requests, and developing strong security awareness, individuals can become an effective line of defense against social engineering attacks.

---

**Platform:** TryHackMe

**Event:** Advent of Cyber 2026

**Day:** 03

**Challenge:** Gone Phishing

**Category:** Phishing and Social Engineering

**Status:** Completed


# Day 4 — /home Alone

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Category](https://img.shields.io/badge/Category-Linux-blue)
![Day](https://img.shields.io/badge/Day-04-green)

## Challenge Overview

This challenge focuses on Linux filesystem navigation and the use of basic Linux commands to locate and inspect files within an Apache web server directory.

## Solution

### Step 1 — Navigate to the Apache Directory

To find the flag, navigate to the `/var/www/` directory, which is commonly used to store web server files.

```bash
cd /var/www/
ls -la
```

### Step 2 — Locate the ecto1 Directory

Look for the directory named `ecto1` and navigate into it.

```bash
cd ecto1
ls -la
```

### Step 3 — Read the Shell Script

Inside the directory, locate the shell script named `call-ecto1.sh`.

Use the `cat` command to display its contents.

```bash
cat call-ecto1.sh
```

## Flag

```text
call-ecto1.sh
```

## Commands Used

| Command | Description |
|---|---|
| `cd` | Navigate between directories |
| `ls -la` | List files and directories, including hidden files |
| `cat` | Display the contents of a file |

## Key Takeaways

- Understand the Linux filesystem structure.
- Navigate directories using the command line.
- Locate and inspect shell scripts.
- Understand the purpose of the `/var/www/` directory.

---

**Platform:** TryHackMe

**Event:** Advent of Cyber 2026

**Day:** 04

**Challenge:** /home Alone

**Status:** Completed
