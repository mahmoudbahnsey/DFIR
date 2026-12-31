 # Incident Investigator

### Digital Forensics & Incident Response Platform

**A Python-based desktop application for investigating simulated cyber incidents, collecting digital evidence, verifying evidence integrity, and reconstructing attack timelines.**

Incident Investigator is a desktop DFIR application built with Python and Tkinter, designed to support practical digital forensics and incident response investigations in an isolated cybersecurity laboratory.

The application connects to a Metasploitable 2 target over SSH, captures network traffic, collects system artifacts, analyzes logs, identifies suspicious activity, and generates structured investigation reports in HTML and PDF formats.

It brings the essential stages of a digital forensic investigation into one interface — from evidence acquisition and preservation to analysis, timeline reconstruction, and reporting.

> **Project:** CET332 – Digital Forensics and Incident Investigation  
> **Platform:** Kali Linux  
> **Target:** Metasploitable 2  
> **Language:** Python 3

---

## Key Features

| Feature | Description |
|---|---|
| **Automated Evidence Collection** | Collects volatile information first, followed by system information, authentication logs, and file hashes, following the order-of-volatility principle. |
| **Evidence Integrity Verification** | Calculates SHA-256 hashes for collected evidence and detects unauthorized modifications. |
| **Chain of Custody** | Maintains a hash-chained JSONL custody log to preserve an auditable record of evidence handling. |
| **Network Forensics** | Analyzes PCAP files to identify suspicious connections, scanning activity, brute-force patterns, and other network indicators. |
| **Log Analysis** | Parses authentication, FTP, and Apache logs and correlates relevant events by timestamp and source IP. |
| **Host Baseline Comparison** | Compares system state before and after an incident, including accounts, scheduled tasks, SUID programs, and file hashes. |
| **MITRE ATT&CK Mapping** | Associates identified findings with relevant MITRE ATT&CK technique identifiers. |
| **Incident Timeline** | Reconstructs investigation events using collected logs and network evidence. |
| **Automated Reporting** | Generates structured HTML and PDF reports containing findings, evidence references, timelines, IOCs, and recommendations. |
| **Attack Simulation** | Provides controlled laboratory attack scenarios to generate artifacts for forensic investigation. |
| **Live War Room** | Displays real-time network activity and investigation alerts during packet capture. |
| **Incident Replay** | Replays analyzed events and allows investigators to inspect original log entries and associated evidence hashes. |

---

## Application Screenshots

Screenshots will be added here to demonstrate the application's interface and major investigation features.

Suggested screenshots:

- Main investigation dashboard
- Evidence collection interface
- Attack simulation tab
- Live War Room
- Incident Timeline and Replay
- Final HTML/PDF investigation report

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.10+ | Core application and analysis logic |
| Tkinter | Desktop graphical user interface |
| SSH | Remote evidence collection |
| tcpdump | Network traffic capture |
| PCAP | Network evidence storage and analysis |
| SHA-256 | Evidence integrity verification |
| ReportLab | PDF report generation |
| HTML/CSS | Investigation report presentation |
| pytest | Automated testing |
| MITRE ATT&CK | Threat technique classification |

---

## System Requirements

- Kali Linux (recommended), Debian, or Ubuntu.
- Python 3.10 or later.
- `tcpdump`.
- OpenSSH client.
- Tkinter.
- Pillow.
- Metasploitable 2 virtual machine.
- An isolated Host-Only virtual network.

**Important:** The application is designed for private IPv4 laboratory targets. Private IP addressing alone does not guarantee network isolation. Configure the virtual network as Host-Only and ensure the target cannot access external networks.

---

## Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/mahmoudbahnsey/DFIR.git
cd DFIR
```

### 2. Install Dependencies

Run the setup script:

```bash
bash setup.sh
```

The script installs the required system packages and prepares the application launcher.

### 3. Configure the Laboratory

Before starting an investigation:

1. Configure Kali Linux and Metasploitable 2 to use the same Host-Only network.
2. Disable external network access for the target.
3. Verify that the target is reachable from the investigator machine.
4. Take a clean VM snapshot before each exercise.
5. Use a separate investigation Case ID for every experiment.

### 4. Launch the Application

```bash
bash run.sh
```

Root privileges are requested by the launcher for packet capture operations that require elevated permissions.

---

## Investigation Workflow

The application provides an eight-step investigation workflow.

| Step | Operation | Description |
|---|---|---|
| 1 | **Test Connection** | Establishes an SSH connection and checks target connectivity and clock difference. |
| 2 | **Take Baseline** | Records the initial system state before the simulated incident. |
| 3 | **Start Capture** | Starts packet capture using tcpdump on the selected interface. |
| 4 | **Stop Capture** | Stops packet capture and seals the resulting PCAP evidence. |
| 5 | **Collect Evidence** | Acquires volatile information, system artifacts, and relevant logs over SSH. |
| 6 | **Verify Integrity** | Validates evidence hashes and the chain-of-custody records. |
| 7 | **Analyze** | Correlates logs, network traffic, and baseline differences to identify suspicious activity. |
| 8 | **Generate Report** | Produces a structured investigation report in HTML and PDF formats where PDF support is available. |

**Workflow shortcut:** The application provides a **Finish Steps 4–8** option to complete the remaining investigation stages after the laboratory exercise.

---

## Laboratory Attack Simulation

The project includes controlled attack simulation features to generate realistic artifacts for forensic analysis.

Available scenarios include:

- Network port scanning.
- Web vulnerability scanning.
- vsftpd 2.3.4 backdoor simulation.
- SSH brute-force simulation.
- Unauthorized account creation.
- SUID permission modification.
- Scheduled task manipulation.
- Unexpected network listener simulation.

### Simulation Procedure

1. Configure the target IP and SSH credentials.
2. Start network capture.
3. Open the **Attacks (lab)** tab.
4. Select an individual scenario or use **Run All Attacks**.
5. Complete the evidence collection and analysis workflow.
6. Review the resulting findings and investigation report.

> **Safety restriction:** Attack simulation features are intended exclusively for authorized, isolated laboratory environments. Never run them against public IP addresses, production systems, or systems without explicit authorization.

---

## Bonus Features

### Live War Room

The Live War Room provides a real-time visualization of network activity while packet capture is running.

It displays investigation alerts on a network map and provides a dedicated monitoring interface.

- Real-time packet monitoring.
- Suspicious activity alerts.
- Network activity visualization.
- Full-screen mode using F11.

### Incident Replay

Incident Replay allows investigators to review the reconstructed incident timeline after analysis.

Features include:

- Frame-by-frame event playback.
- Event selection and inspection.
- Original log-line inspection.
- Associated evidence SHA-256 references.
- Playback speed controls.
- Timeline navigation and scrubbing.
- Pause and resume controls.

---

## Project Structure

```text
DFIR/
│
├── app.py                  # Main Tkinter application
├── warroom.py              # Live War Room and Incident Replay
├── finish.py               # Command-line investigation fallback
├── run.sh                  # Application launcher
├── setup.sh                # Dependency installation script
│
├── forensics/
│   ├── __init__.py
│   ├── case.py              # Case management and chain of custody
│   ├── collect.py           # SSH evidence collection and packet capture
│   ├── analyze.py           # Log analysis and host comparison
│   ├── pcap.py              # Pure-Python PCAP reader
│   ├── live.py              # Live detection and replay engine
│   ├── attack.py            # Laboratory attack simulation
│   ├── report.py            # HTML and PDF report generation
│   └── askpass.sh           # SSH authentication helper
│
├── tests/
│   └── test_all.py          # Automated unit tests
│
├── vendor/                  # Bundled third-party dependencies
│
├── cases/                   # Local investigation data (not committed)
│
├── .gitignore
└── README.md
```

---

## Running Automated Tests

The project includes **31 automated unit tests** covering the main investigation components.

Run the test suite using:

```bash
python3 -m pytest tests/ -v
```

The tests use controlled sample data and temporary directories to validate application behavior without requiring a live investigation target or real network capture.

### Test Coverage

| Component | Tested Functionality |
|---|---|
| Chain of Custody | Hash validation, tampering detection, evidence preservation |
| Evidence Collection | Collection workflow, target validation, password handling |
| Forensic Analysis | Log parsing, network rules, host comparison, event correlation |
| Live Monitoring | Alert detection, normal traffic handling, incident replay |
| Reporting | Report sections, evidence handling, HTML escaping |
| Attack Simulation | Target restrictions, simulation behavior, validation |

**Latest local test result:** 31 passed.

---

## Command-Line Fallback

The project also provides a CLI fallback for completing an existing investigation without using the graphical interface.

Example:

```bash
python3 finish.py IR-2026-001
```

The command-line workflow can complete the remaining investigation stages, including evidence collection, integrity verification, analysis, and report generation.

---

## Investigation Deliverables

The application supports the major deliverables of the CET332 Digital Forensics project.

| Project Requirement | Application Component |
|---|---|
| Simulated incident description | Exercise tab and Report Section 2 |
| Laboratory topology and affected systems | Report Section 3 |
| Evidence collection methodology | Report Section 4 |
| Collected logs and artifacts | Collection workflow and Appendix A |
| Evidence preservation and custody | Integrity verification and Appendix B |
| Simulated incident execution | Attacks (lab) tab |
| Network and log analysis | Analysis workflow and Report Sections 5 and 7 |
| Incident timeline reconstruction | Timeline and Report Section 6 |
| Indicators of Compromise | Report Section 8 |
| Root cause and impact assessment | Report Section 9 |
| Recommendations | Report Section 10 |

---

## Security & Evidence Handling

Evidence preservation and investigation integrity are central to this project.

The application incorporates the following security-related measures:

- SSH credentials are intended to remain in application memory rather than being stored in investigation files.
- Evidence files are protected against accidental modification using read-only permissions after collection.
- SHA-256 hashes are used to verify evidence integrity.
- A hash-chained custody log helps detect unauthorized changes to recorded custody entries.
- Attack simulation includes private IPv4 target validation.
- Investigation data is organized by Case ID to help prevent evidence from different investigations from being mixed.

**Operational note:** These controls support forensic evidence handling but do not replace secure laboratory configuration, independent evidence preservation, or formal chain-of-custody procedures.

---

## Standards & References

The project is informed by established digital forensics and incident response references:

- **NIST SP 800-86** – Guide to Integrating Forensic Techniques into Incident Response.
- **NIST SP 800-61** – Computer Security Incident Handling Guide.
- **ISO/IEC 27037** – Guidelines for identification, collection, acquisition, and preservation of digital evidence.
- **RFC 3227** – Guidelines for Evidence Collection and Archiving.
- **MITRE ATT&CK** – Knowledge base of adversary tactics and techniques.

---

## Educational Use

This project was developed for educational and laboratory purposes as part of the CET332 Digital Forensics and Incident Investigation course.

All attack simulation activities must be restricted to authorized, isolated laboratory environments.

**This section describes the intended educational use of the project; it is not a formal open-source software license.**

---

## Author

**Incident Investigator – Digital Forensics & Incident Response**

Developed as an academic cybersecurity project focused on practical digital forensic investigation, evidence integrity, incident analysis, and reporting.
