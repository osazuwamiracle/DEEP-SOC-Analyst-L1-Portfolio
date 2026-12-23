# Day 03 - Log Analysis and Windows Event Logs

**Name:** Nicholas Osazuwa Okunwe
**Role:** SOC Analyst L1
**Focus:** Log Analysis

## What is a Log?
A log is a record of activity on a system, network, or application. SOC analysts use logs to detect attacks and investigate incidents.

## Common Log Sources
- Windows Event Logs
- Firewall Logs
- Antivirus / EDR Logs
- Email Gateway Logs
- Proxy and Web Logs
- Active Directory Logs

## Important Windows Event IDs
- **4624** - Successful logon
- **4625** - Failed logon
- **4634** - Logoff
- **4672** - Admin logon
- **4688** - New process created
- **4720** - New user account created
- **4726** - User account deleted
- **4740** - User account locked out

## What I Check in a Log
1. Time of the event
2. Username and computer name
3. Source IP address
4. Event ID
5. Success or failure
6. How many times it happened

## Example
Many **4625 Failed Logon** events for one user, followed by one **4624 Successful Logon** from a strange IP, can mean password guessing succeeded. Escalate to L2.

## Key Lesson
Logs tell the story of an attack. A good L1 analyst reads the time, user, IP, and Event ID before escalating.
