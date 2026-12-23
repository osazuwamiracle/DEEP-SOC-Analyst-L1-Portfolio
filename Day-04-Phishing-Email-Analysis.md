# Day 04 - Phishing Email Analysis

**Name:** Nicholas Osazuwa Okunwe
**Role:** SOC Analyst L1
**Focus:** Phishing Investigation

## What is Phishing?
Phishing is a fake email or message that tricks a user to click a bad link, open a bad attachment, or give their password.

## Signs of a Phishing Email
- Sender email does not match the real company
- Urgent language like "Act now" or "Account will be closed"
- Bad grammar and spelling
- Link address is different from the text shown
- Unexpected attachment
- Asking for password or bank details

## What I Check as L1
1. Sender name and sender email address
2. Reply-To address
3. Subject line
4. Links in the email, without clicking them
5. Attachment name and file type
6. Email headers if available
7. Did the user click or enter password?

## Tools for Checking
- VirusTotal for links and files
- URLScan for suspicious links
- Email header analyzer

## Example
Email from "support@micros0ft-login.com" asking user to verify password urgently. Sender domain is fake, link is suspicious. This is phishing. Report, block sender, and escalate to L2.

## L1 Action
1. Do not click links or open attachments
2. Report the email to SOC
3. Check if other users received it
4. If user clicked, escalate immediately
5. Document everything in the ticket

## Key Lesson
Check the sender, link, and urgency first. One phishing click can lead to account takeover.
