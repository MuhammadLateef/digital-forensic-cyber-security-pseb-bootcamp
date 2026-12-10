# A2 — Location Tracking (Social-Engineering Based Geolocation Capture using Seeker)

**Trainee:** Muhammad Latif
**Assessment:** Assignment A2 — Location Tracking
**Tool used:** Seeker v1.3.1 ([github.com/thewhiteh4t/seeker](https://github.com/thewhiteh4t/seeker))
**Platform:** Kali Linux
**Tunnel service:** ngrok
**Date:** 10 December 2026

---

## 1. Project Overview

This practical demonstrates, in a controlled lab setting, how a social-engineering link combined with the browser's HTML5 Geolocation API can be used to obtain a target's approximate GPS coordinates and device fingerprint. The tool used is **Seeker**, which serves a convincing decoy web page (a fake Google Drive file-sharing/"request access" page) that silently asks the visitor's browser for permission to share its location while the decoy content is displayed.

The local Seeker server was exposed to a second ("target") browser session using **ngrok**, a tunnelling service that generates a temporary public HTTPS URL forwarding to the local machine.

> **Scope and ethics:** This technique only works if the target explicitly grants the browser's location permission. It was tested here **only against the student's own second browser session**, never against a third party. Tracking another person's location without consent is illegal in most jurisdictions and is strictly outside the scope of this lab.

---

## 2. Objectives

- Understand how the HTML5 Geolocation API can be abused through a social-engineering pretext.
- Install and configure **Seeker** on Kali Linux.
- Use **ngrok** to expose a local web server to a simulated external target.
- Capture and interpret GPS coordinates and device-fingerprint data returned once permission is granted.
- Identify why the technique works and what defensive controls mitigate it.
- Practise secure handling of sensitive evidence (API tokens, account identifiers) before sharing a report.

---

## 3. Tools Used

| Tool | Purpose |
|---|---|
| **Kali Linux** | Base operating system |
| **Seeker v1.3.1** | Serves the decoy page and requests/captures browser geolocation + device fingerprint |
| **ngrok** | Creates a public HTTPS tunnel to Seeker's local PHP server (port 8080) |
| **Git** | Used to clone the Seeker repository from GitHub |
| **Python 3 / PHP** | Runtime dependencies installed by Seeker's `install.sh` |
| **Firefox (two sessions)** | One session represents the attacker's control terminal view; a second session represents the target visiting the link |
| **Google Maps** | Used to plot and verify the captured coordinates |

---

## 4. Requirements / Environment

- Kali Linux with internet access (for cloning Seeker and downloading ngrok)
- `git`, `python3`, and `pip` available
- A free [ngrok](https://ngrok.com) account and personal authtoken
- A second browser session/device to act as the "target" (own device only — see Ethics note above)

---

## 5. Folder Structure

```
A2-Location-Tracking/
├── README.md                              # This file
├── A2-Location-Tracking-Report.docx        # Full academic report (as submitted by the trainee)
└── screenshots/                            # Evidence screenshots (Figures 1–14)
    ├── Figure-01-kali-environment-check.png
    ├── Figure-02-seeker-clone-and-install.png
    ├── Figure-03-seeker-template-menu.png
    ├── Figure-04-google-drive-template-php-server.png
    ├── Figure-05-searching-ngrok-website.png
    ├── Figure-06-ngrok-quickstart-linux-download.png
    ├── Figure-07-ngrok-archive-extracted.png
    ├── Figure-08-ngrok-authtoken-registered-masked.png   # redacted copy — see Security Note
    ├── Figure-09-ngrok-tunnel-online.png                 # redacted copy — see Security Note
    ├── Figure-10-ngrok-warning-interstitial.jpg
    ├── Figure-11-decoy-google-drive-access-denied.jpg
    ├── Figure-12-geolocation-permission-prompt.jpg
    ├── Figure-13-seeker-terminal-output-coordinates.png
    └── Figure-14-coordinates-on-google-maps.png
```

---

## 6. Practical Details (Summary)

1. **Environment check** — verified host IP (`ip -br addr`), confirmed Seeker was not yet installed, and confirmed Git/Python versions. *(Figure 1)*
2. **Installed Seeker** — `git clone` the repository, then ran `install.sh`, which installed all PHP/Python dependencies. *(Figure 2)*
3. **Launched Seeker** (`python3 seeker.py`) and selected the **Google Drive** decoy template from the menu. *(Figures 3–4)*
4. Seeker started a local PHP server on port **8080**, reachable only inside the lab machine at this point.
5. **Installed and configured ngrok**: downloaded the Linux agent, extracted it to `/usr/local/bin`, and registered a personal authtoken. *(Figures 5–8)*
6. **Started the ngrok tunnel** (`ngrok http 8080`), producing a public HTTPS forwarding URL to `localhost:8080`. *(Figure 9)*
7. **Delivered the link** to a second ("target") browser session, which first saw ngrok's free-tier warning interstitial, then the decoy "Google Drive — Access Denied / Request Access" page. *(Figures 10–11)*
8. The browser's native **geolocation permission prompt** appeared over the decoy page. *(Figure 12)*
9. On clicking **Allow**, Seeker captured the GPS coordinates and a full device fingerprint (OS, CPU, RAM, browser, public IP), logging the result to `results.csv`. *(Figure 13)*
10. The captured coordinates were plotted on **Google Maps**, resolving to a street-level location (±35 m) in Islamabad, Pakistan. *(Figure 14)*

For the full step-by-step write-up — including every command, detailed interpretation of each figure, the "Why This Works" analysis, and defensive recommendations — see **A2-Location-Tracking-Report.docx**.

---

## 7. Screenshots

All 14 referenced figures are provided in the [`screenshots/`](./screenshots) folder, numbered to match the report. See the **Security Note** below regarding Figures 8 and 9.

---

## 8. Results

- Seeker was successfully installed, launched, and configured with the Google Drive decoy template.
- ngrok successfully tunnelled the local decoy page to a public HTTPS URL.
- The simulated target's browser granted location access, and Seeker captured:
  - **GPS coordinates:** latitude `33.649460516073354`, longitude `72.97700316569569`, accuracy ≈ 35 m
  - **Device fingerprint:** macOS, 8 CPU cores, 32 GB RAM, Chrome 159, public IP address
- The result was saved locally to `/home/kali/seeker/db/results.csv` and independently verified by plotting the coordinates in Google Maps.
- Device-fingerprint data was shown to be collected **regardless** of whether location permission is granted, which is itself a notable finding.

---

## 9. Security Note — Please Read Before Sharing This Report

The original screenshots captured during this practical contained two **live, personally identifying values**:

- **Figure 8** showed the trainee's real **ngrok authtoken** in plain text.
- **Figure 9** showed the trainee's real **ngrok account email address**.

The report's own "Security Observations and Hygiene" section (Section 7) already flags both items and recommends they be treated as secrets. In the copies of Figures 8 and 9 placed in this `screenshots/` folder, **the token and email have been redacted (blacked out)** as a precaution, since this folder may be shared or submitted more widely. The original `.docx` report (`A2-Location-Tracking-Report.docx`) was left exactly as provided and **still contains the unredacted values**, per your instruction not to modify it — **it is strongly recommended that you rotate/revoke that ngrok authtoken from your ngrok dashboard** before this report is distributed or submitted anywhere beyond your instructor, and consider redacting the `.docx` copy as well if it will be shared further.

---

## 10. Conclusion

This exercise reproduced, end to end, a realistic location-phishing chain: installing Seeker, selecting a convincing decoy template, exposing it publicly through ngrok, and capturing both GPS coordinates and a device fingerprint once the target granted permission. It also surfaced two practical lessons: ngrok's own interstitial warning is a real (if easily dismissed) defensive control, and live secrets such as authentication tokens must be scrubbed before a report is shared — a lesson reinforced directly by this project's own evidence screenshots.

---

## 11. References

- thewhiteh4t, *Seeker*, GitHub: https://github.com/thewhiteh4t/seeker
- ngrok Inc., *ngrok documentation*: https://ngrok.com/docs
- MDN Web Docs, *Geolocation API*: https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API
