# Social Engineering, Phishing, and SIEM — Lab Assignment

**Trainee:** Muhammad Latif
**Trainee ID:** TRN-2026-000445
**Cohort:** PSEB-CYBER-ISB-02
**Programme:** Digital Forensic & Cyber Security
**Instructor:** Waseeb Khan
**Submission Date:** 11-12-2026

---

## 1. Project Overview

This repository contains the practical work completed for the **Social Engineering, Phishing, and SIEM** lab. The assignment is organised into **Part A — Social Engineering**, which is further broken down into four individual practicals (A1–A4). Each practical focuses on a different social engineering attack technique, documented with step-by-step procedures, command explanations, screenshot evidence, and a full academic write-up.

> **Status:** All four practicals — **A1 (Phishing)**, **A2 (Location Tracking)**, **A3 (Email Spoofing and Analysis)**, and **A4 (SIEM Evidence)** — are complete and fully documented in this repository, together with **A5 (Countermeasures Brief)**, a one-page synthesis covering all four techniques. **Part A of the assignment is now finished.**

All practical work in this repository was carried out in a **local, isolated lab environment** (Kali Linux, loopback address `127.0.0.1` only). No real websites, third-party services, or real user data were involved at any point.

---

## 2. Objectives

- Understand social engineering as an attack category and phishing as its most common technique.
- Gain hands-on experience with the **Social-Engineer Toolkit (SET)**, specifically its Website Attack Vectors and Credential Harvester modules.
- Build and safely demonstrate a phishing-style landing page and a credential-capture mechanism, entirely within a controlled local environment.
- Practise responsible, ethical handling of "captured" data (no real credentials are ever stored).
- Explore geolocation-based social engineering using **Seeker** and a public tunnel (**ngrok**), and understand the device/location data a target can unknowingly expose.
- Understand **email display-name spoofing** and how it survives SPF, DKIM, and DMARC authentication checks.
- Switch to the defender's perspective using **Wazuh** (SIEM/XDR): verify File Integrity Monitoring (FIM) and run a Security Configuration Assessment (SCA) against the CIS benchmark.
- Document each practical to a professional, university-submission standard.

---

## 3. Tools Used

| Tool / Technology | Purpose |
|---|---|
| **Kali Linux** | Base operating system for all practicals |
| **Social-Engineer Toolkit (SET) v8.1.3** | Framework used to explore and configure social engineering attack vectors |
| **GNU nano 9.0** | Text editor used to write the HTML landing page and the Python capture script |
| **Python 3 (`http.server`)** | Built-in web server used to preview the landing page |
| **Python 3 (custom script)** | Lightweight custom server used to safely capture and display submitted form data |
| **Mozilla Firefox** | Browser used to view and submit the simulated phishing page |
| **Seeker v1.3.1** | (A2) Serves a decoy page and captures browser geolocation + device fingerprint |
| **ngrok** | (A2) Exposes the local Seeker server through a temporary public HTTPS tunnel |
| **Git** | (A2) Used to clone the Seeker toolkit from GitHub |
| **Gmail Settings (Accounts and Import)** | (A3) Used to change the outgoing display name ("Send mail as") |
| **Gmail "Show Original"** | (A3) Reveals full message headers and the SPF/DKIM/DMARC authentication summary |
| **SPF / DKIM / DMARC** | (A3) Industry-standard email authentication mechanisms being tested |
| **Wazuh (Manager, Indexer, Dashboard)** | (A4) Open-source SIEM/XDR platform used for File Integrity Monitoring and Security Configuration Assessment |
| **Wazuh API / DevTools console** | (A4) Used to query SCA scan results and individual check results directly |
| **CIS Distribution Independent Linux Benchmark** | (A4) The hardening benchmark the host was audited against |

---

## 4. Requirements / Environment

- Kali Linux (or any Debian-based distribution with SET installed)
- `setoolkit` package installed (`sudo apt install set` or pre-installed on Kali)
- Python 3.x
- A terminal with `sudo` privileges
- A web browser (Firefox recommended, as used in this lab)
- For A1: no internet access or external targets are required — it runs entirely on `127.0.0.1`
- For A2: internet access is required (to install Seeker/ngrok and establish the ngrok tunnel), plus a free ngrok account and personal authtoken
- For A3: two Gmail accounts (one to send from, one to receive) — no external tools required, the entire test runs through Gmail's own web interface
- For A4: a working Wazuh deployment (manager + indexer + dashboard) and `sudo` access on the monitored host — no internet access or external targets required

---

## 5. Folder Structure

```
Assignment-Social-Engineering-Phishing-SIEM/
│
├── README.md                              # This file
│
├── A5-Countermeasures-Brief/               # ✅ Complete
│   ├── README.md                           # Dedicated README for A5
│   └── A5-Countermeasures-Brief.docx       # One-page brief covering all four techniques (A1–A4)
│
└── Part-A-Social-Engineering/
    │
    ├── A1-Phishing/                        # ✅ Complete
    │   ├── A1-Phishing-Report.docx          # Full academic report for Practical A1
    │   └── screenshots/                     # Original evidence screenshots (renamed/numbered)
    │       ├── Figure-01-SET-installation-check.png
    │       ├── Figure-02-SET-main-menu.png
    │       ├── Figure-03-website-attack-vectors-menu.png
    │       ├── Figure-04-credential-harvester-import-options.png
    │       ├── Figure-05-ip-and-clone-path-prompt.png
    │       ├── Figure-06-folder-and-index-html-creation.png
    │       ├── Figure-07-index-html-source-code.png
    │       ├── Figure-08-python-http-server-preview.png
    │       ├── Figure-09-cyber-training-portal-preview.png
    │       ├── Figure-10-server-py-capture-script.png
    │       ├── Figure-11-running-local-training-server.png
    │       ├── Figure-12-phishing-page-ready-for-submission.png
    │       ├── Figure-13-training-submission-response.png
    │       └── Figure-14-post-request-terminal-evidence.png
    │
    ├── A2-Location-Tracking/                # ✅ Complete
    │   ├── README.md                        # Dedicated README for Practical A2
    │   ├── A2-Location-Tracking-Report.docx  # Full academic report for Practical A2 (as provided)
    │   └── screenshots/                     # Evidence screenshots (Figures 1–14)
    │       ├── Figure-01-kali-environment-check.png
    │       ├── Figure-02-seeker-clone-and-install.png
    │       ├── Figure-03-seeker-template-menu.png
    │       ├── Figure-04-google-drive-template-php-server.png
    │       ├── Figure-05-searching-ngrok-website.png
    │       ├── Figure-06-ngrok-quickstart-linux-download.png
    │       ├── Figure-07-ngrok-archive-extracted.png
    │       ├── Figure-08-ngrok-authtoken-registered-masked.png   # redacted copy
    │       ├── Figure-09-ngrok-tunnel-online.png                 # redacted copy
    │       ├── Figure-10-ngrok-warning-interstitial.jpg
    │       ├── Figure-11-decoy-google-drive-access-denied.jpg
    │       ├── Figure-12-geolocation-permission-prompt.jpg
    │       ├── Figure-13-seeker-terminal-output-coordinates.png
    │       └── Figure-14-coordinates-on-google-maps.png
    │
    ├── A3-Email-Spoofing-and-Analysis/      # ✅ Complete
    │   ├── README.md                        # Dedicated README for Practical A3
    │   ├── A3-Email-Spoofing-and-Analysis-Report.docx  # Full academic report for Practical A3
    │   └── screenshots/                     # Evidence screenshots (Figures 1–8)
    │       ├── Figure-01-gmail-accounts-import-settings.png
    │       ├── Figure-02-edit-display-name-dialog.png
    │       ├── Figure-03-composing-test-email.png
    │       ├── Figure-04-sent-folder-spoofed-name.png
    │       ├── Figure-05-second-inbox-received-email.png
    │       ├── Figure-06-show-original-menu.png
    │       ├── Figure-07-original-message-spf-dkim-dmarc.png
    │       └── Figure-08-raw-authentication-results-header.png
    │
    └── A4-SIEM-Evidence/                    # ✅ Complete
        ├── README.md                        # Dedicated README for Practical A4
        ├── A4-SIEM-Evidence-Report.docx      # Full academic report for Practical A4
        └── screenshots/                     # Evidence screenshots (Figures 1–24)
            ├── Figure-01-os-release-and-manager-status.png
            ├── Figure-02-wazuh-dashboard-service-status.png
            ├── Figure-03-wazuh-indexer-service-status.png
            ├── Figure-04a-wazuh-login-page-loading.png
            ├── Figure-04b-wazuh-login-form.png
            ├── Figure-05-wazuh-dashboard-overview.png
            ├── Figure-06-syscheck-fim-configuration.png
            ├── Figure-07-sca-configuration.png
            ├── Figure-08-ossec-log-initial-check.png
            ├── Figure-09-test-directory-created.png
            ├── Figure-10-config-backup-created-and-verified.png
            ├── Figure-11-nano-adding-fim-directory.png
            ├── Figure-12-verify-fim-directory-entry.png
            ├── Figure-13-restart-and-status-wazuh-manager.png
            ├── Figure-14-fim-realtime-startup-log.png
            ├── Figure-15-alert-file-added-rule-554.png
            ├── Figure-16-alert-file-modified-rule-550.png
            ├── Figure-17-alert-file-deleted-rule-553.png
            ├── Figure-18-sca-overall-score-api-response.png
            ├── Figure-19-sca-failed-check-36001-freevxfs.png
            ├── Figure-20-sca-failed-check-36002-jffs2.png
            ├── Figure-21-sca-failed-check-36003-hfs.png
            ├── Figure-22-sca-failed-check-36004-hfsplus.png
            ├── Figure-23-sca-failed-check-36005-squashfs.png
            └── Figure-24-sca-checks-collapsed-json-tree.png
```

---

## 6. Practical A1 — Phishing (Credential Harvester via SEToolkit)

### 6.1 Summary of Steps

1. **Verified SEToolkit installation** using `command -v setoolkit` and `dpkg -s set`.
2. **Launched SET** with `sudo setoolkit` and viewed the main menu.
3. Selected **`2) Website Attack Vectors`**, then **`3) Credential Harvester Attack Method`**.
4. Chose **`3) Custom Import`** to serve a locally prepared page instead of cloning a real site.
5. Configured the harvester with POST-back IP `127.0.0.1`.
6. Created a project folder (`~/cyber-training-portal`) and wrote a training-themed phishing landing page (`index.html`) using `nano`.
7. Previewed the page using Python's built-in `http.server` module.
8. Wrote a **custom Python capture server** (`server.py`) that logs the submitted username but **deliberately redacts and never stores the password**.
9. Ran the custom server, opened the page in Firefox, and submitted the demo form.
10. Captured terminal evidence showing the received `POST` request, the logged username, and the confirmation that no password was stored.

Full explanations, command-by-command breakdowns, and all 14 numbered figures are provided in [`Part-A-Social-Engineering/A1-Phishing/A1-Phishing-Report.docx`](./Part-A-Social-Engineering/A1-Phishing/A1-Phishing-Report.docx).

### 6.2 Results

- SET was successfully installed, launched, and navigated through to the Credential Harvester configuration.
- A working phishing-style landing page was built and rendered correctly in the browser.
- A simulated victim submission was correctly received and parsed server-side (`Username field: demo_student`).
- The password field was **never logged or stored**, confirmed both in the browser response ("Training submission received. No password was stored.") and the server terminal log ("Password field: [REDACTED]").

### 6.3 Ethical Note

This practical was conducted entirely on the local loopback interface with clearly labelled dummy data. The custom capture server was intentionally written to discard password input, demonstrating that the same technique used maliciously in real phishing attacks can — and should — be handled responsibly in an educational context. These techniques must never be used against real people, real websites, or outside an authorised lab/academic setting.

---

## 7. Practical A2 — Location Tracking (Geolocation Capture via Seeker + ngrok)

### 7.1 Summary of Steps

1. **Verified the Kali environment** (`ip -br addr`, `command -v seeker`, `git --version`, `python3 --version`) and confirmed Seeker was not yet installed.
2. **Installed Seeker** by cloning its GitHub repository and running `install.sh`.
3. **Launched Seeker** and selected the **Google Drive** decoy template, which started a local PHP server on port 8080.
4. **Installed and configured ngrok** (downloaded the Linux agent, extracted it, registered a personal authtoken).
5. **Started the ngrok tunnel** (`ngrok http 8080`), producing a public HTTPS URL forwarding to the local Seeker server.
6. **Opened the link in a second ("target") browser session**, which passed through ngrok's warning interstitial before reaching the decoy "Google Drive — Access Denied" page.
7. The browser's **geolocation permission prompt** appeared; on clicking **Allow**, Seeker captured GPS coordinates and a full device fingerprint.
8. The captured coordinates were plotted on **Google Maps**, resolving to a street-level location (±35 m) in Islamabad, Pakistan.

Full explanations, command-by-command breakdowns, the "Why This Works" analysis, and defensive recommendations are provided in [`Part-A-Social-Engineering/A2-Location-Tracking/A2-Location-Tracking-Report.docx`](./Part-A-Social-Engineering/A2-Location-Tracking/A2-Location-Tracking-Report.docx) and its dedicated [`README.md`](./Part-A-Social-Engineering/A2-Location-Tracking/README.md).

### 7.2 Results

- Seeker and ngrok were successfully installed, configured, and chained together to expose a local decoy page publicly.
- A simulated target granted location access, and Seeker captured precise GPS coordinates (accuracy ≈ 35 m) together with a device fingerprint (OS, CPU, RAM, browser, public IP).
- Device-fingerprint data was shown to be captured **even independently** of the location permission decision.

### 7.3 Important Security Note

The original A2 evidence screenshots contained a **live ngrok authtoken** and the trainee's **real account email address**. These have been **redacted in the `screenshots/` copies** in this repository (see Figures 8 and 9), but the original `.docx` report still contains the unredacted values, as it was left unmodified per instructions. **It is strongly recommended that the ngrok authtoken be rotated/revoked** before this report is shared or submitted more widely. See the A2 README's "Security Note" section for full details.

---

## 8. Practical A3 — Email Spoofing and Authentication Analysis

### 8.1 Summary of Steps

1. **Changed the Gmail display name** via Settings → Accounts and Import → Send mail as → edit info, setting the Name field to "IT Support Department" while leaving the real email address unchanged.
2. **Composed and sent a test email** to a second, personal Gmail account, with a subject/body that openly disclosed the educational purpose of the test.
3. **Confirmed the spoofed name** appeared correctly in the Sent folder.
4. **Located the message** in the receiving inbox, displayed under the sender name "IT Support Department".
5. Opened **"Show Original"** to access the full technical headers.
6. **Reviewed the authentication summary** — SPF, DKIM and DMARC all returned **PASS**.
7. **Examined the raw `Authentication-Results` header**, generated by Google's own receiving server.

Full explanations, the complete technical reasoning for why display-name spoofing survives authentication, and all 8 numbered figures are provided in [`Part-A-Social-Engineering/A3-Email-Spoofing-and-Analysis/A3-Email-Spoofing-and-Analysis-Report.docx`](./Part-A-Social-Engineering/A3-Email-Spoofing-and-Analysis/A3-Email-Spoofing-and-Analysis-Report.docx) and its dedicated [`README.md`](./Part-A-Social-Engineering/A3-Email-Spoofing-and-Analysis/README.md).

### 8.2 Results

| Mechanism | Result |
|---|---|
| SPF | PASS |
| DKIM | PASS |
| DMARC | PASS |

- The outgoing display name was successfully spoofed to "IT Support Department" while the real Gmail address remained unchanged.
- All three authentication mechanisms passed, because SPF, DKIM, and DMARC validate the email **domain**, not the human-readable display name.
- The `Authentication-Results` header was identified as the most reliable field for defenders, since it is generated by the receiving mail server rather than the sender.

### 8.3 Ethical Note

Both the sending and receiving mailboxes belonged to the trainee personally, and the test email's body openly disclosed its educational purpose. This was a controlled **display-name** spoofing demonstration using an authorised Gmail account — not an experiment forging an external domain or targeting a third party, which was intentionally out of scope.

---

## 9. Practical A4 — SIEM Evidence Collection with Wazuh (FIM and SCA)

This practical switches to the **defender's perspective**, using Wazuh (an open-source SIEM/XDR platform) already deployed on the Kali host.

### 9.1 Summary of Steps

1. **Verified the existing Wazuh deployment** — confirmed the OS (Kali 2026.2) and that `wazuh-manager`, `wazuh-dashboard`, and `wazuh-indexer` were all active, then logged into the Wazuh web dashboard.
2. **Reviewed the existing FIM and SCA configuration** in `/var/ossec/etc/ossec.conf`.
3. **Created a dedicated test directory** (`/home/kali/assig9-fim-lab`) and backed up the Wazuh configuration before editing it.
4. **Added a new real-time FIM directory entry**, verified it, and restarted `wazuh-manager`.
5. **Triggered and confirmed three FIM events**: file added (Rule 554), file modified (Rule 550), and file deleted (Rule 553) — all detected in real time with full hash evidence.
6. **Queried the Wazuh API** for an overall SCA score (46%, 84 passed / 97 failed / 9 invalid out of 190 checks against the CIS Distribution Independent Linux Benchmark) and inspected five individual failed checks (unused legacy filesystem drivers).

Full command-by-command detail and all 24 numbered figures are provided in [`Part-A-Social-Engineering/A4-SIEM-Evidence/A4-SIEM-Evidence-Report.docx`](./Part-A-Social-Engineering/A4-SIEM-Evidence/A4-SIEM-Evidence-Report.docx) and its dedicated [`README.md`](./Part-A-Social-Engineering/A4-SIEM-Evidence/README.md).

### 9.2 Results

| FIM Event | Rule ID | Severity |
|---|---|---|
| File added | 554 | Level 5 |
| File modified | 550 | Level 7 |
| File deleted | 553 | Level 7 |

- All three FIM events were correctly detected in real time on the local agent.
- SCA produced a quantifiable compliance score (46%) with specific, remediable findings.

### 9.3 Ethical Note

All activity was performed on the trainee's own, authorised Kali lab host, using a dedicated, disposable test directory. A configuration backup was taken before any edit. This practical demonstrates defensive monitoring only — it does not attack, deceive, or collect data from any other person or system.

---

## 10. A5 — Countermeasures Brief

A one-page synthesis brief sits alongside the four practicals, drawing a control and a "why it's rarely deployed" reason for each technique:

| Technique | Control | Core reason it's rarely deployed |
|---|---|---|
| A1 — Credential harvesting page | Phishing-resistant MFA (FIDO2/WebAuthn) | Hardware-key cost, legacy app incompatibility, rollout/support overhead |
| A2 — Location-tracking link | MDM-enforced "ask every time" geolocation + proxy blocking of tunnelling domains | Doesn't cover BYOD; blanket blocking breaks legitimate tunnelling use cases |
| A3 — Spoofed (display-name) email | DMARC enforced at p=reject | Requires a full sender inventory first; fear of blocking legitimate mail (fail-open bias) |
| A4 — Undetected intrusion | Host-based FIM/EDR feeding a 24/7-monitored SIEM/SOC | Alert volume outpaces small teams; 24/7 SOC staffing is costly and often cut first |

See [`A5-Countermeasures-Brief/A5-Countermeasures-Brief.docx`](./A5-Countermeasures-Brief/A5-Countermeasures-Brief.docx) for the full brief.

---

## 11. Conclusion

Together, these four practicals span both sides of a security engagement. Practicals A1–A3 demonstrate attacker-side social engineering techniques: **credential harvesting** through a fake login form (A1), **geolocation/device-fingerprint capture** through a fake file-sharing page combined with a public tunnel (A2), and **email display-name spoofing** that passes SPF/DKIM/DMARC despite a misleading sender name (A3). Practical A4 then switches to the defender's side, using a SIEM platform (Wazuh) to demonstrate **real-time file integrity monitoring** and **configuration-hardening assessment**. Taken together, the four practicals reinforce a consistent lesson: the techniques attackers use are often simple and accessible, which is exactly why layered defences — user awareness, permission hygiene, URL verification, credential/token hygiene, never trusting a display name alone, and continuous monitoring/auditing via a SIEM — are all necessary, complementary parts of a real security posture.

This completes **Part A** of the assignment, including the A5 countermeasures reflection.

---

## 12. References

**A1 — Phishing:**
- TrustedSec, *The Social-Engineer Toolkit (SET)*, GitHub: https://github.com/trustedsec/social-engineer-toolkit
- OWASP Foundation, *Phishing*: https://owasp.org/www-community/attacks/Phishing
- Python Software Foundation, *http.server — HTTP servers*: https://docs.python.org/3/library/http.server.html
- Kali Linux Tools Documentation, *setoolkit*: https://www.kali.org/tools/social-engineer-toolkit/

**A2 — Location Tracking:**
- thewhiteh4t, *Seeker*, GitHub: https://github.com/thewhiteh4t/seeker
- ngrok Inc., *ngrok documentation*: https://ngrok.com/docs
- MDN Web Docs, *Geolocation API*: https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API

**A3 — Email Spoofing and Analysis:**
- Google Workspace Admin Help, *Help prevent spoofing and phishing*: https://support.google.com/a/answer/2466580
- Google Workspace Admin Help, *Check email authentication (SPF, DKIM, DMARC)*: https://support.google.com/a/answer/174124
- dmarc.org, *DMARC Overview*: https://dmarc.org/overview/
- IETF, RFC 7208 (SPF): https://datatracker.ietf.org/doc/html/rfc7208
- IETF, RFC 6376 (DKIM): https://datatracker.ietf.org/doc/html/rfc6376

**A4 — SIEM Evidence:**
- Wazuh Inc., *Wazuh Documentation — File Integrity Monitoring*: https://documentation.wazuh.com/current/user-manual/capabilities/file-integrity/index.html
- Wazuh Inc., *Wazuh Documentation — Security Configuration Assessment*: https://documentation.wazuh.com/current/user-manual/capabilities/sec-config-assessment/index.html
- Wazuh Inc., *Wazuh API Reference*: https://documentation.wazuh.com/current/user-manual/api/reference.html
- Center for Internet Security (CIS), *CIS Benchmarks*: https://www.cisecurity.org/cis-benchmarks/
