# Day 08 - SIEM Alerts and Triage

**Name:** Nicholas Osazuwa Okunwe

**Role:** SOC Analyst L1

**Focus:** Alert Triage

## Objective
Learn how to triage SIEM alerts fast, set the right severity, and decide what to close or escalate.

## What is a SIEM?
SIEM collects logs from computers, servers, firewall, and antivirus in one place. It creates alerts when it sees bad activity. Examples: Splunk, Microsoft Sentinel, QRadar.

## What is Triage?
Triage is checking an alert fast to decide: is it real danger, or false alarm? And how urgent is it?

## True Positive and False Positive
- **True Positive:** Alert is real, attack is happening
- **False Positive:** Alert is wrong, normal activity looks bad
- **Benign True Positive:** Activity really happened but it was authorised, for example an IT admin running a scan

## The 5 Triage Questions
1. **Who:** Which user or device?
2. **What:** What activity triggered the alert?
3. **When:** What time, and is that normal for this user?
4. **Where:** Source IP, location, and destination
5. **So what:** Is there evidence of harm, or a business reason?

## Severity Levels
- **Critical:** Active compromise, ransomware, data theft in progress
- **High:** Likely compromise, successful suspicious login
- **Medium:** Suspicious activity, no confirmed harm yet
- **Low:** Policy violation or weak signal, monitor
- **Informational:** Normal activity, close with notes

## Practice Scenario: Morning Alert Queue
Four alerts arrive at the same time. Triage order:

1. **Ransomware behaviour on a finance PC:** Critical. Escalate to L2 immediately and isolate the device.
2. **Successful login from a foreign country:** High. Verify with the user and check account activity.
3. **User clicked a phishing link:** Medium. Check for credential entry and search other recipients.
4. **IT admin ran a vulnerability scan:** Benign true positive. Confirm the approved scan window, document, and close.

### Decision
Work by severity and evidence of harm, not by arrival order. Document why each alert got its priority.

## Key Metrics
- **MTTD:** Mean Time to Detect, how fast the SOC spots the threat
- **MTTR:** Mean Time to Respond, how fast the SOC acts on it
- **SLA:** The agreed time limit to triage and escalate by severity

## Key Lesson
Good triage is not closing alerts fast. It is closing the right alerts, escalating the dangerous ones, and writing notes another analyst can trust.
