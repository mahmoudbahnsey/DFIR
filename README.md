# Incident Investigator

**Digital Forensics and Incident Response**

A desktop GUI application that runs on Kali Linux to investigate a simulated attack against a Metasploitable 2 target. It collects evidence over SSH, captures network traffic, reconstructs a timeline, and produces a full incident report in HTML and PDF â€” all from a single window.

---

## Overview

| Capability | Detail |
|---|---|
| **Evidence collection** | Volatile data first (RFC 3227): connections, processes, sessions â€” then system state, logs, file hashes |
| **Chain of custody** | Hash-chained JSONL log; every file sealed with SHA-256 at the moment of collection |
| **Network analysis** | Reads the PCAP with no external dependencies; detects port scans, brute force, vsftpd backdoor, reverse shells, and unexpected connections |
| **Log analysis** | Parses `auth.log`, vsftpd log, and Apache access log; correlates events by time and source IP |
| **Host comparison** | Diffs accounts, cron jobs, setuid programs, and file hashes against the pre-attack baseline |
| **MITRE ATT&CK** | Every finding is tagged (e.g. T1110, T1190, T1571) |
| **Report** | 12-section HTML + PDF report covering methodology, findings, timeline, IOCs, root cause, and recommendations |
| **Attack simulation** | Built-in lab attacks (port scan, web scan, vsftpd exploit, SSH brute force, backdoor account, SUID shell, cron job, listener) so there are real artifacts to investigate |
| **Live war room** | Real-time alert overlay drawn on a network map while capture is running |
| **Incident replay** | Re-play the finished investigation like a video; click any event to see the raw log line and its SHA-256 |

---

## Screenshots

> _Run the application and use **Attacks (lab) â†’ Run all attacks**, then **Finish steps 4â€“8**, then **Open report** to see all features._

---

## Requirements

| Requirement | Notes |
|---|---|
| Kali Linux (or any Debian/Ubuntu) | Tested on Kali 2024+ |
| Python 3.10+ | Included in Kali |
| `tcpdump` | Needs `sudo`; installed by `setup.sh` |
| `ssh` client | Installed by `setup.sh` |
| `python3-reportlab` _(optional)_ | PDF output; installed by `setup.sh` |
| Metasploitable 2 VM | Target for the lab exercise |

The target **must** be a private IPv4 address in an isolated Host-Only network. The application enforces this check and will refuse to touch any public address.

---

## Setup

Run once after cloning:

```bash
bash setup.sh
```

Then configure networking:

1. Put Kali and Metasploitable 2 on the same **Host-Only** network adapter.
2. Disable internet access on Metasploitable 2.
3. Take a **snapshot** of Metasploitable 2 before every exercise run.

---

## Usage

### Start the application

```bash
bash run.sh
```

> `sudo` is required only for `tcpdump`. Case files are handed back to your user on exit.

### Workflow (the eight sidebar steps)

| Step | Button | What it does |
|---|---|---|
| 1 | **Test connection** | SSH into the target as root via `sudo`, measures clock drift |
| 2 | **Take baseline** | Records open ports, accounts, cron, setuid programs, and file hashes _before_ the attack |
| 3 | **Start capture** | Starts `tcpdump` on the selected interface, filtered to the target IP |
| 4 | **Stop capture** | Stops `tcpdump` and seals the PCAP with SHA-256 |
| 5 | **Collect evidence** | Pulls volatile state and logs over SSH; nothing on the target is modified |
| 6 | **Verify integrity** | Checks every evidence file against its stored SHA-256 and validates the custody chain |
| 7 | **Analyse** | Rebuilds the timeline and derives findings from logs, PCAP, and baseline diffs |
| 8 | **Generate report** | Writes `Incident_Report_<CaseID>.html` (and `.pdf` if reportlab is installed) |

**Shortcut:** press **Finish steps 4 to 8** to run steps 4â€“8 in sequence after completing the attack simulation.

### Simulate an attack (Attacks tab)

1. Fill in the server IP and SSH credentials.
2. Click **Start capture** (step 3).
3. Open the **Attacks (lab)** tab.
4. Click **Run all attacks** â€” or choose a single attack from the dropdown and click **Run attack**.

Attacks performed, in order:

- Port scan (nmap or fallback connect scan)
- Web vulnerability scan (scanner User-Agent + SQLi, path traversal, XSS, command injection)
- vsftpd 2.3.4 backdoor exploit (CVE-2011-2523)
- SSH brute force (repeated failed logins)
- Backdoor root account (`useradd`)
- SUID root shell at `/tmp/rootsh`
- Malicious cron job
- Backdoor listener on port 1337

> All attack helpers check the target with `check_target()` first. Only private RFC-1918 addresses are accepted.

### Bonus features

**Live war room** â€” open it after starting the capture to see alerts appear in real time on a network map. Press **F11** for full screen.

**Incident replay** â€” after running the analysis (step 7), replay the incident frame by frame. Click any event to see the original log line and the SHA-256 of its evidence file. Use Space to pause, the speed button to change playback rate, and click the timeline bar to scrub.

---

## Project structure

```
.
â”œâ”€â”€ app.py                  # Main window (Tkinter)
â”œâ”€â”€ warroom.py              # Live war room and incident replay window
â”œâ”€â”€ finish.py               # CLI fallback: runs steps 4â€“8 without the GUI
â”œâ”€â”€ run.sh                  # Launch wrapper (adds sudo for tcpdump)
â”œâ”€â”€ setup.sh                # One-time dependency installer
â”œâ”€â”€ forensics/
â”‚   â”œâ”€â”€ case.py             # Case folder, evidence store, hash-chained custody log
â”‚   â”œâ”€â”€ collect.py          # SSH evidence collection and tcpdump capture
â”‚   â”œâ”€â”€ analyze.py          # Log parsing, network analysis, host diffing, findings
â”‚   â”œâ”€â”€ pcap.py             # Pure-Python pcap reader (no libpcap dependency)
â”‚   â”œâ”€â”€ live.py             # Real-time packet detector and replay model
â”‚   â”œâ”€â”€ attack.py           # Lab attack simulation helpers
â”‚   â””â”€â”€ report.py           # HTML and PDF report builder
â”œâ”€â”€ tests/
â”‚   â””â”€â”€ test_all.py         # 31 unit tests (no live network, no real case needed)
â”œâ”€â”€ cases/
â”‚   â””â”€â”€ <Case ID>/          # Created per investigation
â”‚       â”œâ”€â”€ case.json
â”‚       â”œâ”€â”€ custody.jsonl
â”‚       â”œâ”€â”€ analysis.json
â”‚       â”œâ”€â”€ Incident_Report_<ID>.html
â”‚       â””â”€â”€ evidence/
â”‚           â”œâ”€â”€ baseline/
â”‚           â”œâ”€â”€ volatile/
â”‚           â”œâ”€â”€ system/
â”‚           â”œâ”€â”€ logs/
â”‚           â””â”€â”€ network/
â””â”€â”€ vendor/                 # Bundled reportlab (PDF fallback)
```

---

## Running the self-tests

```bash
python3 -m pytest tests/ -v
```

Or use the **Run self-tests** button in the sidebar. The 31 tests use hand-crafted samples in a temporary directory and do not touch any real case or network interface.

---

## CLI fallback

If the GUI is unavailable or stuck, `finish.py` can complete an existing investigation from the terminal:

```bash
python3 finish.py IR-2026-001
```

It seals the capture if needed, collects host evidence (prompts for the SSH password), verifies integrity, runs the analysis, and writes the report.

---

## Deliverable mapping

| Project requirement | Where to find it |
|---|---|
| Simulated incident description | Report section 2 (enter in the Exercise tab) |
| Lab topology and affected systems | Report section 3 |
| Evidence collection plan / methodology | Report section 4 |
| Logs, artifacts and collection | Step 5 Â· Report appendix A |
| Evidence handling / chain of custody | Step 6 Â· Report appendix B |
| Prepared incident simulation | Attacks (lab) tab â†’ Run all attacks |
| Log and traffic analysis | Step 7 Â· Report sections 5 and 7 |
| Timeline | Report section 6 |
| Indicators of compromise | Report section 8 |
| Root cause and impact | Report section 9 |
| Recommendations | Report section 10 |

---

## Security notes

- The SSH password is kept in memory only and never written to disk or logged.
- Evidence files are made read-only (`chmod 444`) immediately after collection.
- The custody log is hash-chained: any modification to an entry or to an evidence file is detected by **Verify integrity**.
- Attack helpers only accept private RFC-1918 IPv4 addresses (enforced in `collect.check_target()`).

---

## Standards followed

- **NIST SP 800-86** â€” Guide to Integrating Forensic Techniques into Incident Response
- **NIST SP 800-61** â€” Computer Security Incident Handling Guide
- **ISO/IEC 27037** â€” Guidelines for identification, collection, acquisition and preservation of digital evidence
- **RFC 3227** â€” Guidelines for Evidence Collection and Archiving (order of volatility)
- **MITRE ATT&CK** â€” Technique tagging for every finding

---

## License

For educational use in the CET332 course laboratory only. All attack features are restricted to private lab addresses by design.

