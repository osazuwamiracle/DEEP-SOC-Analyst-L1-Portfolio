# Day 06 - Phishing Email Investigation

**Name:** Nicholas Osazuwa Okunwe
**Role:** SOC Analyst L1
**Focus:** Phishing Investigation

## What is Phishing?
Phishing is a fake email or message that tricks a user to click a bad link, open a bad attachment, or give their password.

## Signs of Phishing
- Sender email is strange or misspelled
- Urgent message like "Your account will be locked today"
- Bad grammar and spelling
- Link does not match the real website
- Unexpected attachment like invoice.zip
- Asking for password or bank details

## What I Check as L1
1. Sender name and sender email address
2. Subject and time received
3. Links in the email, do not click them
4. Attachment name and type
5. Email headers: SPF, DKIM, and DMARC result
6. Check link, domain, and file hash on VirusTotal

## SPF, DKIM, DMARC
- SPF: checks if sender server is allowed to send for that domain
- DKIM: checks if email was changed after sending
- DMARC: tells what to do if SPF or DKIM fails
- Fail result is a strong phishing sign

## Example
User reports an email from support@paypa1.com saying "Verify your account now". The domain has number 1 instead of letter l. The link goes to a fake login page. This is phishing.

## L1 Action
1. Tell user do not click and do not reply
2. Ask if they clicked or entered password
3. Save sender, subject, link, and attachment details
4. Check domain and link on VirusTotal
5. Search if other users received the same email
6. If user entered password, escalate fast for password reset
7. Document everything in the ticket

## Key Lesson
Check the sender domain letter by letter. Attackers hide one wrong letter to trick you.
