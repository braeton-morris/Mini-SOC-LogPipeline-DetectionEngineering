# Mini-SOC-LogPipeline-DetectionEngineering
This project models a miniaturized Security Operations Center (**SOC**) for the purposes of demonstrating methods of intrusion detection. It consists of three components: a web server as a simulated target running the Damn Vulnerable Web Application (**DVWA**), a **Wazuh** server for log collection and threat detection, and a **simulated attack chain** run from a Kali Linux machine.

# Tailscale Network
Our team’s machines live on different networks and devices. Tailscale links them into one private network.
* Encrypted, direct peer-to-peer connection between devices.
* Each device gets a stable private IP protected with NATs and firewalls.

# Web Server (DVWA)
The web server hosts our attack surface, an intentionally vulnerable web application. Beyond this, it contains monitoring tools that help us detect a potential intrusion. These consist of:
* **Sysmon** to record Windows system activity.
* **Powershell Script Block Logging** 
* **Powershell Module Logging**
The events detected here are collected by the **Wazuh Agent** and sent to our **Wazuh** server.
# Wazuh Server
The Wazuh server collects and filters our logs, to detect potential attacks and intrusions.  It does this through the use of **detection rules**. These are preset rules that tell the Wazuh server to evaluate an event as suspicious and issue an alert.

# Simulated Attack Chain
The final piece is the simulated attack chain. This is a Python script run from a Kali Linux virtual machine that targets DVWA on the web server, and attempts to exploit multiple vulnerabilities. The automated attacks are:
* SQL Injection
* OS Command Injection
* Payload Staging
* User Account Persistence
