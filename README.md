# KeyLog-X // System Input Analytics ⚡

![Python](https://img.shields.io/badge/python-3.10%2B-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![GUI](https://img.shields.io/badge/UI-Tkinter-orange.svg)

**KeyLog-X** is a high-performance keystroke logging engine developed for educational purposes and security auditing. It features a modern "Cyber-Dark" GUI and dual-stream data persistence (JSON and TXT).

> [!WARNING]  
> **ETHICAL USE ONLY:** This project is created for educational purposes, system debugging, and security research. Unauthorized use of this tool to monitor others without their explicit consent is illegal and unethical.

## ✨ Features
- **Dual Logging:** Saves structured data in `.json` and raw text in `.txt`.
- **Threaded Execution:** The UI remains responsive while the logger runs in the background.
- **GUI Aesthetic:** Minimalist dark-mode interface built with Tkinter.
- **Session Control:** Initialize and terminate logging sessions with a single click.

## 🛠️ Tech Stack
- **Language:** Python 3.12
- **Input Monitoring:** `pynput`
- **GUI Framework:** `Tkinter`
- **Data Handling:** `json`, `threading`, `io`

## 🚀 Getting Started

### Prerequisites
Ensure you have Python installed. Then, install the required library:
```bash
pip install pynput