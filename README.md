<p align="left">
  <a href="https://github.com/barbaragarciaj444/fw-posture/releases/download/v1.0.0/fw-posture-setup.msi"><img src="https://shields.io" alt="PowerShell" /></a>
  <a href="https://github.com/barbaragarciaj444/fw-posture/releases/download/v1.0.0/fw-posture.ps1"><img src="https://shields.io" alt="Windows" /></a>
  <a href="LICENSE"><img src="https://shields.io" alt="License" /></a>
</p>

# fw-posture

**Zero-dependency host firewall posture & exposure auditor for Windows and Linux.**

`fw-posture` inspects local firewall configurations in strict read-only mode, helping administrators spot disabled network profiles, overly broad `Any`-source rules, and exposed administrative ports before they become an incident.

---

### Platform Support Matrix

| Operating System | Firewall Backend | Runtime | Privilege Level |
| :--- | :--- | :--- | :--- |
| **Windows 10 / 11 / Server** | Windows Defender Firewall | PowerShell 5.1+ | Standard User (Read) |
| **Ubuntu / Debian** | `ufw` / `iptables` | Python 3.9+ | `sudo` required |
| **RHEL / Rocky / Alma** | `nftables` / `firewalld` | Python 3.9+ | `sudo` required |

---

### Security Baseline Checklist

- [x] **Profile Enforcement** — confirms Domain, Private, and Public profiles are active.
- [x] **Default Inbound Policy** — verifies inbound traffic defaults to `Block` / `Drop`.
- [x] **Wildcard Source Detection** — flags rules accepting inbound connections from `0.0.0.0/0`, `::/0`, or `Any`.
- [x] **Sensitive Service Exposure** — audits public exposure on `SSH (22)`, `SMB (445)`, `RDP (3389)`, and `WinRM (5985/5986)`.
- [x] **Machine-Readable Export** — generates clean JSON reports for SIEM or compliance pipelines.

---

### Execution Guides

<details open>
<summary><b>Windows (PowerShell)</b></summary>
<br>

```powershell
# Clone repository
git clone https://github.com
cd fw-posture

# Run full posture check across all profiles
.\fw-posture.ps1 -Profile All

# Export findings to JSON
.\fw-posture.ps1 -Profile Public -ExportJson .\posture-report.json
```

</details>

<details>
<summary><b>Linux (Python 3)</b></summary>
<br>

```bash
# Clone repository
git clone https://github.com
cd fw-posture

# Inspect active rules and print summary table
sudo python3 fw_posture.py --format table

# Filter only high-severity warnings
sudo python3 fw_posture.py --severity high
```

</details>

---

### Sample Diagnostic Report

```text
====================================================================
 fw-posture v1.0.0 :: Host Firewall Posture Summary
====================================================================
 [PASS] FW-01 | Windows Firewall profiles (Domain/Private/Public) ON
 [PASS] FW-02 | Default inbound policy set to BLOCK
 [WARN] FW-03 | Rule "OpenSSH-Server-In-TCP" permits Any -> TCP/22
 [PASS] FW-04 | RDP (3389) and WinRM (5985) not exposed to Public
--------------------------------------------------------------------
 Findings: 1 Warning | 0 Critical | Mode: Read-Only
====================================================================
```

---

### Policy & Governance

- **Non-Destructive:** `fw-posture` never modifies firewall rules, registry keys, or network interfaces.
- **Security Reporting:** Review [SECURITY.md](SECURITY.md) for responsible disclosure procedures.
- **Licensing:** Distributed under the [MIT License](LICENSE).
