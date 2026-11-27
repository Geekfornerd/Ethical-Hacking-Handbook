# Information Gathering

#### 4.1 Introduction

Information gathering is the process of collecting information about an authorized target to understand its digital footprint.

This phase helps security professionals understand the organization, its technologies, publicly exposed assets, and potential attack surface.

Information gathering is also commonly called footprinting.

#### 4.2 Types of Information Gathering

There are two major categories.

Passive Information Gathering

Passive information gathering involves collecting information from publicly available sources without directly interacting with the target infrastructure.

Examples include:

* Search engines.
* Public DNS records.
* Public WHOIS information.
* Public company websites.
* Publicly available technical documentation.
* Certificate transparency records.
* Public code repositories.

Active Information Gathering

Active information gathering involves directly interacting with authorized target infrastructure to collect information.

Examples include:

* Approved service discovery.
* Authorized DNS queries.
* Controlled network discovery.
* Approved application requests.
* Authorized technology identification.

Active activities must remain within the agreed scope.

#### 4.3 Information That Can Be Collected

| Information          | Description                            |
| -------------------- | -------------------------------------- |
| Domain names         | Organization-owned domains             |
| Subdomains           | Publicly identified subdomains         |
| IP addresses         | Associated public IP addresses         |
| DNS records          | DNS configuration information          |
| Technologies         | Web servers, frameworks, and platforms |
| Email infrastructure | Publicly documented mail services      |
| Certificates         | Public TLS certificate information     |
| Public repositories  | Exposed development information        |

#### 4.4 Common Information-Gathering Tools

![Day 14 of my Cybersecurity Journey: Networking Protocols 1 | by Ogundipe Priscilla | Medium](https://images.openai.com/static-rsc-4/W38Qc3Xi3usUPRaaVdsFRDcb_J2mnu_hMayStqmMxpLbXZ9h62x26DzfYZZo64tvPWQqyVjsTI1gec2IDWmrX7NMt1_PxosK0lIcTwazNXo76YaRyLwDjGNE50HibFWRVcJ6wtKuNIRdBdFbwCf2yJurKjKQMOXsSbtCgQorS-c?purpose=inline)

WHOIS

Used to retrieve publicly available domain registration information.

![Lab 17 — Dig Command. Please follow these labs to get… | by Hassen Hannachi | Medium](https://images.openai.com/static-rsc-4/dUus7q1jfFf1lOu_vBAXq2SVG9PBWNDXa9E0vwjLEDOU6KhHKw4XjaoikUei8J7cwxtEzEMrhHcZNASnhXjn2c5e-4dXm-xfsCn7ETJVWnF2LQV3On9WgjwwPqSjjbGsJPfUHMLvxUru056cmGcYbxInpSo59LLPVXhZ4AeTURg?purpose=inline)

Dig

A command-line utility used to query DNS information.

![Step by step to do Target Reconnaissance | by Hilman Ahmad | Medium](https://images.openai.com/static-rsc-4/OjUKQoIZSZ_I-8Q0wIytzscnIsotqUaYbAJqBNVD9gDJmiZ4dPTwzIKIyVZQ4j4TFJk3CLciJqJqeSCQqA8a_AlNxaMylMdLgmSm23FM3zymXJTV-w4dbgODzAerPpznqwj8lq8vYiD_G3tQ472BcqB41Q-pprKvy5PVahLoA1g?purpose=inline)

Shodan

Helps identify publicly exposed internet-connected services.

![7 Open Source Intelligence (OSINT) Tools — Investigate The Digital Traces | by Byte Hawk | Coding Nexus | Dec, 2025 | Medium](https://images.openai.com/static-rsc-4/TVPICza86Pcb0hBOcV9p1ps3Ge21KR8cBebjDOSDDb59WEp857b3gcy03pgOWYRsTnxTYRi-v_zT94rBWvhOvT-xl06mIda1jH8x3Cf7mAjdO0TKXglbapT0Ejg3IzmrFTJZlx6RhYZ_xhWBdQht5ZWyihdDQwOmmSRUd2w4PdA?purpose=inline)

theHarvester

Collects publicly available information such as domains, subdomains, and email addresses.

#### 4.5 Information-Gathering Documentation

Record collected information in a structured format.

| Field              | Example              |
| ------------------ | -------------------- |
| Target             | example.com          |
| Domain             | example.com          |
| Subdomain          | portal.example.com   |
| IP address         | Authorized target IP |
| Technology         | Nginx                |
| Information source | Public DNS           |
| Collection date    | Assessment date      |

#### 4.6 Expected Deliverables

* Organization digital footprint.
* List of identified domains and subdomains.
* Public infrastructure information.
* Technology inventory.
* Preliminary attack surface documentation.

### 05 — Reconnaissance

#### 5.1 Introduction

Reconnaissance is the process of understanding an authorized target's environment before conducting deeper security assessments.

It provides insight into the structure, technologies, and externally visible components of the target environment.

Reconnaissance helps determine where additional security assessment may be necessary.

#### 5.2 Reconnaissance Objectives

* Identify accessible assets.
* Understand network architecture.
* Identify publicly exposed services.
* Determine application technologies.
* Identify potential entry points.
* Build an accurate asset inventory.

#### 5.3 Types of Reconnaissance

Passive Reconnaissance

Involves collecting information without directly probing the target systems.

Examples:

* Public search engine research.
* Public DNS information.
* Certificate transparency research.
* Public documentation analysis.
* Public technology references.

Active Reconnaissance

Involves controlled interaction with authorized infrastructure.

Examples:

* Approved network discovery.
* Authorized service identification.
* Controlled HTTP requests.
* Application behavior observation.

#### 5.4 Reconnaissance Tools

| Tool       | Primary purpose                    |
| ---------- | ---------------------------------- |
| Nmap       | Network and service discovery      |
| Amass      | Attack surface and asset discovery |
| WhatWeb    | Web technology identification      |
| Wappalyzer | Website technology identification  |
| Burp Suite | Web application traffic analysis   |
| Wireshark  | Network traffic analysis           |

#### 5.5 Understanding the Attack Surface

An attack surface refers to all the points where an unauthorized person could potentially interact with or affect a system.

Common attack surface components include:

* Web applications.
* APIs.
* Network services.
* Remote access services.
* Cloud resources.
* Authentication systems.
* Public-facing infrastructure.

#### 5.6 Reconnaissance Deliverables

At the end of reconnaissance, document:

* Identified assets.
* Accessible services.
* Technology stack.
* Network observations.
* Potential security concerns.
* Areas requiring further assessment.
