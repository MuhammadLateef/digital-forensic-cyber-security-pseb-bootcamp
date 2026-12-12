# A5 — Countermeasures Brief

**Trainee:** Muhammad Latif
**Assessment:** Assignment A5 — Countermeasures Brief
**Format:** One-page summary brief
**Date:** 12 December 2026

---

## 1. Overview

This is a one-page synthesis brief covering all four Part A practicals. For each of the four techniques demonstrated in **A1–A4**, it states the single control that would have prevented or detected it, and — since marks are weighted to this half — a substantive explanation of why organisations typically do not deploy that control in practice.

Unlike A1–A4, this deliverable has no practical steps or screenshots of its own: it is a reflective analysis drawing on the evidence and findings already documented in those four reports.

---

## 2. Folder Structure

```
A5-Countermeasures-Brief/
├── README.md                          # This file
└── A5-Countermeasures-Brief.docx       # The one-page brief
```

---

## 3. Contents Summary

| Technique | Control | Core reason it's rarely deployed |
|---|---|---|
| A1 — Credential harvesting page | Phishing-resistant MFA (FIDO2/WebAuthn) | Hardware-key cost, legacy app incompatibility, rollout/support overhead |
| A2 — Location-tracking link | MDM-enforced "ask every time" geolocation + proxy blocking of tunnelling domains | Doesn't cover BYOD; blanket blocking breaks legitimate tunnelling use cases |
| A3 — Spoofed (display-name) email | DMARC enforced at p=reject | Requires a full sender inventory first; fear of blocking legitimate mail (fail-open bias) |
| A4 — Undetected intrusion | Host-based FIM/EDR feeding a 24/7-monitored SIEM/SOC | Alert volume outpaces small teams; 24/7 SOC staffing is costly and often cut first |

See **A5-Countermeasures-Brief.docx** for the full reasoning behind each entry.

---

## 4. Conclusion

A consistent pattern emerges across all four entries: the technical control that would close each gap is generally well known and far from exotic, but each one carries a recurring cost, a compatibility gap, or an operational burden (staffing, inventory work, user friction, or legacy-system support) that organisations repeatedly deprioritise relative to other budget and engineering demands. This gap between "known good practice" and "what is actually funded and operated day to day" is the central theme of this brief.
