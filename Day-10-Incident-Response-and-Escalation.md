# Day 10 - Incident Response and Escalation

**Name:** Nicholas Osazuwa Okunwe
**Role:** SOC Analyst L1
**Focus:** Incident Response

## What is Incident Response?
Incident Response is the step by step action taken when a real attack or security problem happens.

## Incident Response Steps
1. Preparation: tools, playbooks, and training ready before attack
2. Identification: confirm alert is a real incident
3. Containment: stop it from spreading, like isolate computer
4. Eradication: remove malware and attacker access
5. Recovery: restore computer and user account safely
6. Lessons Learned: write what happened and how to stop it next time

## What L1 Does
- Identify and triage the alert
- Collect evidence: user, computer, IP, hash, time
- Contain if playbook allows, like isolate host
- Escalate to L2 with clear notes
- Update the ticket until closure

## When to Escalate Fast
- Ransomware or files being locked
- Successful login after brute force
- Malware still running, not removed
- Data being sent to bad IP
- Many computers with same alert
- Manager or VIP account compromised

## Good Escalation Note
Alert: Malware Trojan on PC-104, user john.smith
Time: 10:15 AM
Hash checked on VirusTotal: 45/70 malicious
Action taken: Host isolated, user informed
Request: L2 please investigate and eradicate

## Example
Antivirus finds ransomware on one computer. I do not wait. I isolate the computer from network, note time and user, and escalate to L2 and my lead immediately. Fast containment saves other computers.

## L1 Action
1. Stay calm and follow the playbook
2. Contain first, investigate second
3. Never delete evidence
4. Escalate with facts, not fear
5. Document every step with time

## Key Lesson
In incident response, speed matters. Isolate fast, escalate clearly, document everything.

## 10 Day Milestone
Day 01 to Day 10 complete. I can triage phishing, malware, brute force, SIEM alerts, and network logs as SOC Analyst L1.
