# Day 02 - SIEM Alert Triage Lab

Name: Nicholas Osazuwa Okunwe
Role: SOC Analyst L1 (Training)

## Objective
Practice triaging a SIEM alert from detection to escalation decision.

## What is a SIEM?
Security Information and Event Management. It collects logs from computers, servers, and firewalls in one place.

Examples: Splunk, Microsoft Sentinel, Wazuh

## Alert Triage Steps for L1
1. Check the alert name, time, source, and severity
2. Identify the affected user and device
3. Check if the activity is expected or suspicious
4. Search for related alerts and logs
5. Decide: close as false positive, or escalate to L2

## Practice Scenario: Multiple Failed Logins
Alert: 15 failed login attempts in 5 minutes, followed by 1 successful login
Source: Unknown external IP address
Affected account: One employee account

### Investigation
- Verified the alert time, user, and source IP
- Checked for other alerts from the same IP
- Confirmed the login location was unusual for the user
- Checked whether the user reported the activity

### Decision
Escalate to L2. The pattern matches possible brute force followed by account compromise.

### Recommended Actions
- Force password reset for the affected account
- Revoke active sessions
- Block the source IP at the firewall
- Monitor the account for further suspicious activity

## Key Lesson
An L1 analyst does not just close alerts. The job is to verify, gather evidence, document clearly, and escalate with facts.
