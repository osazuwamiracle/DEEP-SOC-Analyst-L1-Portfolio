# Day 07 - Brute Force and Failed Logins

**Name:** Nicholas Osazuwa Okunwe

**Role:** SOC Analyst L1

**Focus:** Login Attack Investigation

## Objective
Learn how to investigate repeated failed logins and decide if an account is under attack.

## What is Brute Force?
Brute force is when an attacker tries many passwords again and again until one works.

## Types of Password Attacks
- **Brute Force:** Tries many passwords on one account
- **Password Spraying:** Tries one common password on many accounts
- **Credential Stuffing:** Tries leaked username and password pairs from other breaches

## Useful Windows Event IDs
- **4625:** Failed login
- **4624:** Successful login
- **4740:** Account locked out

## What an L1 Analyst Checks
1. Which account is being targeted?
2. How many failed logins, and in what time period?
3. Source IP address and location, is it expected?
4. Did any login succeed after the failures?
5. Are other accounts being targeted from the same IP?
6. Is MFA enabled on the account?

## Practice Scenario: 87 Failed Logins in 10 Minutes
SIEM alert: 87 failed logins (Event ID 4625) for one user account in 10 minutes, followed by 1 successful login (Event ID 4624).

- Source IP: Foreign country, never seen for this user before
- Time: 2:14 AM, outside working hours
- Account status: Not locked out
- MFA: Enabled, but no MFA approval was recorded for the successful login

### Investigation
- Confirmed the failures and success came from the same foreign IP
- Checked the user's normal login locations, all local
- Searched the same IP against other accounts, 3 more accounts targeted
- This pattern matches password spraying followed by a possible success

### Decision
Possible account compromise. Escalate to L2 immediately, do not close as false positive.

### Recommended Actions
- Force password reset for the affected account
- Revoke active sessions
- Block the source IP
- Check the other 3 targeted accounts
- Review what the account accessed after the successful login

## False Positive Example
A user changed their password but their phone still tries the old password. Failures come from the user's own device and location, with no foreign IP. Document and close after confirming with the user.

## Key Lesson
Failed logins alone are noise. Failed logins plus a success from a strange place is an incident.
