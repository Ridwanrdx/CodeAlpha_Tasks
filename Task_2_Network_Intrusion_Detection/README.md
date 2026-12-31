# Task 2: Network Intrusion Detection System

## Project Overview

This project focuses on setting up a Network Intrusion Detection System (NIDS) to monitor network traffic and identify potentially suspicious activities.

It was developed as part of the CodeAlpha Cyber Security Internship.

The project demonstrates how network traffic can be monitored, how custom detection rules generate security alerts, and how firewall rules can be used to block selected traffic.

## Objectives

- Understand how network intrusion detection works.
- Install and configure an intrusion detection tool.
- Monitor network traffic.
- Configure rules to identify suspicious activities.
- Generate and analyze security alerts.
- Demonstrate a basic response mechanism using firewall rules.

## Tools and Technologies

- Kali Linux
- Suricata 8.0.8
- nftables
- Windows Command Prompt
- Oracle VirtualBox
- Linux Terminal

## Implementation

### 1. Suricata Installation and Configuration

Suricata was installed and configured on Kali Linux as the network intrusion detection system.

The installation and configuration were tested to ensure that the engine and detection rules were working correctly.

### 2. Network Interface Configuration

The network interface was configured and checked before starting traffic monitoring.

The Kali Linux interface used during the practical exercise was:

- Interface: eth0
- IP Address: 172.20.10.3/28

### 3. Custom IDS Rule Configuration

A custom Suricata rule was created to detect ICMP ping traffic.

The rule was configured to generate an alert whenever matching ICMP traffic was detected.

### 4. Network Traffic Monitoring

Suricata was started to monitor traffic on the selected network interface.

The fast.log file was monitored using:

```bash
sudo tail -f /var/log/suricata/fast.log
```

During testing, Suricata successfully generated alerts with the message:

**ICMP Ping Detected**

The alerts included source and destination IP addresses, showing that the custom detection rule was working.

### 5. Firewall Response Using nftables

nftables was configured with a rule to drop incoming ICMP echo requests.

This provided a basic response mechanism for blocking selected network traffic.

The firewall rule was verified using:

```bash
sudo nft list table inet ids_demo
```

### 6. Testing and Verification

Network traffic was generated from a Windows system to test the detection and filtering configuration.

The following results were observed:

- Suricata detected ICMP ping traffic and generated alerts.
- The custom detection rule successfully identified matching traffic.
- nftables recorded dropped ICMP packets.
- The packet counter recorded 4 packets and 240 bytes dropped during the filtering test.
- A ping test returned request timeouts while the blocking rule was active.

The detection and firewall filtering functions were handled separately by Suricata and nftables.

## Screenshots and Evidence

The screenshots below provide evidence of the installation, configuration, detection and firewall testing.

### 1. Suricata Installation

![Suricata Installation](screenshots/01-suricata-installation.png)

### 2. Network Interface Configuration

![Network Interface Configuration](screenshots/02-network-interface-configuration.png)

### 3. Custom IDS Rule

![Custom IDS Rule](screenshots/03-custom-ids-rule.png)

### 4. Intrusion Detection Alerts

![Intrusion Detection Alerts](screenshots/04-intrusion-detection-alerts.png)

### 5. Firewall Response

![Firewall Response](screenshots/05-firewall-response.png)

### 6. IDS and Firewall Testing

![IDS and Firewall Testing](screenshots/06-ids-firewall-testing.png)

### 7. Blocked Ping Verification

![Blocked Ping Verification](screenshots/07-blocked-ping-verification.png)

### 8. Firewall Drop Counter

![Firewall Drop Counter](screenshots/08-firewall-drop-counter.png)

### 9. Live ICMP Detection

![Live ICMP Detection](screenshots/09-live-icmp-detection.png)

## Results

The practical exercise demonstrated successful network traffic monitoring and ICMP detection using Suricata.

The nftables firewall rule also demonstrated the ability to filter incoming ICMP echo requests and record dropped packets.

These tests provided practical experience in intrusion detection, security alert monitoring and basic network traffic filtering.

Limitations

* The practical exercise focused mainly on ICMP traffic detection rather than detecting multiple types of network attacks.
* The detection rule was a basic custom rule and was not designed to identify every form of malicious activity.
* Suricata generated alerts, while nftables handled packet filtering separately.
* Automatic blocking of detected threats by Suricata was not configured.
* No centralized dashboard or graphical monitoring system was implemented.
* Testing was performed in a controlled lab environment.

## Expected Learning Outcomes

- Understand how network-based intrusion detection works.
- Gain practical experience with IDS configuration.
- Learn how detection rules work.
- Interpret network security alerts.
- Understand the relationship between intrusion detection and firewall response.

## Internship Information

**Organisation:** CodeAlpha  
**Domain:** Cyber Security
