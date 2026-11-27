# Enumeration

#### 6.1 Introduction

Enumeration is the process of identifying and documenting detailed information about systems, services, users, and resources within an authorized environment.

While reconnaissance provides a general understanding of the target, enumeration focuses on gathering more detailed technical information.

#### 6.2 Enumeration Objectives

* Identify available services.
* Understand service configurations.
* Identify system technologies.
* Document accessible resources.
* Identify authentication mechanisms.
* Discover potential configuration weaknesses.

#### 6.3 Common Enumeration Categories

| Category            | Information identified                         |
| ------------------- | ---------------------------------------------- |
| DNS Enumeration     | DNS records and domain relationships           |
| Network Enumeration | Authorized network devices and services        |
| Service Enumeration | Running services and versions                  |
| Web Enumeration     | Web application components                     |
| SMB Enumeration     | Shared resources and configuration information |
| User Enumeration    | Authorized account and identity information    |

#### 6.4 Common Enumeration Tools

![20 Awesome Nmap Command Examples in Linux](https://images.openai.com/static-rsc-4/bwKzTO4o7AyJJZZHD61LFLQUi1bXe8r1U2aGA3PosTrTxKVwLx52ysBH3X67AWMBwW5Typ7i-hHL6YAg0n66h2RZ-k7A47IzGtpU90WZzqqDqFHpXT-LTmWIiwe7erG-S3Wr-H63KOJuV-W0Dj3oRw7wBVzHbIwUN32NXQlSgHQ?purpose=inline)

Nmap

Used to discover hosts and characterize network services within an authorized environment.

![Instant Netcat Starter | Instant Netcat Starter](https://images.openai.com/static-rsc-4/D9dbpEPHG1Xpinr_lldbXf0aFEVgOEhOwiVaPt5s78nsichSHR-8dzchZXUaU2gyarUpWGPSo6EfSJUHk9QuLPS5RsHCwJDotjSyf0-iBl_hEzkmf-toFvt2f4uGkRN0avZcKGSyoKahOGk0XiyguTpwaB9u9qZKP1DqzNZHXoE?purpose=inline)

Netcat

A networking utility useful for authorized connectivity testing and troubleshooting.

![How Attackers Really Enumerate Active Directory Environments | by Sachin kewat | Feb, 2026 | Medium](https://images.openai.com/static-rsc-4/rkHxkJwpHYM5ksbokmoAqKVePL8B_CUVyChym9zLy5vawLqJyrTQoK6qytKumWaPkyCibNc7WNqmxirYbJFl_GMcC0J9ziXAjXA8n8I63xKQMZJn2TEwGWO2yCzKDTkw3YjrCd3kCaT89nHLagevq3rWG7K6q3GqPMefgNTVtHM?purpose=inline)

Enum4linux

A utility for collecting information about SMB environments.

#### 6.5 Enumeration Documentation

Create an inventory containing:

| Asset    | Service | Version            | Observation              |
| -------- | ------- | ------------------ | ------------------------ |
| Server A | HTTP    | Identified version | Review configuration     |
| Server B | SSH     | Identified version | Review access policy     |
| Server C | SMB     | Identified version | Review share permissions |

The examples above are illustrative. Actual versions and findings must come from authorized assessment results.

#### 6.6 Expected Deliverables

* Asset inventory.
* Service inventory.
* Technology identification.
* Configuration observations.
* Potential security weaknesses for further review.

<br>
