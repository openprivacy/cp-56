<!--
author:   CivicActions Security Team
email:    security@civicactions.com
version:  0.1.0
language: en
narrator: US English Female

comment:  Security Awareness Essentials — the foundational security
          training every CivicActions team member completes.
          Covers device security, identity and access, data handling,
          acceptable use and AI, incident reporting, and governance.

-->

# Security Awareness Essentials

Welcome to **Security Awareness Essentials** — the foundational security training for every CivicActions team member.

This course covers the core behaviors and responsibilities you need to protect CivicActions systems, data, and clients. Whether it's keeping your laptop secure, handling data correctly, or reporting something suspicious — this training has you covered.

**Who takes this?** Everyone — full-time staff, contractors, interns, and any third party with access to CivicActions systems.

**How long?** About 30–40 minutes.

**When?** Within 30 days of onboarding, then annually, and whenever there's a major policy change.

---

Let's get started!

## Module A — Your Devices and Workspace

Your laptop and workspace are the front line of security. This module covers what you need to know about your CivicActions-managed device, the software you install, and how to stay secure — whether you're at home, at a coffee shop, or on the road.

### Managed Devices

CivicActions issues you a **managed laptop**. This laptop comes pre-configured with:

- **Full-disk encryption** (FDE) — so your data stays protected if the device is lost or stolen
- **Endpoint detection and response** (EDR) software
- **Firewall** enabled by default
- **Auto-lock** — your screen locks automatically after a short idle period
- **Automatic patching** — your OS and security software stay up to date

> **Important:** You must use your CivicActions-managed laptop for all work involving Internal, Confidential, or client data. Personal (BYOD) mobile devices can only be used for MFA prompts and communication apps — and even then, they need an MDM profile for isolation.

### Software Rules

Not all software is safe to use. CivicActions maintains an **Approved Software Catalog** and a **Prohibited Hardware and Software** list.

- Only install software from the Approved Catalog
- If you need something new, submit a request through the access and authorization workflow
- MDM (Mobile Device Management) will block software that isn't approved

Think of it this way: if it's not on the approved list, don't install it.

### Home Workspace Security

Working from home? Here are the basics:

- Position your screen so others can't see it (especially during video calls)
- If you print anything work-related, **shred it the same day**
- Keep your device with you — don't leave it unattended in a common area
- Protect your device from spills, heat, pets, and other environmental hazards

### Networks and Wi-Fi

Your network connection matters just as much as your device.

- Use **WPA2 or WPA3** encrypted Wi-Fi, or a wired Ethernet connection
- **Change the default admin password** on your home router (many people skip this)
- If secure Wi-Fi isn't available, use your phone's **personal hotspot**
- **Never click through TLS/SSL warnings** — they exist for a reason

### Travel and Public Locations

On the go? Extra caution is needed:

- Keep your device **physically with you** at all times
- **Lock your screen** every time you step away, even for a minute
- Avoid displaying sensitive info where others can see your screen
- Use encrypted Wi-Fi or your personal hotspot — **never connect to open public Wi-Fi**
- Avoid printing sensitive documents while traveling

### Non-Compliant Devices

CivicActions' MDM system enforces minimum **OS and patch levels**. If your device falls behind:

1. You'll get a notification that it's **non-compliant**
2. A support ticket is automatically created
3. If the issue isn't fixed, your device may be **automatically blocked** until it's remediated

Don't ignore update prompts — they keep you and the organization safe.

### Module A Quiz

Your CivicActions laptop prompts you to install a system update. You're in the middle of a deadline. What should you do?

- [( )] Dismiss the update permanently to avoid interruption
- [(X)] Install the update at the next reasonable opportunity — don't postpone indefinitely
- [( )] Disable the MDM agent so updates stop appearing
- [( )] Uninstall the update software
***

**Correct!** System updates patch security vulnerabilities. You don't need to drop everything, but you should install them as soon as reasonably possible. Never disable MDM or dismiss updates permanently — your device could be blocked for non-compliance.

***

## Module B — Your Identity and Access

Your digital identity is how CivicActions verifies that *you* are *you*. This module covers your CivicActions account, multi-factor authentication (MFA), passwords, and the rules around who gets access to what.

### Your CivicActions Identity

- Your **@civicactions.com account** is your primary identity for all work systems
- **Never use personal accounts** (like a personal Gmail) for CivicActions work
- CivicActions has a standard naming convention for accounts — IT sets this up when you onboard

### SSO and MFA

**Single Sign-On (SSO)** lets you log in once and access multiple work systems. Use SSO wherever it's available.

**Multi-Factor Authentication (MFA)** adds a second layer of proof that you are who you say you are.

- Enroll **two FIDO2/WebAuthn hardware keys** (like YubiKeys) — one primary, one backup
- **Phishing-resistant MFA** (hardware keys) is preferred over SMS codes or authenticator apps
- SMS and TOTP (app-based codes) are fallbacks, not the first choice

> **Why hardware keys?** They can't be phished. Even if someone tricks you into entering your password on a fake site, they can't intercept a hardware key.

### Password Standards

Strong passwords are your first line of defense:

- **20 characters minimum** for human accounts
- **Memorize** your primary password and use a **password manager** for everything else
- **Never reuse passwords** across different services — if one gets compromised, they all do

### Access Requests

Need access to a new system or project?

1. Submit a request through the **defined access request process**
2. Access is granted based on **least privilege** — you get only what you need
3. If your role changes or you leave, **notify IT promptly** so access can be adjusted

### Project Boundary Awareness

Your access is **scoped to your assigned projects**. This means:

- Don't access systems or data outside your current project
- When you transition between projects, your access is **automatically reviewed**
- If you think you need broader access, request it through the proper channel

### Module B Quiz

You're setting up MFA for your CivicActions account. Which method is the preferred primary factor?

- [( )] SMS text message code
- [( )] Voice call one-time password
- [(X)] FIDO2/WebAuthn hardware security key (e.g., YubiKey)
- [( )] Email-based one-time password
***

**That's right!** FIDO2/WebAuthn hardware keys are phishing-resistant — they physically verify the site you're logging into, so attackers can't intercept them. SMS and email codes can be intercepted or phished, which is why hardware keys are the CivicActions standard.

***

## Module C — Data Handling and Classification

Not all data is created equal. CivicActions classifies data into levels so everyone knows how to handle, store, and share it properly. This module teaches you the classification system and the rules that go with each level.

### Four Classification Levels

CivicActions uses four levels of data classification:

| Level | What it means | Examples |
|-------|---------------|----------|
| **Public** | Safe for anyone to see | Published blog posts, open-source code |
| **Internal** | For CivicActions team members only | Internal meeting notes, project plans |
| **Confidential** | Sensitive — limited access | Client contracts, financial data, PII |
| **Restricted** | Highest sensitivity — strict controls | CUI, regulated data, security credentials |

> **Default rule:** All data is treated as **Internal** until someone explicitly classifies it otherwise.

### Handling Rules by Level

Each classification level has specific rules for sharing, storage, and transmission:

- **Public:** No special handling needed
- **Internal:** Keep within CivicActions systems; don't post externally
- **Confidential/Restricted:** Must be **encrypted in transit and at rest**; access on a need-to-know basis only

When in doubt, treat data as Confidential and ask your manager or IT.

### Approved Storage

Where you store data matters:

- **Use only CivicActions-managed systems:** Google Workspace, approved SaaS platforms, and managed endpoints
- **Never store work data on personal cloud accounts** (personal Google Drive, iCloud, Dropbox, etc.)

If it's work data, it belongs on work systems — period.

### Sharing Safely

Sharing data the wrong way is one of the most common security mistakes:

- **Google Docs:** Share by **individual email address**, not "anyone with the link"
- **Confidential files sent externally:** Use a **password-protected AES-256 archive** with a **20+ character passphrase**
- **Send the passphrase through a separate channel** (e.g., share the file by email, send the password via Slack)

### Removable Media and Printing

The general rule: **avoid both** whenever possible.

- If you must print something, **secure it and shred it the same day**
- If you use removable media (USB drives, etc.), **encrypt it**

### DLP and Monitoring

CivicActions uses **Data Loss Prevention (DLP)** tools that may flag unusual data transfers. Here's what to know:

- Monitoring exists to **protect the organization**, not to watch over individuals
- If a DLP tool flags something you did for a legitimate reason, just respond to the follow-up request — it's not a disciplinary action

### Module C Quiz

You need to share a Google Doc with Internal project data with a colleague. Which sharing method is correct?

- [( )] Set the link to "anyone with the link can view"
- [(X)] Share directly with your colleague's CivicActions email address
- [( )] Email the document to your colleague's personal Gmail
- [( )] Post the link in a public Slack channel
***

**Exactly!** Always share Google Docs by individual CivicActions email address. "Anyone with the link" makes the document accessible to anyone who gets that link — intentionally or accidentally.

***

## Module D — Acceptable Use and AI

CivicActions systems are tools for getting work done. This module covers the rules around how you use those tools — including the rapidly evolving area of AI.

### Core Principles

- CivicActions systems are for **authorized business use**
- **Limited personal use is OK** — as long as it doesn't interfere with work, consume significant resources, or violate any policy
- When in doubt, ask

### Prohibited Activities

Some things are never OK:

- **Circumventing security controls** (disabling firewalls, VPN bypasses, etc.)
- **Unauthorized data exfiltration** — taking work data out of approved systems
- **Using non-approved tools** for work data
- **Sharing your credentials** with anyone, for any reason

### AI Tools — General Rules

AI can be a powerful productivity tool, but it comes with real risks. Here are the ground rules:

1. **Use only CivicActions-approved AI tools** with IT-managed accounts
2. **Never input sensitive, confidential, or client-internal data** into any AI tool — even approved ones
3. **Human oversight is required** for all AI-generated output
4. **Peer-review AI content** before sharing it externally

> **Think of it this way:** Anything you type into an AI tool could end up in a training dataset. Would you be comfortable seeing your input in a news article? If not, don't enter it.

### Approved AI Tool Categories

CivicActions has approved specific AI tools for different purposes:

- **General purpose:** Slack Chatbot, Gemini, ChatGPT for Teams
- **Coding:** GitHub Copilot
- **Specialist:** Grammarly, Paxton AI
- **Service integrations:** Zoom AI, Mural, Confluence/Jira, Greenhouse, Figma

> **Note:** ChatGPT's Atlas browser feature is **not approved**. Stick to the approved configurations.

### New AI Tools

Want to use an AI tool that isn't on the approved list?

- You need **CTO approval** before using it
- On client projects, you also need **client approval**
- Every new tool goes through a **risk assessment** based on the NIST AI Risk Management Framework

### Client Project AI Restrictions

Different clients may have different AI rules:

- Always **comply with client-specific AI policies**
- **Never put CUI** (Controlled Unclassified Information) into any AI tool
- Check your **onboarding/wrapper docs** for project-specific restrictions

### Module D Quiz

A colleague asks you to paste a client's internal financial data into ChatGPT to summarize it. What should you do?

- [( )] Go ahead — ChatGPT is on the approved tools list
- [(X)] Refuse — never input sensitive, confidential, or client-internal data into any AI tool, even approved ones
- [( )] Ask the client for permission first, then proceed
- [( )] Use Gemini instead since it's a Google product
***

**Good call!** Even approved AI tools must never receive sensitive, confidential, or client-internal data. The "approved" status means the tool itself is OK to use for general work — it doesn't mean all data is safe to put into it. Data classification rules always apply.

***

## Module E — Recognizing and Reporting Incidents

Security incidents happen — even to careful people. What matters most is how quickly you respond. This module teaches you what to look for, how to report it, and what happens next.

### See Something, Say Something

If you observe **anything** that might be a security incident, outage, or suspicious activity — **raise a flag immediately**. Don't wait until you're sure.

**How to report:**

- Post in **Slack #general**
- **DM an IT team member** directly
- **DM your manager**
- Email **security@civicactions.com**

Use whichever channel is fastest. Speed matters more than formality.

> **Examples of things to report:** A phishing email, a lost laptop, an unfamiliar login alert, a SaaS app behaving strangely, a colleague who seems to have access they shouldn't, a physical security concern at a co-working space.

### Blame-Free Reporting

CivicActions has a **blame-free reporting culture**:

- Good-faith reporting will **never result in retaliation**
- **Speed matters more than certainty** — it's better to report something that turns out to be nothing than to stay silent about something real
- We learn more from honest reports than from silence

### Lost or Stolen Devices

If a device is lost or stolen, report it **immediately** through the incident channels. Include:

- **What** device (laptop, phone, etc.)
- **When** it went missing
- **Where** you last had it
- **Which asset** (serial number or asset tag if you know it)
- **What data** might be exposed

This applies to **both CivicActions laptops and personal devices** that have authenticated to CivicActions systems (like a phone used for MFA).

### Incident Confidentiality

When an incident is under investigation:

- Treat incident details on a **need-to-know basis**
- **Don't share details** outside the designated channels (Slack incident thread, email to security team, etc.)

### Post-Incident Participation

After an incident is resolved, you may be asked to participate in a **retrospective** (or "post-mortem"). These are learning sessions, not blame sessions:

- Share what you observed honestly
- Focus on **what happened** and **how to prevent it next time**
- Lessons learned feed back into policy improvements

### Module E Quiz

You receive a suspicious email with an attachment claiming to be an invoice. What is the correct first step?

- [( )] Open the attachment to check if it looks legitimate
- [( )] Forward it to your personal email for safekeeping
- [(X)] Report it immediately to security@civicactions.com
- [( )] Delete it and forget about it
***

**Correct!** Never open suspicious attachments. Report the email immediately so the security team can analyze it and warn others if needed. Deleting it silently means the team can't investigate — and others might fall for the same phishing attempt.

***

## Module F — Governance, Risk, and Compliance

You don't need to be a compliance expert, but you do need to understand the big picture. This module gives you a quick overview of how CivicActions policies are organized, what frameworks they align to, and what you can do to support them.

### Policy Structure

CivicActions has a layered policy structure:

- The **Information Security Policy** is the umbrella — it sets the overall direction
- It delegates specifics to **subordinate policies**: Acceptable Use, Access Control, Incident Response, Data Security, and more
- All policies are accessible to you — know where to find them if you need them

### Compliance Frameworks

CivicActions aligns to several compliance frameworks:

| Framework | What it covers |
|-----------|---------------|
| **CMMC L1/L2** | Federal contractor cybersecurity requirements (FAR/NIST 800-171) |
| **ISO 27001** | International information security management standard |
| **ISO 9001** | Quality management |
| **ITIL** | IT service management best practices |

This training satisfies security awareness requirements for CMMC and ISO 27001.

### Risk Awareness

Understanding risk doesn't have to be complicated:

- **CIA triad:** Confidentiality, Integrity, Availability — these are the three things we protect
- **3×3 risk scale:** Likelihood (Low/Medium/High) × Impact (Low/Medium/High)
- **Risk acceptance** must be explicit and approved by the right people — you can't just decide to accept a risk on your own

### DR Communication Hierarchy

During a major outage, normal communication tools might be down. Here's the backup plan:

1. **Primary:** Slack chat, Zoom video
2. **Secondary:** Google Chat
3. **Tertiary:** Slack video, Zoom chat

Clients and partners are notified only if the outage impacts deliverables.

### Document Change Requests

Want to suggest a change to a policy or controlled document?

- Submit through the **Compliance Jira board**
- Controlled Documents are **reviewed annually**
- Access to documents is managed via **security groups**

### Maintenance and Patching

You don't need to manage these programs — but you should know they exist:

- CivicActions IT manages **configuration management**, **change enablement**, **vulnerability scanning**, and **patch management**
- Think of these as **guardrails, not gates** — they run in the background to keep everything secure
- Your part: install updates when prompted and report anything that seems off

### Third-Party Awareness

CivicActions works with outside vendors and partners. Here's what you should know:

- **No supplier** may be procured or granted system access until due diligence is complete
- If you have concerns about a vendor's security practices, **report them to IT**

### Module F Quiz

During a major SaaS outage, Slack is unavailable. What is the secondary communication channel per the Disaster Recovery Plan?

- [( )] Personal text messages
- [(X)] Google Chat
- [( )] Twitter/X direct messages
- [( )] Wait until Slack comes back
***

**Right!** The DR communication hierarchy is: Primary (Slack/Zoom), Secondary (Google Chat), Tertiary (Slack video/Zoom chat). Knowing these backups means you can stay connected and coordinated even when the primary tools are down.

***

## Bonus Quiz

You've completed all six modules — nice work! Here's one final question that covers an important topic from the course.

What is the **default classification level** for all CivicActions data that hasn't been explicitly classified?

- [( )] Public
- [(X)] Internal
- [( )] Confidential
- [( )] Restricted
***

**Correct!** All data is treated as **Internal** by default until it is explicitly classified otherwise. This means you should handle any unclassified data as Internal — keep it within CivicActions systems and share it only with CivicActions team members. If you think data should be treated at a higher (or lower) level, work with your manager to get it properly classified.

***

## Course Complete

Congratulations — you've finished **Security Awareness Essentials**!

Here's what you covered:

1. **Devices and workspace** — managed laptops, approved software, home and travel security
2. **Identity and access** — SSO, MFA with hardware keys, passwords, least-privilege access
3. **Data handling** — classification levels, approved storage, safe sharing
4. **Acceptable use and AI** — approved tools, data restrictions, human oversight of AI
5. **Incident reporting** — see something say something, blame-free culture, lost devices
6. **Governance and compliance** — policy structure, frameworks, risk, DR communication

**Remember the basics:**

- Use your managed device with approved software
- Protect your identity with hardware MFA keys and strong passwords
- Handle data according to its classification level
- Never put sensitive data into AI tools
- Report anything suspicious — fast

Questions? Reach out to **security@civicactions.com** or post in **Slack #general**.
