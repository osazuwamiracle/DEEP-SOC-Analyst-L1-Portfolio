# Day 08 - SIEM Alerts and Triage

**Name:** Nicholas Osazuwa Okunwe
**Role:** SOC Analyst L1
**Focus:** Alert Triage

## What is a SIEM?
SIEM collects logs from computers, servers, firewall, and antivirus in one place. It creates alerts when it sees bad activity. Examples: Splunk, Microsoft Sentinel, QRadar.

## What is Triage?
Triage is checking an alert fast to decide: is it real danger, or false alarm? And how urgent is it?

## True Positive and False Positive
- True Positive: alert is real, attack is happening
- False Positive: alert is wrong, normal activity looks bad
- Benign True Positive: activity is real but allowed, like IT admin work

## Severity Levels
- Critical: ransomware, successful attack, data stolen
- High: malware found, successful login after brute force
- Medium: many failed logins, phishing email received
- Low: one failed login, blocked website

## My Triage Steps as L1
1. Read the alert name, time, user, and computer
2. Check source IP, destination IP, and file hash
3. Check VirusTotal and AbuseIPDB
4. Search SIEM for same user, IP, or hash on other computers
5. Decide true positive or false positive
6. Close with notes, or escalate to L2

## Example
SIEM alert: "Malware detected on PC-104". Antivirus already removed the file. I check the hash on VirusTotal, it is malicious, but no other computer has it. I document and monitor. If file is still running, I escalate fast.

## L1 Action
1. Do not close an alert without checking
2. Write what you checked in the ticket
3. If not sure, escalate, do not guess
4. Follow SLA time for your severity level

## Key Lesson
L1 job is not to fix everything. L1 job is to triage correctly and escalate the real danger fast.
