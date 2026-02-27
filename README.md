# Wi-Fi Deauther

[![Python](https://img.shields.io/badge/python-3.6+-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Educational](https://img.shields.io/badge/purpose-education-orange.svg)](README.md)

A command line utility for educational Wi-Fi network analysis and security testing. This tool demonstrates wireless network concepts and should **only** be used on networks you own or have explicit permission to test.

## ⚠️ Legal Disclaimer

This tool is for **educational purposes only**. Unauthorized use against networks you don't own is illegal. Users are responsible for complying with all applicable laws. The author assumes no liability for misuse.

## 🔧 Prerequisites

- Linux operating system (Ubuntu/Debian/Kali any of them are recommended)
- Python 3.6+
- Wireless adapter with monitor mode support
- Aircrack-ng suite

## 📦 Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/deauther.git
cd deauther

# Install system dependencies
sudo apt-get update
sudo apt-get install -y aircrack-ng

# Make main script executable
chmod +x deauther.py

# Optional: Install system-wide
sudo ln -s $(pwd)/deauther.py /usr/local/bin/deauther
