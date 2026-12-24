# Day 02 - SIEM Alert Triage Lab

**Name:** Nicholas Osazuwa Okunwe

**Role:** SOC Analyst L1

**Focus:** Hands-On SIEM Investigation

## Objective
Practise triaging one SIEM alert from start to finish, including basic log searching.

## What is a SIEM?
Security Information and Event Management. It collects logs from many systems into one place and creates alerts. Examples: Splunk, Microsoft Sentinel, QRadar.

## Basic Splunk Search Examples
- Failed logins for one user: `index=windows EventCode=4625 user="a.johnson"`
- Successful logins from one IP: `index=windows EventCode=4624 src_ip="203.0.113.45"`
- Count failures by user: `index=windows EventCode=4625 | stats count by user`
- Firewall traffic to one destination: `index=firewall dest_ip="198.51.100.23"`

Note: 203.0.113.45 and 198.51.100.23 are documentation example IPs, safe for practice.

## Practice Alert: Multiple Failed Logins
SIEM alert at 10:42 AM: 25 failed logins for user a.johnson in 5 minutes.

### Step 1: Confirm the Alert
Searched Event ID 4625 for a.johnson and confirmed 25 failures from one internal workstation.

### Step 2: Check for Success
Searched Event ID 4624 for the same user. One success at 10:47 AM from the same workstation.

### Step 3: Add Context
- Workstation belongs to a.johnson
- Location and time match normal working hours
- No other accounts targeted from that workstation
- User confirmed they forgot their new password and kept typing the old one

### Step 4: Decide
Benign activity caused by the user. No attacker evidence.

### Step 5: Document and Close
Ticket note: "25x Event 4625 for a.johnson from own workstation 10:42 to 10:47, followed by successful 4624. User confirmed old password attempts after password change. No other accounts affected. Closed as false positive."

## Triage Checklist I Used
- Confirm the alert in raw logs, do not trust the alert title alone
- Search for success after failure
- Check device ownership, time, and location
- Search for other affected users or devices
- Write a ticket note with evidence and decision

## Key Lesson
Day 08 covers triage theory and severity. Day 02 is the hands-on part: search the logs, prove what happened, then close or escalate.
