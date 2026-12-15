# Minimal Proprietary Source-Code Integration and Universal Console Authentication

## 1. Objective

Integrate Brandon Roach's existing proprietary ownership, identity protection, privacy and security policies minimally throughout the original application source code.

Create a reusable ownership and console authentication module that can be integrated into all existing and future applications.

Do not unnecessarily modify existing application functionality, analytical logic, UI layout, themes or performance.

## 2. Governing documents

Locate the authorized Proprietary Rights folder and read the following specific documents:

- PROPRIETARY_RIGHTS(3).md
- SECURITY(3).md
- Computer_Identity_and_IP_Protection_Policy(3).md
- PERMANENT_NON_CONSENT_AND_PRIVACY_DECLARATION.md
- CAMERA_MICROPHONE_PRIVACY.md
- SOFTWARE_DEVELOPMENT_STOP_WORK.md

Preserve these documents without unauthorized modification.

Reference their actual paths through AGENTS.md and a centralized private policy registry.

Do not copy confidential personal declarations into public source code or distributable application assets.

## 3. Minimal source-code attribution

Add concise proprietary ownership comments to appropriate original source files.

Use the following attribution:

Proprietor: Brandon Roach

Copyright © Brandon Roach. All applicable rights reserved.

Governed by the project's Proprietary Rights policies.

Use the appropriate comment syntax for each programming language.

Preserve existing third-party copyright and license notices.

Do not modify third-party dependencies, generated files, official legal texts or externally licensed content to claim Brandon's ownership.

Avoid repetitive policy text throughout the source code.

Centralize ownership metadata and policy references.

## 4. Centralized ownership module

Create a reusable proprietary-security-core package.

Maintain a centralized ownership configuration containing:

- Original proprietor: Brandon Roach.
- Application identifier.
- Application name.
- Copyright attribution.
- Policy registry reference.
- Policy version.
- Applicable licensing information.
- Permanent intellectual property reservation.

Allow authorized applications to import this module without duplicating its implementation.

Do not include private personal identifiers, credentials or confidential declarations in public configuration.

## 5. Universal console sign-in

Implement a reusable console authentication interface for all applicable software environments.

At startup, display:

- Application name.
- Application version.
- Original proprietor: Brandon Roach.
- Ownership notice.
- Policy verification status.
- Authentication status.

Require secure authentication before allowing privileged console operations.

Support integration with existing authentication systems, operating-system identity providers, passkeys or other appropriate credential providers.

For interactive command-line applications, require authentication before restricted commands are executed.

For graphical applications, provide an authenticated administrative console or authorized startup launcher.

For headless servers and automated services, support restricted service identities without requiring an interactive terminal.

Do not interrupt legitimate automated builds or service startup with unnecessary interactive prompts.

## 6. Authentication security

Do not hardcode usernames as proof of identity.

Do not hardcode passwords, authentication tokens, recovery codes or private keys.

Do not use personal information as authentication credentials.

Use established authentication libraries and secure credential storage.

Where local password authentication is necessary, use an appropriate password hashing algorithm such as Argon2id with unique salts.

Mask password entry in terminal interfaces.

Do not expose credentials in command-line arguments, environment dumps, logs or browser storage.

Support rate limiting, session expiration, logout and appropriate multifactor authentication.

Enforce authorization server-side for protected operations.

A console sign-in must not be the only security boundary.

## 7. Proprietor and operator roles

Support configurable roles:

- Proprietor.
- Administrator.
- Authorized developer.
- Authorized operator.
- Read-only user.
- Restricted service identity.

Assign the proprietor role only through an explicitly authorized and securely verified enrollment process.

Do not automatically grant proprietor privileges to an account merely because its display name is Brandon Roach.

Keep account permissions separate from legal ownership.

Require explicit authorization for sensitive operations involving publication, ownership notices, licensing changes, security policy modification or confidential exports.

## 8. Startup integrity verification

Before enabling protected development or administrative operations, verify:

- Required policy availability.
- Trusted policy integrity hashes.
- Required ownership metadata.
- Authentication configuration.
- Sensitive configuration exposure.
- Applicable security requirements.

Use a trusted or signed integrity manifest where practical.

Do not treat an editable hash file stored beside editable source code as sufficient proof against tampering.

Report verification failures accurately.

Do not infer theft, impersonation or unauthorized access from ordinary software defects.

## 9. Privacy integration

Apply the governing camera, microphone, identity and privacy policies.

Do not add unauthorized audiovisual access, remote administration, screen recording, biometric collection or confidential data transmission.

Do not publish private identity declarations.

Keep proprietary analytical logic server-side where practical.

Recognize that browser-delivered source code remains inspectable.

## 10. Stop-work integration

Implement a centralized stop-work status and incident response mechanism consistent with SOFTWARE_DEVELOPMENT_STOP_WORK.md.

When credible evidence indicates compromise or unauthorized modification, suspend affected development, builds, deployment or distribution.

Preserve evidence, logs, source history and backups.

Require appropriate remediation and explicit proprietor authorization before resuming affected operations.

Do not automatically delete files, destroy evidence or terminate unrelated applications.

Distinguish verified security findings from hypothetical risks.

## 11. Audit records

Maintain appropriate security audit records for:

- Successful and unsuccessful authentication.
- Session creation and termination.
- Authorized administrative operations.
- Policy verification.
- Security configuration changes.
- Ownership metadata changes.
- Stop-work activation and authorized resumption.

Exclude passwords, tokens, private keys and unnecessary personal information.

Apply access restrictions and appropriate retention periods.

## 12. Cross-application compatibility

Make the reusable security module compatible with Node.js, Electron, TypeScript, C#/.NET, Python and other supported application environments.

Use framework-specific adapters where required.

Keep ownership attribution, policy verification and authentication interfaces centralized.

Preserve existing application-specific authentication systems when they meet the security requirements.

## 13. Minimal performance impact

Load ownership metadata once during initialization.

Cache verified policy state appropriately.

Revalidate when relevant policy files or trusted configuration change.

Avoid repeated filesystem scans, redundant authentication requests and unnecessary startup delays.

Do not perform full policy verification on every ordinary application operation.

## 14. Verification

Test authentication, authorization, session expiration, failed sign-in handling, policy integrity verification, source attribution, confidential information exposure and stop-work behavior.

Verify that protected backend operations cannot be accessed by bypassing the console interface.

Verify that private policies are excluded from public builds and distributed packages.

Report actual results as Passed, Failed, Not Tested or Not Applicable.

Do not claim that security controls have been implemented without evidence.

## 15. Permanent ownership reservation

Preserve Brandon Roach's applicable proprietary ownership and original authorship throughout all authorized applications and original content.

Do not remove or replace existing proprietary notices without explicit authorization.

Preserve applicable law, legitimate third-party rights and applicable platform terms.

All applicable intellectual property rights are reserved by Brandon, subject to the legitimate rights of OpenAI under its applicable Terms of Use and applicable law.
