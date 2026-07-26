# 👁️ Oculus

<p align="center">
  <h3 align="center">Oculus Daemon</h3>
  <p align="center">
    <strong>A lightweight Host-based Intrusion Detection System (HIDS) & Malware Scanner for Debian/Ubuntu.</strong><br>
    <em>Silent. Lightweight. Always Watching.</em>
  </p>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8%2B-blue.svg" alt="Python">
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License">
  <img src="https://img.shields.io/badge/Platform-Debian%20%7C%20Ubuntu-red.svg" alt="Platform">
  <img src="https://img.shields.io/badge/Status-In%20Development-orange.svg" alt="Status">
</p>

---

# 👀 Overview

**Oculus** is an open-source **Host-based Intrusion Detection System (HIDS)** and **lightweight malware scanner** written in **Python**, specifically designed for **Debian** and **Ubuntu** systems.

Unlike traditional Endpoint Detection & Response (EDR) solutions that often consume significant system resources, Oculus focuses on providing **essential host monitoring** with an extremely small footprint.

Its name comes from the Latin word **"Oculus"** ("the eye"), symbolizing a daemon that silently observes the operating system, detects suspicious activities, and helps administrators identify indicators of compromise before they become critical.

Whether you're securing a home server, VPS, laboratory environment, or lightweight production infrastructure, Oculus aims to provide practical host monitoring without unnecessary complexity.

---

# ✨ Main Features

## 📂 Asynchronous File Integrity Monitoring (FIM)

Monitor critical system directories in real time:

- `/etc`
- `/bin`

Features include:

- Asynchronous monitoring
- File creation detection
- File modification detection
- File deletion detection
- Low-latency event processing
- Minimal CPU usage

---

## 🛡️ Malware Detection using YARA

Oculus integrates **YARA** rules to identify known malware patterns.

Capabilities include:

- Custom YARA rule support
- Recursive directory scanning
- Fast signature matching
- Easy rule management
- Extensible detection engine

---

## ⚙️ Advanced Process Inspection

Using Linux's `/proc` filesystem, Oculus performs behavioral inspection of running processes.

Detection examples include:

- Reverse shell activity
- Suspicious parent/child relationships
- Hidden or orphan processes
- Unusual executable paths
- Suspicious command-line arguments
- Process anomalies

---

## 🚀 Lightweight by Design

Oculus has been designed with simplicity and efficiency in mind.

Goals:

- Very low CPU consumption
- Low RAM footprint
- No heavy background services
- No external database
- No telemetry
- Fully local execution

Perfect for:

- Servers
- VPS
- Raspberry Pi
- Containers
- Homelabs

---

# 🏗️ Project Architecture

```text
Oculus/
├── core/
│   ├── fim.py
│   ├── yara_scanner.py
│   ├── process_monitor.py
│   ├── detector.py
│   └── logger.py
│
├── rules/
│   ├── malware.yar
│   └── custom/
│
├── config/
│   ├── config.yaml
│   └── whitelist.yaml
│
├── logs/
│
├── main.py
├── requirements.txt
├── LICENSE
└── README.md
```

---

# 📦 Installation

Clone the repository:

```bash
git clone https://github.com/<your-username>/oculus.git
```

Move into the project directory:

```bash
cd oculus
```

Create a Python virtual environment:

```bash
python3 -m venv venv
```

Activate it:

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

# 🚀 Usage

Run Oculus with administrative privileges:

```bash
sudo python3 main.py
```

Oculus will start monitoring configured directories, inspect running processes, and perform malware detection using the configured YARA rules.

---

# 🗺️ Roadmap

- [x] Initial project structure
- [x] Asynchronous File Integrity Monitoring
- [x] Process inspection via `/proc`
- [x] YARA integration
- [ ] Webhook alert notifications
- [ ] Native `systemd` service integration
- [ ] Optimized `inotify` backend
- [ ] JSON logging
- [ ] Syslog integration
- [ ] Email alerting
- [ ] Plugin architecture
- [ ] Scheduled full-system scans
- [ ] Configuration auto-reload
- [ ] Detection statistics dashboard

---

# 🤝 Contributing

Contributions are welcome.

If you would like to improve Oculus:

1. Fork the repository.
2. Create a new feature branch.
3. Commit your changes.
4. Submit a Pull Request.

Please ensure that:

- Code follows Python best practices.
- New features include documentation.
- Existing functionality remains compatible.
- Security-related changes are clearly documented.

Bug reports, feature requests, and discussions are always appreciated.

---

# 📜 License

This project is distributed under the **MIT License**.

You are free to use, modify, and distribute this software in accordance with the terms of the license.

See the `LICENSE` file for more information.

---

# ⚠️ Security Disclaimer

Oculus is intended to assist system administrators and security professionals in detecting suspicious activity on Linux hosts.

While it provides host monitoring and malware detection capabilities, **it does not guarantee complete protection against all threats**.

Always combine Oculus with good security practices, including:

- Regular system updates
- Principle of least privilege
- Firewall configuration
- Backup strategies
- Continuous security monitoring

The authors assume **no responsibility** for any damage, data loss, or security incident resulting from the use or misuse of this software.

---

<p align="center">
  <strong>👁️ Oculus — The Eye That Never Sleeps.</strong>
</p>
