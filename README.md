# nano-firewall-report.md
# Firewall Configuration Report

## Overview
This firewall protects the server by allowing only essential services (SSH, HTTP, HTTPS), logging all allowed and blocked traffic, and including protection against SYN flood and SSH brute-force attacks.

## Rules and Explanations

### 1. Default Policies
```bash
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT

iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
```bash

