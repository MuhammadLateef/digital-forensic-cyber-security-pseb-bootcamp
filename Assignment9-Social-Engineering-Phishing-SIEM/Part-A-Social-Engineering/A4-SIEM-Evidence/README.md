# A4 — SIEM Evidence Collection with Wazuh (FIM and SCA)

**Trainee:** Muhammad Latif
**Assessment:** Assignment A4 — SIEM Evidence
**Platform:** Wazuh (open-source SIEM/XDR)
**Host:** Kali GNU/Linux Rolling 2026.2
**Date:** 12 December 2026

---

## 1. Project Overview

This practical takes the **defender's perspective** of the lab. Using **Wazuh**, a free and open-source SIEM/XDR platform already deployed on the Kali host, it demonstrates two core blue-team capabilities:

- **File Integrity Monitoring (FIM)** — detecting when files in a monitored directory are added, modified, or deleted, in real time.
- **Security Configuration Assessment (SCA)** — auditing the host's configuration against the **CIS Distribution Independent Linux Benchmark v2.0.0** and producing a compliance score.

Unlike A1–A3, which simulate an attacker's techniques, A4 shows how a SIEM agent observes, records, and alerts on activity occurring on the very machine it protects.

---

## 2. Objectives

- Confirm that Wazuh (manager, indexer, dashboard) is correctly installed and running.
- Log in to the Wazuh web dashboard and review its default security modules.
- Review the existing FIM and SCA configuration.
- Safely back up the Wazuh configuration before making changes.
- Add a dedicated test directory to the FIM monitoring scope.
- Generate three FIM test events (added / modified / deleted) and verify Wazuh alerts on each.
- Retrieve and interpret an SCA compliance score via the Wazuh API, and examine specific failed checks.

---

## 3. Tools Used

| Tool / Component | Purpose |
|---|---|
| **Wazuh Manager** | Core engine — processes events, applies rules, generates alerts |
| **Wazuh Indexer** | Stores and indexes security data (OpenSearch-based) |
| **Wazuh Dashboard** | Web UI for visualising alerts, FIM, and SCA results |
| **Wazuh API / DevTools console** | Used to query SCA results directly (`GET /sca/...`) |
| **`ossec.conf`** | Main Wazuh agent/manager configuration file |
| **`ossec.log`** | Main Wazuh manager log, used to confirm module startup and scan completion |
| **`alerts.json`** | Wazuh's structured alert log, used to confirm each FIM event |

---

## 4. Requirements / Environment

- A working Wazuh deployment (manager + indexer + dashboard) — already installed in this lab
- `sudo` access on the Kali host to edit `/var/ossec/etc/ossec.conf` and read Wazuh logs
- A web browser to access the Wazuh dashboard and its DevTools (API Reference) console
- No internet access or external targets required — everything in this practical runs against the local host itself

---

## 5. Folder Structure

```
A4-SIEM-Evidence/
├── README.md                           # This file
├── A4-SIEM-Evidence-Report.pdf         # Full academic report
└── screenshots/                        # Evidence screenshots (Figures 1–24)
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

## 6. Practical Details (Summary)

**Part A — Verifying the existing setup:** confirmed the OS (Kali 2026.2) and that `wazuh-manager`, `wazuh-dashboard`, and `wazuh-indexer` were all `active (running)`; logged into the Wazuh dashboard at `192.168.100.113` and reviewed the Overview page; reviewed the existing `<syscheck>` (FIM) and `<sca>` configuration blocks in `ossec.conf`.

**Part B — Configuring a dedicated FIM test directory:** created `/home/kali/assig9-fim-lab`; backed up `ossec.conf`; added a new `<directories check_all="yes" realtime="yes">` entry for the test directory; verified the entry; restarted `wazuh-manager`; confirmed real-time FIM startup in `ossec.log`.

**Part C — Generating and verifying FIM alerts:**
| Test | Action | Rule ID | Description | Severity |
|---|---|---|---|---|
| 1 | Created `test-file.txt` | **554** | File added to the system. | Level 5 |
| 2 | Appended text to the file | **550** | Integrity checksum changed. | Level 7 |
| 3 | Deleted the file | **553** | File deleted. | Level 7 |

**Part D — Security Configuration Assessment (SCA):** queried `GET /sca/000?pretty=true` via the Wazuh API, retrieving an overall score of **46%** (84 passed / 97 failed / 9 invalid out of 190 checks) against the **CIS Distribution Independent Linux Benchmark v2.0.0**; inspected five individual failed checks (IDs 36001–36005), all related to disabling unused legacy filesystem drivers (FreeVXFS, JFFS2, HFS, HFSplus, SquashFS).

For full command-by-command detail and explanations of every screenshot, see **A4-SIEM-Evidence-Report.docx**.

---

## 7. Screenshots

All 24 referenced figures (25 image files, with Figure 4 split into two sub-images 4a/4b) are provided in the [`screenshots/`](./screenshots) folder, numbered to match the report.

---

## 8. Results

- Wazuh's manager, indexer, and dashboard were confirmed installed and running — no fresh installation was required.
- A new FIM-monitored directory was added and verified without disrupting the existing configuration (a backup was taken first).
- All three required FIM events (added, modified, deleted) were triggered and correctly detected in real time, each with the expected rule ID and severity.
- The file-modification alert specifically confirmed changes to the file's size and all three cryptographic hashes (MD5/SHA1/SHA256) — strong evidence the content genuinely changed.
- The SCA module produced a quantifiable, repeatable compliance score (46%) against a recognised industry benchmark, with specific, remediable findings.

---

## 9. Conclusion

This practical demonstrated two complementary SIEM capabilities: **real-time change detection** (FIM) and **proactive configuration auditing** (SCA). Together they illustrate how a SIEM platform like Wazuh moves beyond simple log collection to actively detect tampering and benchmark a system's hardening posture — the "detect" and "harden" pillars of a defensive security programme.

This completes **Practical A4** and, with it, all four parts of **Part A** of the assignment (A1 Phishing, A2 Location Tracking, A3 Email Spoofing and Analysis, and A4 SIEM Evidence).

---

## 10. References

- Wazuh Inc., *Wazuh Documentation — File Integrity Monitoring*: https://documentation.wazuh.com/current/user-manual/capabilities/file-integrity/index.html
- Wazuh Inc., *Wazuh Documentation — Security Configuration Assessment*: https://documentation.wazuh.com/current/user-manual/capabilities/sec-config-assessment/index.html
- Wazuh Inc., *Wazuh API Reference*: https://documentation.wazuh.com/current/user-manual/api/reference.html
- Center for Internet Security (CIS), *CIS Benchmarks*: https://www.cisecurity.org/cis-benchmarks/
