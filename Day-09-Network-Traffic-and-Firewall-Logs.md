# Day 09 - Network Traffic and Firewall Logs

**Name:** Nicholas Osazuwa Okunwe
**Role:** SOC Analyst L1
**Focus:** Network Investigation

## What is a Firewall?
A firewall controls network traffic. It allows good traffic and blocks bad traffic based on rules.

## Important Ports
- 22: SSH, remote login to Linux
- 53: DNS, website name lookup
- 80: HTTP, website not secure
- 443: HTTPS, website secure
- 3389: RDP, remote desktop to Windows
- 445: SMB, file sharing, often attacked

## Firewall Log Fields
- Source IP: where traffic came from
- Destination IP: where traffic is going
- Source and destination port
- Action: Allow or Deny / Block
- Time and bytes sent

## Suspicious Network Signs
- Computer talking to a bad IP in another country
- Large data upload at night, possible data theft
- Same small connection every 60 seconds, possible malware beaconing
- Port scanning: one IP trying many ports
- Traffic on strange ports like 4444

## What I Check as L1
1. Source computer and user
2. Destination IP and country
3. Port and action, allow or deny
4. Check destination IP on VirusTotal and AbuseIPDB
5. How much data was sent?
6. Are other computers talking to same IP?

## Example
PC-207 sends data to an unknown IP on port 4444 every minute. VirusTotal says IP is malicious. This looks like malware command and control. Isolate and escalate.

## L1 Action
1. Note source, destination, port, and time
2. Check IP reputation
3. Search SIEM for same destination IP
4. If allowed to bad IP, escalate fast
5. If blocked by firewall, document and monitor
6. Document everything in the ticket

## Key Lesson
Blocked traffic is good news. Allowed traffic to a bad IP is the real danger.
