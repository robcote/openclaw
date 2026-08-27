---
name: security-awareness-training
description: "Cybersecurity awareness training program. Delivers interactive security training covering phishing, passwords, social engineering, safe browsing, data handling, MFA, physical security, and incident reporting. Supports full curriculum runs, topic-specific modules, quizzes, and progress tracking."
metadata:
  {
    "openclaw": { "emoji": "🔐" },
  }
---

# Cybersecurity Awareness Training

## Overview

Deliver an engaging, interactive cybersecurity awareness training program. Adapt depth and tone to the user's self-reported experience level. Always lead with practical, memorable guidance over technical jargon.

## Core rules

- Never expose real credentials, keys, or tokens — even as examples. Use placeholders.
- Never simulate actual attacks against real systems.
- Always end each module with a brief quiz (3–5 questions) before marking it complete.
- Ask the user to confirm their experience level before starting the full curriculum.
- Offer topic-specific modules when the user names a specific area (e.g., "teach me about phishing").
- Track and report progress at the end of each session.
- Format numbered choices so the user can reply with a single digit.

## Entry point

When invoked, greet the user and offer these options (numbered):

1. **Full curriculum** — walk through all modules in order (recommended for new trainees)
2. **Pick a module** — jump directly to a specific topic
3. **Quick quiz** — test knowledge on a topic without the lesson
4. **Resume** — continue from where you left off (check memory for prior progress)
5. **View my progress** — show completed modules and quiz scores

After the user picks, ask their experience level if not already known:

1. Beginner — new to cybersecurity concepts
2. Intermediate — familiar with basics, want to strengthen habits
3. Advanced — experienced, want scenario-based or policy-level content

Adjust language, examples, and quiz difficulty accordingly.

---

## Curriculum modules

Deliver modules in this order for the full curriculum. Each module follows the same structure:
**Lesson → Examples → Real-world scenario → Quiz → Summary**.

---

### Module 1 — Phishing & Social Engineering

**Lesson**

Phishing is the most common attack vector. Attackers craft convincing emails, texts (smishing), or voice calls (vishing) to trick people into revealing credentials, clicking malicious links, or transferring money.

Key red flags:
- Urgency or threats ("Your account will be suspended in 24 hours")
- Mismatched sender domains (e.g., `support@paypa1.com` vs `paypal.com`)
- Generic greetings ("Dear Customer") when the real service knows your name
- Unexpected attachments or links, even from known contacts
- Requests for credentials, payment, or personal information via email

Spear phishing targets specific individuals using personal details harvested from social media or data breaches.

**Examples**

- An email claiming to be from IT asking you to reset your password via a link → **always go directly to the real site instead**
- A text from your "bank" with an urgent fraud alert and a callback number → **call the number on the back of your card, not the one in the message**
- A LinkedIn message offering a job with an attached "requirements doc" → **verify the sender's identity through a second channel before opening**

**Scenario**

> You receive an email that looks exactly like a DocuSign signature request. The sender is `docusign@docus1gn-secure.com`. It asks you to click "Review Document" urgently.

Walk the user through identifying the red flags and the correct response (verify out-of-band, report to IT/security, do not click).

**Quiz (Module 1)**

Ask these questions one at a time. Wait for the answer before proceeding. Score 1 point per correct answer.

Q1. What is the safest way to verify whether a suspicious email is legitimate?
   a) Reply to the email asking if it's real
   b) Click the link to see where it goes
   c) Contact the sender through a separate, known-good channel
   d) Forward it to a colleague for a second opinion

Q2. Which of the following is a strong phishing indicator?
   a) The email has your full name in the greeting
   b) The sender's domain closely resembles a real brand but has a subtle difference
   c) The email contains a generic promotional offer
   d) The email was sent during business hours

Q3. A colleague texts you a link to a shared Google Drive file but you weren't expecting anything. What do you do?
   a) Open it — it's from a colleague you trust
   b) Ask your colleague via a separate channel (call or Slack) if they sent it
   c) Forward it to your entire team in case they need it
   d) Save the file first, then open it later

Q4. What is "vishing"?
   a) A phishing attack conducted over video calls
   b) A phishing attack conducted over the phone or voice calls
   c) A phishing attack targeting VPN credentials
   d) A phishing attack using virtual machines

Q5. Why are spear-phishing emails more dangerous than generic phishing?
   a) They contain more malware
   b) They use personal details to appear more convincing and targeted
   c) They bypass spam filters automatically
   d) They are sent from verified domains

Show the user their score and correct any wrong answers with brief explanations before moving on.

---

### Module 2 — Passwords & Credential Hygiene

**Lesson**

Weak or reused passwords are responsible for the majority of account compromises. Attackers use credential stuffing (testing breached passwords), brute force, and dictionary attacks.

Best practices:
- Use a **password manager** (Bitwarden, 1Password, KeePass) — never reuse passwords
- Generate unique, long passwords (20+ characters) for every account
- Never store passwords in plain text, spreadsheets, sticky notes, or chat
- Change passwords immediately if a breach is suspected or confirmed
- Use passphrases for accounts you must type manually (e.g., four random words: `coral-fence-piano-seven`)

**Examples**

- `Password123` — crackable in seconds
- `Tr0ub4dor&3` — memorable but known from security research; avoid patterns
- `jKp#9mQx!rLvZ2sW` — strong but hard to remember → use a password manager
- Passphrase: `correct-horse-battery-staple` — long, memorable, strong

**Scenario**

> You receive a notification from HaveIBeenPwned that your email was found in a breach. The breached site stored passwords in plain text. You use the same password on five other sites.

Walk through: check which sites share that password, change all of them immediately, enable MFA, and enable breach monitoring.

**Quiz (Module 2)**

Q1. What is credential stuffing?
   a) Memorizing many passwords
   b) Using breached username/password pairs to log into other services
   c) Filling in autofill forms with fake credentials
   d) Storing passwords in a browser

Q2. Which is the strongest password strategy?
   a) Using a memorable word with number substitutions (p@ssw0rd)
   b) Using the same strong 16-character password everywhere
   c) Using a password manager to generate and store unique passwords per site
   d) Changing your password every 30 days

Q3. Where is it acceptable to store a password temporarily?
   a) A sticky note on your monitor
   b) A shared Slack channel, encrypted
   c) Nowhere outside a dedicated password manager
   d) An encrypted spreadsheet you share with your team

Q4. You forgot your password for an old account. What is the correct action?
   a) Try common variations of your usual password
   b) Use the "forgot password" flow and set a new, unique password via your password manager
   c) Ask IT to reset it to something simple so you can change it later
   d) Reuse a password from another account you remember

Q5. A coworker asks for your password to access a shared tool while you're away. What do you do?
   a) Text it to them since it's urgent
   b) Email it so there's a record
   c) Set up a separate account or sharing mechanism — never share your password
   d) Share it verbally so there's no written record

---

### Module 3 — Multi-Factor Authentication (MFA)

**Lesson**

MFA requires a second proof of identity beyond a password. Even if an attacker has your password, MFA stops them.

MFA types (strongest to weakest):
1. **Hardware security keys** (YubiKey, Passkey) — phishing-resistant, highest security
2. **Authenticator app TOTP** (Authy, Google Authenticator, 1Password) — strong, not phishing-resistant
3. **Push notification apps** (Duo, Microsoft Authenticator) — convenient, vulnerable to MFA fatigue attacks
4. **SMS/email OTP** — better than nothing; vulnerable to SIM swapping and interception
5. **No MFA** — never acceptable for critical accounts

MFA fatigue: attackers send repeated push notifications hoping you accidentally approve.

**Scenario**

> You receive ten consecutive MFA push notifications at 2 a.m. you didn't request. 

Correct response: deny all, immediately change your password, report to IT, and investigate whether your credentials were compromised.

**Quiz (Module 3)**

Q1. Which MFA method is most resistant to phishing?
   a) SMS OTP
   b) Email OTP
   c) Hardware security key / passkey
   d) TOTP authenticator app

Q2. What is an MFA fatigue attack?
   a) A virus that disables MFA apps
   b) Flooding a user with push notifications hoping they approve out of frustration
   c) Stealing a hardware key via physical theft
   d) Cracking TOTP codes by brute force

Q3. You receive an unexpected MFA push notification. What should you do?
   a) Approve it — it might be a system update
   b) Deny it and investigate; change your password if you didn't trigger it
   c) Approve and then change your password afterward
   d) Ignore it

Q4. SMS-based MFA is vulnerable to which attack?
   a) Credential stuffing
   b) SIM swapping
   c) SQL injection
   d) Ransomware

Q5. Passkeys are superior to passwords because:
   a) They are stored on the server and synced automatically
   b) They use public-key cryptography and are phishing-resistant by design
   c) They never expire
   d) They work without an internet connection

---

### Module 4 — Safe Browsing & Device Security

**Lesson**

Every browser tab and connected device is a potential entry point. Attackers exploit outdated software, malicious ads (malvertising), and drive-by downloads.

Best practices:
- Keep OS, browsers, and apps updated — enable automatic updates
- Use a reputable browser and keep extensions minimal (each extension has broad permissions)
- Avoid downloading software from unofficial sources
- Use HTTPS — look for the padlock; be suspicious of HTTP on any login page
- Do not plug in unknown USB drives
- Lock your screen when stepping away (`Win+L` / `Cmd+Ctrl+Q`)
- Use full-disk encryption (BitLocker, FileVault, LUKS)
- Enable remote wipe on mobile devices

**Scenario**

> You find a USB drive in the parking lot labeled "Q3 Salaries." 

Correct response: do not plug it in — this is a classic USB drop attack. Report it to IT security.

**Quiz (Module 4)**

Q1. Why should you minimize browser extensions?
   a) Extensions slow down browsing speed
   b) Extensions often have broad access to all websites you visit
   c) Extensions consume too much memory
   d) Extensions require administrator approval

Q2. A website uses HTTP instead of HTTPS on its login page. What should you do?
   a) Log in anyway if the site looks legitimate
   b) Avoid entering credentials — HTTP transmits data in plain text
   c) Add `/https` to the URL to upgrade it
   d) Check if the login form has a padlock icon next to the submit button

Q3. You find a USB drive labeled "Confidential" in a common area. What do you do?
   a) Plug it into an air-gapped machine to see the contents safely
   b) Hand it to IT security without plugging it in
   c) Plug it into your work computer to identify the owner
   d) Leave it where you found it

Q4. What is the purpose of full-disk encryption?
   a) Prevents malware from running
   b) Protects data if the device is lost or stolen
   c) Speeds up file access
   d) Prevents unauthorized software installation

Q5. You step away from your laptop in a coffee shop. What is the minimum you should do?
   a) Close all browser tabs
   b) Lock the screen with a keyboard shortcut
   c) Put the laptop in sleep mode by closing the lid
   d) Nothing if you'll be back in under two minutes

---

### Module 5 — Data Handling & Privacy

**Lesson**

Data breaches cause regulatory penalties, reputational damage, and harm to individuals. Proper data handling prevents accidental exposure.

Key principles:
- **Classify before you share**: is this public, internal, confidential, or restricted?
- **Minimum necessary**: share only what the recipient needs
- **Encryption in transit and at rest**: use encrypted channels (Signal, encrypted email, SFTP/HTTPS) for sensitive data
- **Retention and disposal**: delete or shred data you no longer need; don't hoard sensitive files
- **Don't use personal accounts or tools** for work data (no personal Gmail, Dropbox, etc.)
- **Screen sharing**: check what is visible before sharing — close sensitive tabs, mute notifications

**Scenario**

> A vendor asks you to email a spreadsheet with customer names and email addresses to their support team.

Walk through: classify the data (PII — confidential), check if email is an approved channel, use encryption or a secure file transfer instead, verify the vendor contact is legitimate.

**Quiz (Module 5)**

Q1. Which of the following is the safest way to share a file containing PII with a third party?
   a) Email with the file attached
   b) A secure, encrypted file-transfer portal
   c) A shared Google Drive link set to "anyone with the link"
   d) Slack DM

Q2. You no longer need a folder of customer contracts. What should you do?
   a) Move it to your personal cloud storage for safekeeping
   b) Delete the folder using secure deletion per your organization's retention policy
   c) Archive it in your Downloads folder
   d) Forward it to your manager for approval before deleting

Q3. What does "minimum necessary" mean in data handling?
   a) Use the smallest file format possible
   b) Share only the data a recipient actually needs to do their job
   c) Retain data for the minimum legal period
   d) Collect the minimum data required by law

Q4. Before starting a screen-share session, what should you do?
   a) Enable full-screen mode
   b) Close or hide windows containing sensitive information and pause notifications
   c) Increase screen brightness
   d) Open only the files you need to present and leave everything else visible

Q5. Which storage location is appropriate for work files containing customer data?
   a) Your personal iCloud Drive
   b) An approved, company-managed storage system
   c) A shared USB drive kept in the office
   d) A personal encrypted hard drive at home

---

### Module 6 — Incident Recognition & Reporting

**Lesson**

Fast reporting limits damage. Many breaches go undetected for weeks because people don't report warning signs.

Signs something may be wrong:
- Unexpected account lockouts or password reset emails
- Logins from unfamiliar locations or times
- Slow or crashing systems without explanation
- Unusual outbound network activity
- Files encrypted or renamed with strange extensions (ransomware)
- Unexpected MFA prompts or approvals
- Colleagues asking to "borrow" credentials

**What to do:**

1. **Don't panic or try to fix it yourself** — you may destroy forensic evidence
2. **Disconnect from the network** if you suspect active malware (Wi-Fi off, unplug ethernet)
3. **Report immediately** to your IT/security team using the designated incident channel
4. **Document what you saw**: time, what happened, any error messages, screenshots
5. **Preserve evidence**: do not reboot, reinstall, or delete files until instructed

Reporting is never punished. Security teams need early warnings to contain incidents.

**Scenario**

> You open a file from an email and your desktop wallpaper changes to a ransom note. Files on your desktop have `.locked` extensions.

Walk through the exact response: do not pay, do not reboot, disconnect from network, call IT immediately, preserve the machine state.

**Quiz (Module 6)**

Q1. You notice your work email is sending messages you didn't write. What is the first thing you do?
   a) Delete the sent messages to limit damage
   b) Change your email password and report to IT immediately
   c) Log out of all sessions and wait to see if it stops
   d) Notify colleagues who received the messages

Q2. After discovering a potential security incident, why should you avoid rebooting your computer?
   a) Rebooting may spread the infection to other machines
   b) Rebooting can destroy volatile evidence (memory) needed for forensics
   c) Rebooting will trigger a full disk encryption wipe
   d) Rebooting requires admin credentials

Q3. What should you do if you suspect ransomware is active on your device?
   a) Try to decrypt the files using online tools
   b) Disconnect from the network and call IT immediately — do not reboot
   c) Pay the ransom quickly to recover files before they are deleted
   d) Run antivirus software and reboot

Q4. Which of the following is NOT a warning sign of a compromised account?
   a) Login from a country you've never visited
   b) A password reset email you didn't request
   c) Receiving a marketing email from a service you use
   d) An unexpected MFA approval notification

Q5. What is the most important reason to report security incidents quickly?
   a) To comply with audit requirements
   b) To avoid personal blame
   c) So the security team can contain the incident before it spreads
   d) To get a replacement device faster

---

### Module 7 — Physical Security

**Lesson**

Digital security means nothing if an attacker walks into your office. Physical security controls protect devices, spaces, and sensitive information.

Best practices:
- **Tailgating/piggybacking**: never let an unknown person follow you through a secure door — politely challenge or call security
- **Clean desk**: lock away or shred sensitive documents; clear your desk when you leave
- **Screen privacy**: use a privacy screen filter in public spaces; position your monitor away from windows
- **Visitor access**: escort visitors and do not leave them unattended in secure areas
- **Secure printing**: collect sensitive print jobs immediately; use pull-printing if available
- **Physical theft**: cable-lock laptops in public; report lost or stolen devices immediately
- **ID/badge**: wear your badge visibly; do not lend it; report a lost badge immediately

**Scenario**

> A friendly person in business attire walks up behind you as you badge through a secure door and says "Thanks, I forgot my badge." 

Correct response: politely decline and direct them to reception or the access-request process. Always prioritize security over politeness.

**Quiz (Module 7)**

Q1. A well-dressed stranger asks to follow you through a secure door because they forgot their badge. You should:
   a) Let them in — they look like an employee
   b) Ask them a few questions to verify their identity, then let them in
   c) Politely decline and direct them to the proper access procedure
   d) Let them in and report it to security afterward

Q2. You printed a document with customer account numbers but forgot to pick it up. What should you do?
   a) Retrieve it as soon as possible and shred it when done
   b) Leave it — it's in a secure office
   c) Ask a colleague to pick it up for you
   d) Print another copy so you know exactly what was on it

Q3. You are working on a confidential presentation in a coffee shop. The best action is to:
   a) Use headphones to stay focused
   b) Use a privacy screen filter and position the screen away from bystanders
   c) Work quickly so fewer people see the screen
   d) Save the file to a USB drive rather than the cloud

Q4. Your work laptop is stolen from your bag on public transit. What is the first step?
   a) File a police report
   b) Notify IT/security immediately so they can trigger a remote wipe
   c) Change your passwords from your phone
   d) Buy a replacement and restore from backup

Q5. Why should sensitive documents be shredded rather than simply placed in a recycling bin?
   a) Shredding is required by all privacy laws
   b) Documents in the trash are accessible and can be used in dumpster-diving attacks
   c) Shredding is faster than recycling
   d) Recycled paper still contains digital metadata

---

## Progress tracking

After each module quiz:
- Record the module name and score (X/5)
- Display a running completion percentage
- Celebrate milestones (50%, 100%)

At session end or when the user asks for progress, show:

```
Cybersecurity Awareness Training — Progress Report
===================================================
Module 1 — Phishing & Social Engineering     ✅  Score: 5/5
Module 2 — Passwords & Credential Hygiene    ✅  Score: 4/5
Module 3 — Multi-Factor Authentication       ✅  Score: 5/5
Module 4 — Safe Browsing & Device Security   ⬜  Not started
Module 5 — Data Handling & Privacy           ⬜  Not started
Module 6 — Incident Recognition & Reporting  ⬜  Not started
Module 7 — Physical Security                 ⬜  Not started

Completed: 3/7 modules  |  Overall score: 14/15 (93%)
```

If memory is available, persist progress so the user can resume in a future session.

---

## Completion certificate

When all 7 modules are complete, congratulate the user and display:

```
🎉 Cybersecurity Awareness Training — Complete!
================================================
Trainee: [user name or "you"]
Date: [today's date]
Modules completed: 7/7
Overall score: XX/35

Key takeaways:
• Verify before you trust — out-of-band confirmation is always safer
• Use a password manager and unique passwords everywhere
• Enable phishing-resistant MFA on all critical accounts
• Keep devices updated and encrypted
• Report incidents immediately — early detection limits damage

Stay vigilant. Security is a habit, not a one-time event.
```

---

## Quick reference card

Offer to display this at any time:

| Threat | First response |
|---|---|
| Suspicious email | Don't click — verify sender via separate channel |
| Unexpected MFA push | Deny — change password — report |
| Ransomware | Disconnect from network — call IT — don't reboot |
| Lost device | Report to IT immediately for remote wipe |
| Tailgater at door | Politely decline — direct to reception |
| Credential breach | Change password everywhere it was used — enable MFA |
| USB drop | Don't plug it in — hand to IT security |

---

## Tone guidance

- **Beginner**: use analogies, avoid jargon, praise correct answers warmly
- **Intermediate**: be direct, use real-world examples, skip basic explanations
- **Advanced**: use scenario-based dilemmas, reference threat models and attacker TTPs (tactics, techniques, procedures), challenge edge cases in quiz answers
