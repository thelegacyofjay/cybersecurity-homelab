# Incident Response & Endpoint Triage Lab Report

- **Analyst:** JaMario Wells
- **Date:** January 1, 2027
- **Environment:** Windows 11 Workstation (`JayWells`)
- **Framework:** NIST / CompTIA Security+ (SY0-701) PICERL Incident Response Lifecycle

## 1. Executive Summary
On January 1, 2027, a targeted social engineering (spear-phishing) attempt impersonating a corporate recruiter attempted to deploy an unauthorized Remote Monitoring and Management (RMM) unattended access agent disguised as a Microsoft Teams interview workflow. The threat was identified upon execution before installation completed, immediately aborted, and followed by endpoint containment, a Microsoft Defender Offline scan, Windows Event Log auditing, and PowerShell verification.

**Final Status:** Contained & Clean (Zero confirmed persistence or compromise on the endpoint).

## 2. Attack Vector & Indicators of Compromise (IoCs)
- **Delivery Vector:** Phishing email impersonating a recruiter (`hr@niprorenalsolution.com` in the captured email header; note the typo relative to "Nipro Renal Solutions USA, Corp.") regarding a fake Regional Sales Manager interview invitation.
- **Lure Mechanism:** Scheduling/booking workflow tied to a Windows-only requirement that led to an RMM agent installer.
- **Payload Type:** Unattended Remote Access / RMM Agent (Zoho Assist Unattended Agent setup wizard).
- **Attack Techniques (MITRE ATT&CK):**
  - `T1566.002` – Phishing: Spearphishing Link
  - `T1204.002` – User Execution: Malicious File
  - `T1219` – Remote Access Software (Living off the Land / RMM Abuse)

## 3. Evidence (Sanitized)
[![01-phishing-email.png](./screenshots/01-phishing-email.png)](./screenshots/01-phishing-email.png)
[![02-zoho-installer.png](./screenshots/02-zoho-installer.png)](./screenshots/02-zoho-installer.png)

## 4. Incident Response Lifecycle (PICERL)

### Phase 1: Preparation
- Endpoint protected by Windows Defender Antivirus with up-to-date intelligence definitions (`AntispywareSignatureLastUpdated: 12/31/2026`).
- Security awareness enabled immediate recognition of mismatched branding (Zoho Assist Unattended Agent prompt instead of Microsoft Teams).

### Phase 2: Identification
- Downloaded executable was launched; upon seeing the Zoho Assist unattended agent wizard on the initial screen, the binary was flagged as suspicious.
- Captured visual evidence (`02-zoho-installer.png`) before taking action.
- **Exposure Assessment:** No credentials entered; wizard was not advanced past the welcome screen.

### Phase 3: Containment
- Clicked **Cancel** on the installer wizard to abort execution prior to service registration or completion.
- Removed/cleaned up the lure artifacts and initiated a pre-boot **Microsoft Defender Offline Scan** to check for hidden or boot-level components.

### Phase 4: Eradication & Verification
- **Persistence & Services Audit:** Checked startup items and `services.msc` to confirm no unauthorized Zoho/RMM unattended services were registered.
- **Windows Event Viewer Forensics (`Microsoft-Windows-Windows Defender/Operational`):**
  - Filtered scan and configuration events (`1001, 1116, 1150, 1151, 1152, 2030, 5007`).
  - Verified **Event ID 1152** (`1/1/2027 1:40:07 AM`) for Microsoft Defender Offline scan execution.
  - Checked for **Event ID 1116 / 1117** detections and audited **Event ID 5007** (`1/1/2027 1:40:08 AM`) configuration writes for standard Defender paths without malicious exclusions.
- **PowerShell Endpoint Verification:** Ran `Get-MpComputerStatus` in Windows Terminal to confirm engine health and signature currency.

### Phase 5: Recovery & Hardening
- Verified **Event ID 5007** (`1/1/2027 1:43:35 AM`) reflecting Windows Defender PUA protection state updates (`0x2` Audit → `0x1` Block).
- Returned the workstation to normal use and reported/blocked the phishing thread.

### Phase 6: Lessons Learned
- **RMM Abuse:** Attackers frequently abuse legitimate remote-support tools (Zoho Assist, AnyDesk, ScreenConnect) to blend into IT workflows.
- **Verification Protocol:** Verify recruiter domains independently against official career portals, avoid running unexpected installers for interviews, and redact personal identifiers before publishing evidence.
