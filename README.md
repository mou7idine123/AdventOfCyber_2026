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
