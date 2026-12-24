# Day 03 - Log Analysis and Windows Event Logs Lab

**Name:** Nicholas Osazuwa Okunwe
**Role:** SOC Analyst L1
**Focus:** Log Analysis

## Objective
Learn how to read Windows Event Logs and identify suspicious login activity.

## What is a Log?
A log is a record of activity on a system, network, or application. SOC analysts use logs to detect attacks and investigate incidents.

## Common Log Sources
- Windows Event Logs
- Firewall logs
- Antivirus / EDR logs
- Email gateway logs
- Web server logs

## Important Windows Event IDs
- **4624:** Successful login
- **4625:** Failed login
- **4634:** Logoff
- **4648:** Login with explicit credentials
- **4672:** Special privileges assigned to new logon
- **4720:** User account created
- **4726:** User account deleted
- **4740:** User account locked out

## Practice Scenario: Suspicious Login Activity
I reviewed sample Windows Security logs for one employee account:

- 09:01 to 09:04 - Eight Event ID 4625 failed logins
- 09:05 - Event ID 4740 account lockout
- 09:12 - Event ID 4624 successful login from an unusual location
- 09:13 - Event ID 4672 special privileges assigned

### Investigation
- Checked the username, source IP, and login times
- Compared the login location with the user's normal location
- Searched for other failed logins from the same source IP
- Checked whether a new account was created with Event ID 4720

### Decision
Escalate to L2. Repeated failures, a lockout, then a successful login from an unusual location may indicate brute force and account compromise.

### Recommended Actions
- Force a password reset
- Revoke active sessions
- Block the suspicious source IP
- Monitor the account for further activity

## Key Lesson
One log alone may mean nothing. The pattern, timing, user, and source IP together tell the story.
