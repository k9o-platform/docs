---
title: "Security"
description: "How Formelo Inc. protects the Kilimanjaro platform and customer data — encryption, access control, vulnerability management, incident response, and business continuity."
canonical: https://kilimanjaro.dev/security
---

# Security

Security is a first-class property of every Kilimanjaro service, not a feature bolted on after the fact. This page explains the controls, processes, and commitments behind the platform.

Last updated: April 16, 2026

## 1\. Our security posture

Kilimanjaro is built on a principle of defense in depth: no single control is trusted to stop every attack. Infrastructure, application, identity, data, and operational layers each carry their own controls, and each is independently verified. Our internal “hardened foundation” review covers every change that touches a security boundary before it ships.

We publish this page so that security teams evaluating Kilimanjaro can get clear, specific answers without waiting on a questionnaire cycle. If you need additional detail — an audit report, penetration-test summary, or written responses to your questionnaire — contact [security@kilimanjaro.dev](mailto:security@kilimanjaro.dev) and we will share what we can under NDA.

## 2\. Infrastructure security

The managed Kilimanjaro service runs on top-tier cloud providers in facilities that are certified to at least SOC 2 Type II, ISO 27001, and PCI DSS. We do not operate our own physical data centers; provider attestations are available on request.

Within our infrastructure, we enforce:

-   **Network segmentation.** Customer workloads run in isolated tenancy boundaries. Control-plane and data-plane traffic flow over separate private networks and never cross-mingle.
-   **Egress filtering.** Workloads only reach the public internet through restrictive allowlists. Outbound requests to untrusted destinations are blocked by default.
-   **Hardened images.** Hosts run a minimal, frequently-rebuilt operating system image with no interactive logins. SSH to production is disabled; operators work through short-lived, audited administrative sessions.
-   **Configuration as code.** Every production change is expressed as reviewed, version-controlled infrastructure code, eliminating console-level drift.

## 3\. Data encryption

### 3.1 In transit

All traffic between you and the Kilimanjaro service, and between Kilimanjaro services internally, is encrypted with TLS 1.2 or higher. We prefer TLS 1.3, modern AEAD ciphers (AES-GCM, ChaCha20-Poly1305), and mandatory forward secrecy. HSTS is preloaded for our primary domains.

### 3.2 At rest

All customer data is encrypted at rest with AES-256 using keys managed by the platform. Database volumes, object storage, backups, and log archives are each encrypted with distinct key hierarchies.

### 3.3 Field-level and bring-your-own-key (BYOK)

The [Encryption-as-a-Service](https://kilimanjaro.dev/platform/security) feature lets application developers encrypt specific fields before they are persisted. Keys can be managed by Kilimanjaro, imported from an external KMS, or held entirely outside the platform (“hold-your-own-key”). For regulated workloads, those keys can be held in your own FIPS 140-2 Level 3 hardware security module (hold-your-own-key).

### 3.4 Key rotation

Platform-managed keys are rotated on at least an annual schedule, and customer data keys are rotated automatically on the schedule you configure (default: every 90 days). Old ciphertext is re-wrapped in the background with no downtime.

## 4\. Identity and access control

### 4.1 Customer authentication

-   **Email + password** is supported with strong password requirements and a password-breach check against Have I Been Pwned on registration and login.
-   **Multi-factor authentication** (TOTP, WebAuthn/passkeys) can be enabled on any account and required organization-wide.
-   **Single sign-on** via SAML 2.0 or OIDC is available on paid plans, including automatic user provisioning and deprovisioning through SCIM.
-   **API keys and tokens** are scoped to an organization, project, and permission set, and can be rotated or revoked individually. We surface a last-used timestamp on every key so stale credentials are easy to spot.

### 4.2 Role-based access control

Inside a Kilimanjaro organization, access is governed by attribute-based access control (ABAC) policies that attach to roles. Default roles (Owner, Admin, Developer, Auditor) can be refined with custom policies that narrow access by project, region, or resource tag.

### 4.3 Formelo employee access

Formelo engineers do not have standing access to customer data. Production access is:

-   **Need-to-know.** Requested per-task, approved by a second engineer, and time-boxed to the minimum duration required.
-   **Mediated.** All sessions flow through an audited bastion; the bastion records command history and screen output.
-   **Monitored.** Anomalous access patterns trigger alerts to the security team for review.

## 5\. Secrets and credential management

Secrets used to operate the platform — database passwords, API keys, signing keys — are stored in a hardware-backed secrets manager and rotated on a fixed schedule. No production secret is permitted in source control, configuration files on disk, container images, or environment variables exposed to general-purpose workloads. We pre-commit-scan every repository for secrets and block pushes that introduce them.

## 6\. Vulnerability management

-   **Dependency scanning.** Every pull request is scanned for vulnerable open-source dependencies. Critical and high-severity findings block the merge until remediated or explicitly accepted with expiry.
-   **Static analysis (SAST).** CI runs static analysis against every change to detect injection, authentication, and authorization flaws before they reach production.
-   **Dynamic analysis (DAST)** runs on a continuous schedule against staging environments that mirror production.
-   **Penetration testing.** Independent security firms test the platform at least annually and after significant architectural changes. A summary letter is available to customers under NDA; the full report is available under a separate engagement.
-   **Bug bounty.** We run a public responsible-disclosure program — see [Section 11](#disclosure).

Our remediation targets, measured from confirmation of a finding, are:

-   Critical: 7 days
-   High: 30 days
-   Medium: 90 days
-   Low: best effort, at the next scheduled release

## 7\. Secure software development lifecycle

Every change to the platform goes through:

-   **Design review.** Features that touch a security boundary get a written threat model reviewed by the security team before implementation.
-   **Peer review.** No change reaches the main branch without approval from at least one engineer other than the author. Security-sensitive paths require approval from a designated reviewer on the security team.
-   **Automated gates.** Unit, integration, end-to-end, SAST, and dependency scans must pass.
-   **Signed builds.** Production container images are built by a hermetic CI runner and signed; the control plane refuses to deploy unsigned artifacts.
-   **Supply-chain transparency.** We publish a software bill of materials (SBOM) for each release and verify provenance against upstream registries.

## 8\. Logging, monitoring, and detection

Security-relevant events — authentication, authorization decisions, administrative actions, configuration changes — are logged, shipped to a centralized SIEM, and retained for 24 months. The SIEM runs a library of detection rules tuned to the threats most relevant to multi-tenant backend platforms (credential abuse, privilege escalation, data exfiltration, lateral movement).

A 24×7 on-call rotation receives and triages alerts. The security team reviews detections weekly and tunes the rule set monthly.

## 9\. Incident response

We maintain a written incident-response plan that classifies incidents by severity and defines responsibilities, communication channels, and escalation paths. Plans are exercised at least twice a year through tabletop scenarios.

If we determine that a security incident has resulted in the unauthorized access, use, or disclosure of customer data, we will notify affected customers without undue delay and in any event within the timelines required by applicable law or your agreement. Notifications include, at minimum, the nature of the incident, the data affected, the steps we have taken, and the steps you should consider taking.

## 10\. Business continuity and disaster recovery

Each managed region is deployed across multiple availability zones so that a single-zone failure does not interrupt service. Databases and object storage are replicated synchronously within a region.

Point-in-time backups are taken continuously and retained for 28 days. Backups are encrypted and stored in a separate account and region from the primary deployment. We rehearse restoration from backup quarterly.

Our current targets:

-   **Recovery Point Objective (RPO).** 5 minutes for databases; 1 minute for object storage.
-   **Recovery Time Objective (RTO).** 1 hour for a single-zone failure; 4 hours for a full-region failure.

## 11\. Service levels and availability

We publish real-time availability at [status.kilimanjaro.dev](https://status.kilimanjaro.dev). Our contractual service levels are:

-   **Cloud plan** — 99.9% monthly uptime.
-   **Dedicated plan** — 99.99% monthly uptime with mutually-agreed maintenance windows.
-   **Self-managed** — you operate the service on your infrastructure; we provide support but do not guarantee an uptime figure.

Service credits are the exclusive remedy for missed service levels; the full SLA text lives in your order form or the standard online SLA.

## 12\. Personnel security

-   Candidates for engineering and operations roles undergo background verification where permitted by local law.
-   All employees sign confidentiality agreements as a condition of employment.
-   Security-awareness training is completed on hire and annually thereafter. Engineers on security-sensitive teams receive role-specific training (secure coding, incident response, threat modeling).
-   Access provisioned through SSO is deprovisioned within 24 hours of departure (and within one hour where circumstances require).

## 13\. Responsible disclosure

If you believe you have discovered a security vulnerability in Kilimanjaro, please send a report to [security@kilimanjaro.dev](mailto:security@kilimanjaro.dev). A machine-readable version of this contact information is published at [/.well-known/security.txt](https://kilimanjaro.dev/.well-known/security.txt) per RFC 9116. If you’d like to send an encrypted report, reply to our acknowledgement and we’ll share our PGP public key.

We commit to acknowledging reports within two business days, triaging them within five, and keeping you informed as we work toward a fix. We will not pursue legal action against researchers who act in good faith, avoid privacy violations, and give us a reasonable window to remediate before public disclosure.

## 14\. Compliance and certifications

A full list of the frameworks we comply with or align to, along with our subprocessor list and data-residency options, lives on the [Compliance page](https://kilimanjaro.dev/compliance).

## 15\. Contact

Security questions, audit requests, and questionnaire responses: [security@kilimanjaro.dev](mailto:security@kilimanjaro.dev).

For suspected abuse of the platform (phishing, malware, DDoS) hosted on Kilimanjaro, email [abuse@kilimanjaro.dev](mailto:abuse@kilimanjaro.dev).

On this page

---
[View this page on kilimanjaro.dev](https://kilimanjaro.dev/security)
