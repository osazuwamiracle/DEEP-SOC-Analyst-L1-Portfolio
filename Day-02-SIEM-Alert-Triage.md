# Day 02 - SIEM Alert Triage

Name: Nicholas Osazuwa Okunwe

## What is a SIEM?
Security Information and Event Management. It collects logs from computers, servers, and firewalls in one place.

Examples: Splunk, Microsoft Sentinel, Wazuh

## Alert Triage Steps for L1
1. Read the alert: Who, What, When, Where?
2. Check if it is True Positive or False Positive
3. Check user, IP address, and device
4. Check severity: Low, Medium, High, Critical
5. Escalate to L2 if it is a real threat
6. Document everything in the ticket

## Example
Alert: Multiple failed logins
Action: Check source IP, check if login later succeeded, escalate if brute force is suspected.
