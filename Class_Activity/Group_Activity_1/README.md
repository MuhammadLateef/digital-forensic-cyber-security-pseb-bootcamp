# Class Activity 1 — Digital Forensics & Cybersecurity Bootcamp (Classes 8–10)

## Contents

- `lab_report.docx` — final, polished report (submit this one; opens in Microsoft Word / Google Docs).
- `lab_report.pdf` — PDF render of the same report, for quick viewing/printing.
- `screenshots/` — every terminal/browser/Wireshark screenshot used as a figure in the report, extracted at full resolution from the original source files and named to match the task they illustrate (see mapping below).

## What was done to produce this report

The original submission existed as two separate files:

1. `Graded_Team_Activity_1__1_.pdf` — the complete write-up covering Part A (Class 8), Part B (Class 9), and Part C (Class 10).
2. `Steganography_using_Steghide.docx` — a separate, more detailed draft of the Setup step plus Part A Tasks 2–4 (Steganography, ZIP cracking, Crunch wordlist).

These were merged into a single report:

- **Deduplicated text:** the two sources described the same Part A tasks (Steganography, ZIP cracking, Crunch) in overlapping terms; the material was consolidated into one coherent, non-repetitive narrative per task, with improved grammar, consistent terminology, and explanatory text added around each result.
- **Deduplicated screenshots:** every image embedded in both source files was extracted and compared by checksum. One exact duplicate was found — the `sample.txt` creation screenshot had been embedded twice in the PDF (once correctly under ZIP-task Step 1, and once mistakenly reused under Step 2). It now appears only once, under Step 1; Step 2 is documented with its commands only, since no distinct screenshot of that step exists in the original material (no screenshot was invented to fill the gap).
- **Added missing content:** the DOCX file contained two genuine screenshots not present anywhere in the PDF (the `apt update` / tool-installation screenshot and the `mkdir ~/PartA_Assignment` screenshot). These were added as a new "Lab Environment Setup" section at the front of the report.
- **Preserved an original artifact exactly as captured:** the Steganography task's `secret.txt` screenshot shows a genuine typo ("anssewer") from the original terminal session. This was kept as-is (not silently corrected) and called out explicitly in the report text, since the final recovered message in the later screenshot reads correctly ("answer").
- All commands, terminal outputs, recovered credentials, IP addresses, and reported figures (e.g., `33000` lines, `56`-character onion address, frame counts) are reproduced exactly as they appeared in the source files — nothing was invented.

## Figure mapping (screenshots/ folder)

| File | Task | Shows |
|---|---|---|
| fig_setup_1.png | Setup | `apt update` + install steghide/john/zip/crunch |
| fig_setup_2.png | Setup | `mkdir ~/PartA_Assignment` + `pwd` |
| fig_a1_1.png | A1 Hydra | rockyou.txt check + `hydra -h` |
| fig_a1_2.png | A1 Hydra | Brute-force run, password recovered |
| fig_a2_1.png | A2 Steghide | `secret.txt` + cover.jpg creation |
| fig_a2_2.png | A2 Steghide | `steghide embed` result |
| fig_a2_3.png | A2 Steghide | `steghide extract` + recovered text |
| fig_a3_1.png | A3 ZIP | `sample.txt` creation |
| fig_a3_2.png | A3 ZIP | `ls /usr/share/wordlists/` |
| fig_a3_3.png | A3 ZIP | rockyou.txt.gz extraction + copy |
| fig_a3_4.png | A3 ZIP | `zip2john` hash extraction |
| fig_a3_5.png | A3 ZIP | `john --wordlist` crack result |
| fig_a3_6.png | A3 ZIP | `john --show` result |
| fig_a4_1.png | A4 Crunch | crunch install + help |
| fig_a4_2.png | A4 Crunch | wordlist generation command |
| fig_a4_3.png | A4 Crunch | `wc -l` count |
| fig_a4_4.png | A4 Crunch | `head` of wordlist |
| fig_a4_5.png | A4 Crunch | `tail` of wordlist |
| fig_b1_1.png – fig_b1_3.png | B1 Tor | Direct IP / Tor IP / IsTor confirmation |
| fig_b2_1.png, fig_b2_2.png | B2 Onion service | Hostname + Tor Browser view |
| fig_b3_1.png | B3 Proxychains | `proxychains4 curl` result |
| fig_c1_1.png, fig_c1_2.png | C1 Wireshark filters | GUI + tshark frame counts |
| fig_c2_1.png, fig_c2_2.png | C2 FTP brute force | Hydra run + Wireshark response codes |
| fig_c3_1.png, fig_c3_2.png | C3 ARP poisoning | Target ARP table + captured POST credentials |
| fig_c4_1.png, fig_c4_2.png | C4 Cookie theft | Extracted cookie + replayed session |

## Scope and ethics note

All exercises were performed against intentionally vulnerable, locally hosted training systems (DVWA and Metasploitable2) on an isolated lab network, as part of a supervised cybersecurity course. See the notice on the report's title page for the full statement.
