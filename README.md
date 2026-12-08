# Mini-SOC: Log Pipeline & Detection Engineering

This project models a miniaturized Security Operations Center (**Mini-SOC**) to demonstrate end-to-end intrusion detection across a multi-stage web-to-host attack chain. Rather than isolating the web target inside a Linux container—which strips away native Windows endpoint telemetry—the lab pairs a **Windows 11 Pro** target environment with a **Kali Linux** attacker node and a centralized **Wazuh SIEM** server over an encrypted **Tailscale** mesh network.

---

## Team Roles & Responsibilities

| Role | Team Member | Core Responsibilities |
| :--- | :--- | :--- |
| **Target Infrastructure & Web Stack Lead** | Landon Worley | Built and maintained the Windows 11 Pro target VM, XAMPP stack (Apache/MySQL), DVWA deployment, OpenSSH server configuration, and Tailscale connectivity. |
| **Red Team & Attack Automation Lead** | Christian Brotko | Developed and executed `attack_chain.py` using `requests` and `paramiko` to automate reconnaissance, exploitation, remote execution, and persistence. |
| **Host Telemetry & Log Pipeline Lead** | Nicole | Configured Sysmon (`sysmon-modular`), PowerShell Script Block Logging (Event ID 4104), and the Windows Wazuh Agent (`ossec.conf`) for log forwarding and FIM. |
| **SIEM & Detection Engineering Lead** | Braeton Morris | Deployed the Wazuh Cloud Server and authored custom detection rules (`100101–100103` in `local_rules.xml`) mapped to the attack chain. |
| **SOC Analyst & Evaluation Lead** | Michael Larson | Conducted controlled benchmark runs, validated alert latency and true/false positive rates, and compiled evaluation metrics. |

---

## System Architecture

All three nodes communicate over a private **Tailscale** peer-to-peer mesh network (`100.x.x.x`), eliminating public port exposure and NAT/firewall friction across team members' machines.

```text
+-----------------------+        HTTP / SSH / SFTP         +-------------------------------+
|   Kali Linux VM       | -------------------------------> |   Windows 11 Pro Target VM    |
|  (Attacker Node)      |   DVWA Exploits & Payload Drop   |   - XAMPP (Apache / MySQL)    |
|   100.93.180.32       |                                  |   - DVWA (/dvwa/)             |
+-----------------------+                                  |   - OpenSSH Server (sshd)     |
                                                           |   - Sysmon64 + Wazuh Agent    |
                                                           |   100.116.182.91              |
                                                           +---------------+---------------+
                                                                           |
                                                             Sysmon, PowerShell, Apache,
                                                                & FIM Logs (Tailscale)
                                                                           |
                                                                           v
                                                           +-------------------------------+
                                                           |   Wazuh Cloud Server (SIEM)   |
                                                           |   - Wazuh Manager & Dashboard |
                                                           |   - Custom Rules (100101-103) |
                                                           |   100.87.233.48               |
                                                           +-------------------------------+
```

### 1. Tailscale Network
* **Encrypted Mesh:** Direct peer-to-peer WireGuard tunnels link every teammate's VM into a unified private subnet.
* **Stable Addressing:** Each host retains a deterministic `100.x.x.x` IP address regardless of underlying local Wi-Fi or NAT changes.

### 2. Web Server & Target Host (`Windows 11 Pro`)
* **Attack Surface:** Hosts **XAMPP** (Apache & MySQL) serving the **Damn Vulnerable Web Application (DVWA)** at `http://100.116.182.91/dvwa/` (set to `Low` security for baseline testing) alongside **OpenSSH Server** (`sshd`) for authenticated remote management.
* **Host Telemetry Collectors:**
  * **Sysmon (`Sysmon64`):** Deployed with the `sysmon-modular` configuration to record process creations (`Event ID 1`), file creations (`Event ID 11`), parent-child process trees, file hashes, and MITRE ATT&CK technique tags.
  * **PowerShell Logging:** Script Block Logging (`Event ID 4104`) and Module Logging enabled to capture full command payloads.
  * **Wazuh Agent (`ossec.conf`):** Forwards Sysmon Operational logs, PowerShell logs, Apache `access.log`, and real-time File Integrity Monitoring (**FIM**) events on `C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Startup` to the Wazuh server.

### 3. Wazuh SIEM Server
* **Log Aggregation & Filtering:** Collects incoming host and web server logs from the Windows target agent.
* **Custom Detection Rules (`local_rules.xml`):** Evaluates suspicious process trees and file writes (`Rules 100101–100103` alongside Wazuh FIM `Rule 554`) to generate real-time dashboard alerts.

### 4. Simulated Attack Chain (`attack_chain.py`)
Executed on demand from the **Kali Linux** attacker VM (`100.93.180.32`), `attack_chain.py` chains five stages using Python `requests` and `paramiko`:
1. **Session & CSRF Token Capture:** Authenticates to `/dvwa/login.php` and extracts the hidden `user_token`.
2. **SQL Injection:** Exploits `/dvwa/vulnerabilities/sqli/` using a `UNION SELECT` payload to dump DVWA database user credentials.
3. **OS Command Injection:** Exploits `/dvwa/vulnerabilities/exec/` (`127.0.0.1 ; whoami; hostname;`) to execute system discovery commands via `cmd.exe`.
4. **Remote PowerShell Execution:** Connects over SSH (`paramiko`) and runs `powershell.exe -Command Get-Process`.
5. **Startup Persistence:** Uploads `hack.sh` via SFTP into the all-users Windows Startup directory (`C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Startup\hack.sh`).

---

## Detection & MITRE ATT&CK Coverage

| Attack Stage | Telemetry Source | Event / Rule | MITRE ATT&CK Technique |
| :--- | :--- | :--- | :--- |
| **DVWA Login & SQLi** | Apache `access.log` | HTTP `200` / `302` URI audit trail | **T1190** – Exploit Public-Facing Application |
| **OS Command Injection** | Sysmon (`Event ID 1`) | `cmd.exe` spawning `whoami.exe` / `hostname.exe` | **T1033** – System Owner/User Discovery |
| **Remote PowerShell** | Sysmon (`Event ID 1`) & PS `4104` | `cmd.exe` wrapping `powershell.exe -Command Get-Process` | **T1059.001** – Command & Scripting Interpreter: PowerShell |
| **Startup Folder Drop** | Sysmon (`Event ID 11`) & Wazuh FIM | `sftp-server.exe` writing `hack.sh` (`Rule 554`) | **T1547.009** – Boot or Logon Autostart Execution |

---

## Running a Benchmark Trial

1. **Verify Baseline State (Windows 11 Target):**
   * Confirm `sshd`, `Sysmon64`, `WazuhSvc`, `httpd`, and `mysqld` are running and `tailscale status` shows all three nodes online.
   * Ensure `C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Startup\hack.sh` is removed prior to each trial so Wazuh FIM triggers a fresh file-creation alert.
   * Confirm DVWA is initialized and set to **Low** security at `http://100.116.182.91/dvwa/security.php`.
2. **Trigger Attack Chain (Kali Linux):**
   ```bash
   python3 attack_chain.py
   ```
3. **Verify Telemetry & Alerts:**
   * Inspect **Event Viewer** (`Microsoft-Windows-Sysmon/Operational`, Event IDs `1` and `11`) and `C:\xampp\apache\logs\access.log` on the target VM.
   * Review incoming alerts on the **Wazuh Dashboard** (`http://100.87.233.48`).
