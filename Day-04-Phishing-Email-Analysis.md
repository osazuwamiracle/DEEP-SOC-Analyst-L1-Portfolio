# Day 04 - Phishing Email Analysis Lab

**Name:** Nicholas Osazuwa Okunwe

**Role:** SOC Analyst L1

**Focus:** Phishing Investigation

## Objective
Learn how to analyse a reported phishing email and decide whether to close or escalate it.

## What is Phishing?
Phishing is a fake email or message that tricks a user to click a bad link, open a bad attachment, or give their password.

## Signs of a Phishing Email
- Sender email does not match the real company
- Urgent language like "Act now" or "Account will be closed"
- Unexpected attachment or link
- Poor spelling and grammar
- Request for password or payment

## What an L1 Analyst Checks
1. Sender address and reply-to address
2. Email headers, including SPF, DKIM, and DMARC results
3. Links in the email, without clicking them
4. Attachment name, type, and file hash
5. Whether other users received the same email
6. Whether the user clicked the link or opened the attachment

## Practice Scenario: Fake Password Reset Email
A user reported an email with the subject "Urgent: Your password expires today."

- Sender: it-support@micros0ft-login.example
- Link: A shortened URL leading to a fake login page
- Attachment: None
- User action: Reported the email, did not click

### Investigation
- Confirmed the sender domain was not the real company domain
- Checked the email headers and authentication results
- Searched for the same sender across other mailboxes
- Confirmed the reporting user did not enter any credentials

### Decision
Confirmed phishing. No account compromise from this user, but the email must be removed from other mailboxes.

### Recommended Actions
- Block the sender domain
- Search and purge the email from all mailboxes
- Block the phishing URL
- Remind users to report suspicious emails

## Key Lesson
Do not click first and investigate later. Check the sender, headers, links, and user action, then document the evidence.
