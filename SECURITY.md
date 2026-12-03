# ISRA1 Intelligent Lead Engine™ — Security Policy

**Company:** I9F Modern Services LLC  
**Platform:** ISRA1 Business Intelligence Platform™  
**Product:** ISRA1 Intelligent Lead Engine™ — Standard Edition  
**Product SKU:** ISRA1-WF-001-STD  
**Policy Version:** 1.0  
**Effective Date:** December 3, 2026  
**Official Website:** https://www.isra1.com

## 1. Security Commitment

I9F Modern Services LLC is committed to protecting the confidentiality, integrity, and availability of its software products, customer information, intellectual property, and associated technology infrastructure.

Security is a fundamental component of the ISRA1 software development and release management lifecycle.

## 2. Supported Versions

Security maintenance is intended for the current supported commercial release.

| Version | Security Support |
|---|---|
| 1.0.x | Supported |
| Earlier versions | Not supported |
| Unofficial or modified distributions | Not supported |

Customers should obtain software exclusively through authorized ISRA1 distribution channels.

## 3. Reporting a Vulnerability

Security vulnerabilities must be reported privately through GitHub's Private Vulnerability Reporting feature.

Submit reports at:

https://github.com/ISRA1BIP/isra1-intelligent-lead-engine/security/advisories/new

Reports should include:

- A description of the suspected vulnerability.
- The affected product version.
- Steps required to reproduce the issue.
- Potential security impact.
- Relevant technical evidence with sensitive information removed.
- Suggested remediation, if available.

Do not disclose credentials, customer information, authentication tokens, or other confidential information in public GitHub issues.

## 4. Vulnerability Response

Reported vulnerabilities will be evaluated according to their severity, exploitability, potential customer impact, and affected software components.

Our response objectives are:

- Critical: Initial assessment within 24 hours.
- High: Initial assessment within 72 hours.
- Medium: Initial assessment within 7 business days.
- Low: Initial assessment within 14 business days.

These are operational targets, not guaranteed contractual response times.

## 5. Responsible Disclosure

Security researchers are requested to coordinate disclosure with I9F Modern Services LLC before publicly publishing vulnerability details.

Researchers must avoid unauthorized access, service disruption, data destruction, customer information collection, and testing against live production infrastructure without explicit authorization.

## 6. Source Code and Credential Protection

Production credentials, API keys, authentication tokens, private keys, customer records, and confidential configuration files must not be committed to public repositories.

Repository security controls include:

- Two-factor authentication.
- Passkey authentication.
- Secret scanning.
- Push protection.
- Dependency vulnerability monitoring.
- Malware alerts.
- Protected production branches.
- Protected commercial release tags.

## 7. Secure Release Management

Our release management standard calls for appropriate security analysis, functional testing, dependency review, credential exposure checks, and authorized release approval before commercial distribution.

Published version tags must not be overwritten. Security corrections should be distributed through new versioned releases.

SHA-256 checksums should accompany commercial packages to support integrity verification.

## 8. Customer Security Responsibilities

Customers are responsible for maintaining secure WordPress environments, applying supported software updates, protecting administrative accounts, maintaining backups, and restricting unauthorized access.

Customers must not embed production credentials directly within publicly accessible source code.

## 9. Intellectual Property

ISRA1 Intelligent Lead Engine™ is a product of I9F Modern Services LLC.

Public availability of repository documentation does not independently grant rights to redistribute proprietary commercial software. Applicable license terms govern software usage and distribution.

## 10. Security Policy Maintenance

This policy may be updated as security requirements, product capabilities, infrastructure, and operational practices evolve.

The current published policy serves as the official repository security reporting guidance.

---

© 2026 I9F Modern Services LLC. All rights reserved.

ISRA1 Business Intelligence Platform™  
Security • Integrity • Accountability
