# Scope Definition and Authorisation

#### 3.1 Introduction

Scope definition determines exactly what an ethical hacker is permitted to assess.

Authorization establishes the legal permission to perform the assessment.

No security testing should begin until appropriate authorization has been obtained.

#### 3.2 Defining the Scope

The scope identifies the systems, applications, networks, and services included in the assessment.

Example:

| Asset                       | Description             | Scope    |
| --------------------------- | ----------------------- | -------- |
| Web application             | Company customer portal | Included |
| Internal network            | Corporate LAN           | Included |
| Development server          | Testing environment     | Included |
| Third-party payment gateway | External provider       | Excluded |

#### 3.3 Rules of Engagement

Rules of Engagement (RoE) define how the assessment must be conducted.

They should specify:

* Authorized testing dates.
* Approved testing hours.
* Authorized source IP addresses.
* Permitted testing techniques.
* Prohibited activities.
* Emergency contact information.
* Incident escalation procedures.
* Data handling requirements.
* Reporting expectations.

#### 3.4 Authorization Requirements

Before testing begins, obtain documented approval from the appropriate system owner or organization.

Authorization should clearly identify:

* Who is conducting the assessment.
* Who owns the target infrastructure.
* Which systems are included.
* What activities are permitted.
* When authorization begins and expires.
* Who can approve changes to the scope.

#### 3.5 Out-of-Scope Activities

The following activities should not be performed unless explicitly authorized:

* Testing unrelated third-party infrastructure.
* Accessing employee personal accounts.
* Modifying production data.
* Disrupting critical services.
* Conducting denial-of-service testing.
* Attempting to access systems outside the approved scope.

#### 3.6 Scope Documentation Template

A simple scope document can contain:

ASSESSMENT INFORMATION

Assessment Name:\
Organization:\
Assessment Type:\
Testing Team:\
Start Date:\
End Date:

AUTHORIZED TARGETS

Domain Names:\
IP Addresses:\
Applications:\
Networks:\
Cloud Resources:

ASSESSMENT RULES

Approved Testing Hours:\
Permitted Activities:\
Prohibited Activities:\
Emergency Contact:

AUTHORIZATION

System Owner:\
Approving Authority:\
Date of Approval:

#### 3.7 Completion Criteria

The scope and authorization phase is complete when:

* Written permission has been received.
* All targets have been identified.
* Out-of-scope assets are documented.
* Rules of engagement are approved.
* Communication channels are established
