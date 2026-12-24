# Day 10 - Incident Response Basics

**Name:** Nicholas Osazuwa Okunwe

**Role:** SOC Analyst L1

**Focus:** Incident Response

## Objective
Understand the incident response lifecycle and the L1 analyst's role during a security incident.

## What is Incident Response?
Incident Response is the organised process a team follows when a security incident happens, from detection to recovery and lessons learned.

## Incident Response Lifecycle
1. **Preparation:** Tools, playbooks, and training ready before an incident
2. **Detection and Analysis:** Spot the incident and confirm it is real
3. **Containment:** Stop the damage from spreading
4. **Eradication:** Remove the attacker and malware completely
5. **Recovery:** Restore systems and return to normal work
6. **Lessons Learned:** Review what happened and improve

## The L1 Role During an Incident
- Detect and triage the first alert
- Gather evidence: user, device, IP, time, and logs
- Escalate early with clear notes, do not wait for perfect information
- Follow the playbook and L2 instructions
- Keep the ticket updated with every action and time
- Do not delete evidence or reboot devices unless instructed

## Containment Examples
- Isolate an infected workstation from the network
- Disable or lock a compromised user account
- Block a malicious IP, domain, or file hash
- Force a password reset and revoke sessions

## Practice Scenario: Ransomware Alert
EDR alert: A finance workstation is encrypting files rapidly at 9:03 AM.

- **9:03:** Alert received, L1 starts triage
- **9:05:** Confirmed mass file encryption and a ransom note file
- **9:06:** Escalated to L2 as Critical with device, user, and timeline
- **9:08:** On L2 instruction, device isolated from the network
- **9:15:** Searched for the same file hash and behaviour on other devices, none found
- **Later:** L2 and L3 handle eradication, recovery from backups, and root cause

### Decision
Confirmed incident. Fast escalation and isolation stopped it spreading to shared drives and other devices.

## Evidence Handling Rules
- Record times accurately, they build the incident timeline
- Screenshot alerts and save log exports
- Note every action you took and who approved it
- Never pay ransom or contact the attacker

## Key Lesson
In incident response, speed and communication beat perfection. An L1 who escalates in 3 minutes with clear evidence saves the company more than one who investigates alone for an hour.
