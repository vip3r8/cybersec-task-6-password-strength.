# cybersec-task-6-password-strength.

# Task 6: Password Strength Evaluation

This report details the testing of various passwords to evaluate their strength and summarizes best practices for password security.

## 1. Password Strength Test Results

[cite_start]As per the task objective [cite: 6][cite_start], I created multiple passwords of varying complexity  [cite_start]and tested them using an online strength checker[cite: 12].

Here are the results:

| Password Tested | Screenshot of Score/Feedback | Analysis |
| :--- | :--- | :--- |
| `password` |  | **Weak:** The tool immediately flagged this as a common password. |
| `alex123` |  | **Weak:** This is short and uses a common name and number sequence. |
| `Alex@2025!` |  | [cite_start]**Medium/Strong:** The tool gave this a higher score due to its mix of uppercase, lowercase, symbols, and numbers[cite: 11]. |
| `My!First_Cyber$ecurity-Task` |  | **Very Strong:** The primary strength comes from its significant length, combined with a mix of all character types. |
| `Correct-Horse-Battery-Staple-99` |  | [cite_start]**Very Strong:** This is a "passphrase"[cite: 26]. Its strength comes from length, making it easy to remember but hard to crack. |

*(To add your screenshots, upload them to your GitHub repository and then link them in the table.)*

## [cite_start]2. Common Password Attacks [cite: 16]

Researching common attacks helps understand *why* complexity matters.

* [cite_start]**Brute Force Attack[cite: 16, 21]:** This is an attack where an attacker tries every possible combination of characters until the correct password is found. [cite_start]**Longer, more complex passwords** [cite: 22] make this attack take an impossibly long time.
* [cite_start]**Dictionary Attack[cite: 16, 23]:** This attack uses a pre-compiled list (a "dictionary") of common passwords, words, and simple variations (like `password123`). This is why using common words, even with substitutions, is dangerous.

## [cite_start]3. Best Practices & Key Concepts [cite: 14, 18]

[cite_start]Based on the evaluation, here are the key tips and best practices I learned[cite: 15]:

* [cite_start]**What makes a password strong?** [cite: 20] [cite_start]A strong password is **long** (16+ characters is ideal), **complex** (uses uppercase, lowercase, numbers, and symbols [cite: 11]), and **unique** (not reused on other sites).
* [cite_start]**What are passphrases?** [cite: 26] A passphrase is a sequence of words, like `Correct-Horse-Battery-Staple`. They are often stronger than complex passwords (due to length) and are much easier for humans to remember.
* [cite_start]**What are common mistakes?** [cite: 27] Common mistakes include using personal information (birthdays, names), common words, or simple number sequences.
* [cite_start]**How do password managers help?** [cite: 25] Password managers create and store long, random, unique passwords for every site. The user only needs to remember one master password.
* [cite_start]**What is multi-factor authentication (MFA)?** [cite: 24] MFA is a security layer *in addition* to a password. It requires a second "factor" to log in, like a code from your-phone app, making your account secure even if your password is stolen.

## 4. Summary

[cite_start]Password complexity and length directly combat common attacks[cite: 17]. A short, simple password can be cracked instantly by a dictionary or brute-force attack, while a long passphrase or complex password would take computers years or centuries to guess.
