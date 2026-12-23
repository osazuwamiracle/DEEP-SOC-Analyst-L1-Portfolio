# Day 07 - Brute Force and Failed Logins

**Name:** Nicholas Osazuwa Okunwe
**Role:** SOC Analyst L1
**Focus:** Login Attack Investigation

## What is Brute Force?
Brute force is when an attacker tries many passwords again and again until one works.

## Types of Password Attacks
- Brute Force: tries many passwords on one account
- Password Spraying: tries one common password on many accounts
- Credential Stuffing: uses leaked username and password from another website

## Signs in Logs
- Many failed logins in a short time
- Same IP address trying many users
- Failed logins at night or from another country
- Many fails, then one successful login
- Account lockout alerts

## Windows Event IDs
- 4625: Failed login
- 4624: Successful login
- 4740: Account locked out

## What I Check as L1
1. Username and computer or server name
2. Source IP address and country
3. How many failed logins and in what time
4. Was there a successful login after the fails?
5. Is this IP known or strange? Check VirusTotal and AbuseIPDB
6. Is the user on leave or working at that time?

## Example
50 failed logins for user john.smith in 5 minutes from an IP in another country, then 1 successful login. This is not a mistake. The account may be compromised.

## L1 Action
1. Do not ignore many failed logins
2. Note user, source IP, time, and number of fails
3. Check if any login succeeded
4. If success after many fails, escalate fast to L2
5. Recommend password reset and check MFA
6. Document everything in the ticket

## Key Lesson
One or two failed logins can be a mistake. Many fails plus one success is danger.
