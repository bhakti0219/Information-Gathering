# Information-Gathering
A cybersecurity project demonstraighting information gathering (Reconnaissance)

# Introduction
Reconnaissance is the process of collecting information about a target before performing security testing. It is an important first step in cybersecurity.

The main objective is to understand the target's externally visible attack surface.

Information that can be gathered

Domain names

IP addresses

DNS records

Nameservers

Mail servers

Subdomains

Open ports

Running services

Web technologies

Publicly available information

## Types of Reconnaissance
Reconnaissance is mainly divided into two types:

### 1. Passive Reconnaissance

Collecting information without directly interacting with the target system.

Tools:

WHOIS

Google / Bing

Shodan

theHarvester

crt.sh

Example:

whois skillected<img width="815" height="553" alt="Screenshot 2026-08-17 173834" src="https://github.com/user-attachments/assets/71981321-1a05-49da-9b7c-5f67e2c42dab" />
.com

### 2. Active Reconnaissance

Collecting information by directly interacting with the target system.

Tools:

- Nmap
- Dig
- Nslookup
- WhatWeb
- Subfinder

Examples:

nmap <TARGET-IP>

<img width="837" height="212" alt="Screenshot 2026-08-17 175427" src="https://github.com/user-attachments/assets/64a66655-8d68-40e7-9f34-54f9e3207348" />

## 🛠️ Passive vs Active

Passive| Active
No direct interaction| Direct interaction
Lower chance of detection| Higher chance of detection
WHOIS| Nmap
Shodan| Dig
theHarvester| WhatWeb

## 🎯 Objective

The objective of reconnaissance is to identify:

- Domain and IP addresses
- DNS information
- Subdomains
- Open ports
- Running services
- Web technologies

## 🏁 Conclusion

This project demonstrates the basic concepts of Information Gathering, Passive Reconnaissance, Active Reconnaissance, and commonly used reconnaissance tools.

