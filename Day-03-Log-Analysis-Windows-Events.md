# Day 03 - Log Analysis: Windows Event Logs

**Name:** Nicholas Osazuwa Okunwe

**Role:** SOC Analyst L1

**Focus:** Windows Log Investigation

## Objective
Learn to read Windows Event Logs and build a timeline of user and attacker activity.

## Why Logs Matter
Logs are the evidence. Every login, failure, new account, and program start can leave a record. An analyst who can read logs can prove what happened instead of guessing.

## Key Windows Event IDs
- **4624:** Successful login
- **4625:** Failed login
- **4634:** Logoff
- **4648:** Login with explicit credentials, often used to move to another system
- **4672:** Special privileges assigned, admin-level login
- **4720:** New user account created
- **4732:** User added to a security group, for example Administrators
- **4740:** Account locked out
- **4688:** New process created, shows what program ran
- **1102:** Audit log cleared, a red flag for covering tracks

## Windows Logon Types
- **Type 2:** Interactive, user at the keyboard
- **Type 3:** Network, connecting over the network
- **Type 10:** RemoteInteractive, RDP remote desktop

## Fields to Check in Every Event
- Time of the event
- Account name and domain
- Source IP address and workstation name
- Logon type
- Success or failure reason

## Practice Scenario: Suspicious Admin Activity
Logs from one server show this timeline:

- **01:12:** Event 4625, three failed logins for administrator from an unknown workstation
- **01:14:** Event 4624, successful Type 10 RDP login for administrator
- **01:15:** Event 4672, special privileges assigned
- **01:18:** Event 4720, new account `support_backup` created
- **01:19:** Event 4732, `support_backup` added to Administrators group
- **01:26:** Event 1102, audit log cleared

### Investigation
- Login happened outside working hours over RDP
- Failures followed by success suggests password guessing worked
- Creating a new admin account is a persistence technique, a backup way back in
- Clearing logs at the end is evidence tampering

### Decision
Confirmed compromise pattern. Escalate to L2 as High severity immediately.

### Recommended Actions
- Disable the new `support_backup` account
- Force administrator password reset
- Isolate the server if L2 approves
- Preserve remaining logs and check other servers for the same account name

## Key Lesson
One event is a clue, a timeline is a story. 4625 plus 4624 plus 4720 plus 1102 tells you an attacker got in, made a backdoor account, and tried to hide it.
