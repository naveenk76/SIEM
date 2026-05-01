# 🔐 SIEM Pro (Mini SIEM Dashboard in Python)

A real-time **Mini SIEM (Security Information and Event Management)** system built using Python and PyQt6.
This project simulates core SOC (Security Operations Center) functionalities including log ingestion, threat detection, alerting, storage, and visualization.

---

## 🚀 Features

* 📥 **Log Ingestion** – Reads and processes system logs from a file
* 🧠 **Threat Detection Engine** – Detects brute-force login attempts using regex
* ⚠️ **Alert Generation** – Generates structured alerts with severity classification
* 🗄️ **SQLite Database** – Stores alerts persistently
* 🔄 **Real-Time Monitoring** – Continuously scans logs using multithreading
* 📊 **Dashboard UI** – Displays total alerts and system status
* 🔍 **Search Functionality** – Filter alerts by IP
* 🎨 **Modern GUI** – Built with PyQt6 (dark theme)

---

## 🛠️ Tech Stack

* **Python 3**
* **PyQt6** – GUI framework
* **SQLite3** – Database
* **Regex (re module)** – Log parsing
* **Multithreading (QThread)** – Real-time monitoring

---

## 📦 Installation

```bash
git clone https://github.com/your-username/siem-pro.git
cd siem-pro
pip install PyQt6
```

---

## ▶️ Usage

1. Make sure `main.py` and `sample_logs.txt` are in the same folder
2. Run the application:

```bash
python main.py
```

3. The dashboard will open and start monitoring logs automatically

---

## 📄 Sample Log Format

Create a file named `sample_logs.txt`:

```txt
Failed password for invalid user admin from 192.168.1.10
Failed password for invalid user root from 192.168.1.10
Failed password for invalid user test from 192.168.1.10
```

---

## 🧠 How It Works

1. Logs are read from `sample_logs.txt`
2. Regex detects failed login attempts
3. IP-based thresholds identify brute-force attacks
4. Alerts are generated and stored in SQLite
5. GUI updates in real time with alerts and stats

---

## ⚠️ Detection Logic

* Detects repeated failed login attempts from the same IP
* If attempts ≥ threshold (default: 5), generates alert

Example:

```text
[High] Brute Force → 192.168.1.10 (6 attempts)
```

---

## 🖥️ UI Overview

### Dashboard Tab

* Total alerts count
* Refresh button

### Alerts Tab

* Live alert feed
* Search alerts by IP

---

## 📁 Project Structure (Single File Version)

```bash
main.py
sample_logs.txt
siem.db (auto-created)
```

---

## ⚠️ Limitations

* Uses simulated log file (not real system logs)
* Detection logic is basic (regex-based)
* Only brute-force detection implemented
* No external log sources or APIs

---

## 🔐 Ethical Use

This project is for:

* Learning cybersecurity concepts
* Demonstrating SIEM fundamentals
* Portfolio and educational purposes

🚫 Do not use on systems without permission.

---

## 🚀 Future Improvements

* 📊 Graphs (alert trends, severity charts)
* 📁 Export reports (PDF / JSON)
* 🌐 Web dashboard (Flask or Django)
* 🧠 Advanced detection rules (custom engine)
* 🔗 Multiple log sources (Windows/Linux logs)

---

## 👨‍💻 Author

**Naveen Kumar**
Aspiring SOC Analyst | Python Developer

---
