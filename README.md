# 🧬 byovd-guard

**Real-time Windows defensive monitor built to detect, audit, and block Bring Your Own Vulnerable Driver (BYOVD) attacks.**

[![Download PS1](https://shields.io)](https://github.com/hilligy262/byovd-guard/releases/download/v1.0.0/install.ps1)
[![Download MSI](https://shields.io)](https://github.com/hilligy262/byovd-guard/releases/download/v1.0.0/byovd-guard-x64.msi)
[![Release](https://shields.io)](https://github.com/hilligy262/byovd-guard/releases)

---

## 🛡️ Overview

Threat actors routinely abuse legitimate, signed third-party kernel drivers with known vulnerabilities (**BYOVD**) to escalate privileges or blind EDR agents. `byovd-guard` watches driver load activity in real time and validates `.sys` binaries against known vulnerable driver hashes and signer metadata.

## ✨ Capabilities

| Capability | Details |
| :--- | :--- |
| 👁️ **Live Driver Telemetry** | Tracks kernel driver load events immediately as `.sys` images map into memory. |
| 🔏 **Hash & Signer Checks** | Verifies SHA-256 hashes and Authenticode certificates against curated blocklists. |
| 🧪 **Safe Audit Mode** | `--audit` logs suspicious driver loads without disrupting production workloads. |
| 📋 **Windows Event Log** | Writes structured security alerts directly to Windows Event Viewer for SIEM collection. |

## 📁 Project Structure

```text
byovd-guard/
├── src/
│   ├── main.c          # Service & CLI controller
│   ├── watcher.c       # Kernel driver load event listener
│   └── verifier.c      # SHA-256 & Authenticode signature checker
├── signatures/
│   └── vulnerable_drivers.json
├── CMakeLists.txt
└── README.md
