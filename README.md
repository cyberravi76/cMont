# System Activity Monitoring Tool (Digital Forensics Lab)

## Overview
This project is a Python-based system activity monitoring utility developed for digital forensics and cybersecurity laboratory environments.  
The tool records user interaction events and active application metadata to simulate endpoint activity monitoring during forensic investigations and security analysis.

The primary objective of this project is to demonstrate:
- User activity tracing
- Active process monitoring
- Timeline generation
- Endpoint behavioral logging
- Remote forensic log collection using Telegram API

This project can assist students and researchers in understanding how system activity artifacts may be collected and analyzed during:
- Incident response
- Threat hunting
- Insider activity investigations
- Malware behavior analysis
- Digital forensic examinations

---

# Features

- Monitors keyboard interaction events
- Tracks foreground (active) applications
- Generates timestamped forensic logs
- Stores activity in a local evidence file
- Periodically transfers logs to a remote monitoring channel
- Supports UTF-8 encoded forensic records
- Multi-threaded monitoring architecture

---

# Forensic Significance

The generated logs may help in:
- Reconstructing user activity timelines
- Identifying active processes during events
- Understanding interaction patterns
- Simulating endpoint telemetry collection
- Demonstrating behavioral evidence acquisition

Example forensic artifacts:
- Timestamped application usage
- User interaction sequences
- Session activity records

---

# Requirements

## Python Version
- Python 3.8 or higher

## Required Libraries

Install dependencies:

```bash
pip install psutil pynput requests pywin32
```

---

# Project Structure

```text
project/
│
├── monitor.py
├── activity_log.txt
└── README.md
```

---

# Configuration

Modify the following values inside the script:

```python
BOT_TOKEN = 'YOUR_BOT_TOKEN'
CHAT_ID = 'YOUR_CHAT_ID'
SEND_INTERVAL = 120
```

---

# Operational Workflow

## 1. Active Window Monitoring
The utility detects the currently focused application window using Windows API functions.

Modules used:
- `win32gui`
- `win32process`
- `psutil`

---

## 2. User Interaction Logging
Keyboard interaction events are captured and appended into a forensic activity log.

Example:

```text
[2026-05-11 10:15:00] Active App: chrome.exe
search query example
```

---

## 3. Evidence Log Storage
All collected activity is stored locally in:

```text
activity_log.txt
```

The log acts as a simulated forensic evidence artifact.

---

## 4. Remote Log Transmission
At fixed intervals, collected logs are transmitted to a Telegram bot endpoint for centralized monitoring and lab analysis.

Transmission method:
- Telegram Bot API
- HTTPS POST requests

---

# Running the Tool

Execute:

```bash
python monitor.py
```

Console output:

```text
Monitoring keystrokes + active app... Press CTRL+C to stop
```

---

# Stopping Monitoring

Terminate using:

```text
CTRL + C
```

---

# Libraries Used

| Library | Purpose |
|---|---|
| psutil | Process information retrieval |
| pynput | Keyboard event listener |
| requests | Remote communication |
| pywin32 | Windows API interaction |
| threading | Concurrent task execution |

---

# Educational Use Case

This project is designed for:
- Cybersecurity practical labs
- Digital forensics demonstrations
- Endpoint telemetry simulations
- Incident response training
- Malware analysis awareness

---

# Limitations

- Windows platform only
- Logs are not encrypted
- No evidence integrity hashing
- No retry mechanism for failed transfers
- May trigger antivirus/EDR alerts due to monitoring behavior

---

# Future Enhancements

- SHA256 evidence hashing
- Secure encrypted log storage
- Log integrity verification
- Event filtering
- Real-time forensic dashboard
- SIEM integration support

---

# Disclaimer

This project is intended strictly for:
- Educational purposes
- Authorized forensic laboratories
- Controlled cybersecurity environments

Unauthorized deployment or monitoring on systems without permission may violate legal and ethical standards.# cMont
Monitor the computerr system if any one is using with permission or without permissoin 
