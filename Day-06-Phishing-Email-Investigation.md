# Day 06 - Phishing Email Investigation

**Name:** Nicholas Osazuwa Okunwe

**Role:** SOC Analyst L1

**Focus:** Email Header and URL Analysis

## Objective
Practise a full phishing investigation using email headers, authentication results, and scope searching.

## Email Authentication Checks
- **SPF:** Checks if the sending server is allowed to send for that domain
- **DKIM:** Checks if the email was signed and not changed
- **DMARC:** Tells what to do when SPF or DKIM fails

A fail result does not always mean phishing, but fail plus a strange sender is a strong warning.

## Header Fields to Check
- **From:** The sender the user sees, easy to fake
- **Reply-To:** Where replies really go
- **Return-Path:** Where bounce messages go
- **Received:** The path the email travelled
- **Authentication-Results:** SPF, DKIM, and DMARC results

## URL Analysis Without Clicking
1. Copy the link address, do not open it
2. Check the real domain in the link
3. Look for misspellings and strange subdomains
4. Check the URL reputation with a safe lookup tool
5. Record the full URL as evidence

## Practice Scenario: Fake HR Document
A user reported an email: "HR: Updated Salary Document" with a link to view the file.

- From: hr@company-payroll.example
- Reply-To: hr.documents@free-mail.example
- SPF: Fail
- DKIM: Fail
- DMARC: Fail
- Link domain: company-login.example
- User action: Clicked the link but closed the page without typing anything

### Investigation
- Sender domain did not match the real company domain
- Reply-To pointed to a free email service
- All authentication checks failed
- Searched mail logs and found 14 other users received the same email
- Checked the reporting user's sign-in history, no new successful login found

### Decision
Confirmed phishing with user interaction. Escalate to L2 because the link was clicked.

### Escalation Ticket Example
**Title:** Phishing email clicked, fake HR salary document

**Severity:** Medium

**Evidence:** Sender hr@company-payroll.example, SPF/DKIM/DMARC fail, link domain company-login.example, 14 additional recipients

**User impact:** One user clicked, no credentials entered, no suspicious sign-in seen

**Action requested:** Purge email from all mailboxes, block sender and URL, review clicked user's account

## Key Lesson
Day 04 was spotting phishing. Day 06 is proving it with headers and writing a ticket L2 can act on immediately.
