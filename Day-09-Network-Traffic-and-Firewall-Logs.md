# Day 09 - Network Traffic Analysis

**Name:** Nicholas Osazuwa Okunwe

**Role:** SOC Analyst L1

**Focus:** Network Traffic Investigation

## Objective
Learn how to spot suspicious network traffic using IP addresses, ports, and traffic patterns.

## Key Network Terms
- **IP Address:** The address of a device on the network
- **Port:** The door a service uses, for example 443 for HTTPS
- **Protocol:** The language devices use, for example TCP, UDP, DNS, HTTP
- **Firewall:** Controls traffic entering and leaving the network
- **DNS:** Translates domain names like example.com into IP addresses

## Common Ports an L1 Should Know
- **22:** SSH, remote access
- **53:** DNS
- **80:** HTTP, unencrypted web
- **443:** HTTPS, encrypted web
- **3389:** RDP, Windows remote desktop
- **445:** SMB, Windows file sharing

## Signs of Suspicious Traffic
- Large data upload to an unknown external IP
- Connection to a known malicious IP or domain
- Beaconing: a device contacting the same external server at regular intervals
- Port scanning: one device trying many ports on many systems
- Traffic on unusual ports, for example DNS traffic to a strange server
- Activity at odd hours from a device that should be idle

## What an L1 Analyst Checks
1. Source device and user
2. Destination IP and domain, and their reputation
3. Port and protocol, do they match the expected service?
4. Amount of data sent and received
5. How long the connection lasted and how often it repeats
6. Whether other devices contact the same destination

## Practice Scenario: Beaconing to Unknown Server
Firewall alert: A workstation contacts the same external IP every 60 seconds, sending small packets, for 6 hours.

- Destination IP: No known business service, poor reputation
- Port: 443, but the traffic pattern is not normal web browsing
- User activity: User was not working during most of the period
- Other devices: Only this workstation contacts that IP

### Investigation
- Confirmed the regular 60 second interval, a classic beaconing pattern
- Checked the destination reputation, flagged in threat intelligence
- Identified the process on the device making the connection
- Searched for the same destination across the whole network

### Decision
Likely malware command and control traffic. Escalate to L2 and recommend isolating the workstation.

### Recommended Actions
- Isolate the affected device
- Block the destination IP at the firewall
- Hunt for the same destination on other devices
- Preserve logs for L2 investigation

## False Positive Example
A software update server contacted every hour by many devices at once, with a good reputation and a known vendor domain. Document and close.

## Key Lesson
Normal traffic has a business reason and a human pattern. Regular, small, nonstop connections to a stranger is a machine talking to its controller.
