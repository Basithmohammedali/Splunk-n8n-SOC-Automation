# SOC Automation Lab — Splunk + n8n + Ollama + Slack

> **End-to-end Security Operations Center automation lab built on a single laptop using free tools.**

## Overview

This project demonstrates an end-to-end SOC detection and automated triage pipeline.

A failed Windows login is generated intentionally, collected by Splunk, detected using a custom SPL query, and forwarded to **n8n** through a webhook. n8n then sends the alert data to a **local Ollama LLM** for first-level triage and posts the resulting summary to **Slack**.

The goal of this project was to understand how SIEM detection, automation, local AI-assisted triage, and analyst notification can work together in a practical SOC workflow.

---

## Architecture

```text
┌──────────────────────┐
│    Windows Server    │
│                      │
│  Failed Login        │
│  Event ID 4625       │
└──────────┬───────────┘
           │
           │ Windows Event Logs
           ▼
┌──────────────────────┐
│        Splunk        │
│                      │
│ Log Collection       │
│ Detection / SPL      │
│ Alert Generation     │
└──────────┬───────────┘
           │
           │ Webhook
           ▼
┌──────────────────────┐
│         n8n          │
│                      │
│ Workflow             │
│ Orchestration        │
└──────────┬───────────┘
           │
           │ HTTP API
           ▼
┌──────────────────────┐
│       Ollama         │
│                      │
│ Local LLM            │
│ Alert Triage         │
└──────────┬───────────┘
           │
           │ Generated Summary
           ▼
┌──────────────────────┐
│        Slack         │
│                      │
│ SOC Alert            │
│ Notification         │
└──────────────────────┘
```

---

## Project Objectives

* Build a realistic SOC detection pipeline.
* Collect Windows security telemetry with Splunk.
* Detect failed authentication attempts.
* Automatically trigger an alert from Splunk.
* Integrate Splunk with n8n using a webhook.
* Perform local AI-assisted alert triage using Ollama.
* Send concise security notifications to Slack.
* Keep the entire environment self-hosted and suitable for a home lab.

---

## Lab Environment

| Component                  | Purpose                    |
| -------------------------- | -------------------------- |
| Windows Server 2019        | Attack target / log source |
| Ubuntu Server              | Splunk, n8n and Ollama     |
| Splunk Enterprise          | SIEM and detection         |
| Splunk Universal Forwarder | Windows log forwarding     |
| n8n                        | Workflow automation        |
| Ollama                     | Local LLM inference        |
| Phi-3 Mini                 | Local AI model             |
| Slack                      | SOC notification channel   |
| VirtualBox                 | Virtualization             |

### Hardware

The complete lab was designed to run on a laptop with:

* **16 GB RAM**
* Multi-core CPU
* Sufficient disk space for VMs and Splunk data
* VirtualBox

---

# Network Configuration

A VirtualBox NAT Network is used to allow the virtual machines and services to communicate.

Example:

```text
NAT Network: basi-soc
```

Example architecture:

```text
                Host Laptop
                     │
              VirtualBox NAT
                     │
          ┌──────────┴──────────┐
          │                     │
   Windows Server          Ubuntu Server
   Log Source              SOC Server
                              │
                ┌─────────────┼─────────────┐
                │             │             │
              Splunk         n8n          Ollama
                │             │             │
                └─────────────┴─────────────┘
                              │
                            Slack
```

---

# Installation

## 1. Create the Virtual Network

In VirtualBox:

```text
File → Preferences → Network → NAT Networks → Add
```

Create:

```text
Name: basi-soc
```

Attach the required VMs to this network.

---

# 2. Create the Virtual Machines

### Windows Server

Recommended lab configuration:

```text
OS: Windows Server 2019
RAM: 2 GB
CPU: 2 cores
Purpose: Log source / detection target
```

### Ubuntu Server

Recommended configuration:

```text
OS: Ubuntu Server
RAM: 10 GB
CPU: 4 cores
Purpose: Splunk + n8n + Ollama
```

> Resource requirements may need to be adjusted depending on the LLM model and Splunk workload.

---

# 3. Expand Ubuntu Disk Space

If the Ubuntu VM runs out of space, first check the LVM configuration:

```bash
sudo vgdisplay
```

Look for:

```text
Free PE / Size
```

If free space is available, extend the logical volume:

```bash
sudo lvextend -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
```

Then resize the filesystem:

```bash
sudo resize2fs /dev/ubuntu-vg/ubuntu-lv
```

Verify:

```bash
df -h
```

---

# 4. Install Splunk Enterprise

Download the appropriate Splunk Enterprise `.deb` package and install it:

```bash
wget -O splunk.deb "https://download.splunk.com/products/splunk/releases/<version>/linux/splunk-<version>-linux-amd64.deb"
```

Install:

```bash
sudo dpkg -i splunk.deb
```

Start Splunk:

```bash
sudo /opt/splunk/bin/splunk start --accept-license
```

Access the Splunk Web interface:

```text
http://<ubuntu-vm-ip>:8000
```

---

# 5. Configure Splunk Receiving

The Windows Universal Forwarder sends events to the Splunk server on:

```text
TCP/9997
```

Configure Splunk to listen for incoming forwarded data on port `9997`.

---

# 6. Install Splunk Universal Forwarder on Windows

Install the **Splunk Universal Forwarder** on the Windows Server VM.

Configure it to forward logs to:

```text
<ubuntu-vm-ip>:9997
```

The Universal Forwarder is responsible for collecting Windows Event Logs and sending them to Splunk.

---

# 7. Configure Windows Event Logs

Edit:

```text
C:\Program Files\SplunkUniversalForwarder\etc\system\local\inputs.conf
```

Example configuration:

```ini
[WinEventLog://Microsoft-Windows-Sysmon/Operational]
index = basi-soc
disabled = false
renderXml = true
source = XmlWinEventLog:Microsoft-Windows-Sysmon/Operational

[WinEventLog://Microsoft-Windows-Windows Defender/Operational]
index = basi-soc
disabled = false
source = Microsoft-Windows-Windows Defender/Operational
blacklist = 1151,1150,2000,1002,1001,1000

[WinEventLog://Microsoft-Windows-PowerShell/Operational]
index = basi-soc
disabled = false
source = Microsoft-Windows-PowerShell/Operational
blacklist = 4100,4105,4106,40961,40962,53504

[WinEventLog://Application]
index = basi-soc
disabled = false

[WinEventLog://Security]
index = basi-soc
disabled = false

[WinEventLog://System]
index = basi-soc
disabled = false

[WinEventLog://Microsoft-Windows-TerminalServices-LocalSessionManager/Operational]
index = basi-soc
disabled = false
```

If Sysmon is not installed, remove the Sysmon stanza.

Restart the forwarder:

```powershell
Restart-Service SplunkForwarder
```

Verify that events are arriving in Splunk:

```spl
index="basi-soc"
```

---

# 8. Install Docker

Install Docker Engine and the Docker Compose plugin:

```bash
sudo apt update
sudo apt install -y ca-certificates curl gnupg
```

Create the Docker keyring:

```bash
sudo install -m 0755 -d /etc/apt/keyrings
```

Add the Docker repository:

```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

sudo chmod a+r /etc/apt/keyrings/docker.gpg
```

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Install Docker:

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

---

# 9. Deploy n8n

Create the n8n directory:

```bash
mkdir -p ~/n8n
cd ~/n8n
```

Create `docker-compose.yml`:

```yaml
services:
  n8n:
    image: docker.n8n.io/n8nio/n8n
    restart: unless-stopped
    ports:
      - "5678:5678"
    environment:
      - N8N_HOST=0.0.0.0
      - N8N_PORT=5678
      - N8N_PROTOCOL=http
      - NODE_ENV=production
      - WEBHOOK_URL=http://<your-ubuntu-vm-ip>:5678/
      - GENERIC_TIMEZONE=Asia/Kolkata
    volumes:
      - n8n_data:/home/node/.n8n

volumes:
  n8n_data:
```

Start n8n:

```bash
docker compose up -d
```

n8n runs on:

```text
http://<ubuntu-vm-ip>:5678
```

If accessing it through VirtualBox NAT port forwarding, configure:

```text
Protocol: TCP
Host IP: 127.0.0.1
Host Port: 5678
Guest IP: <ubuntu-vm-ip>
Guest Port: 5678
```

Then access:

```text
http://127.0.0.1:5678
```

---

# 10. Install Ollama

Install Ollama:

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

Download the model:

```bash
ollama pull phi3:mini
```

Configure Ollama to accept connections from the n8n container:

```bash
sudo systemctl edit ollama.service
```

Add:

```ini
[Service]
Environment="OLLAMA_HOST=0.0.0.0:11434"
```

Reload and restart:

```bash
sudo systemctl daemon-reload
sudo systemctl restart ollama
```

Verify:

```bash
curl http://127.0.0.1:11434/api/tags
```

---

# 11. Connect n8n to Ollama

Find the Docker bridge gateway:

```bash
docker network inspect bridge | grep Gateway
```

Example:

```text
172.17.0.1
```

Test Ollama from the n8n container:

```bash
docker exec -it n8n-n8n-1 wget -qO- http://172.17.0.1:11434/api/tags
```

If the API responds with the installed models, n8n can communicate with Ollama.

---

# 12. Create the Splunk Detection

The detection focuses on Windows failed authentication events.

SPL:

```spl
index="basi-soc" EventCode=4625 LogName="Security"
```

### Why Event ID 4625?

Windows generates **Event ID 4625** when an account logon attempt fails.

For this lab, it provides a simple and realistic authentication-based detection scenario.

---

# 13. Configure the Splunk Alert

In Splunk:

```text
Save As → Alert
```

Configure:

```text
Title: Failed Login Detected
Permissions: Private
Alert Type: Scheduled
Cron: * * * * *
Time Range: All time
```

Trigger condition:

```text
Number of Results > 0
```

Trigger:

```text
Once
```

Add the webhook action and provide the **n8n Production Webhook URL**.

The resulting flow becomes:

```text
Windows Event 4625
        ↓
Splunk Detection
        ↓
Splunk Alert
        ↓
n8n Webhook
```

---

# 14. Configure Slack

Create a Slack application:

```text
https://api.slack.com/apps
```

Create:

```text
Create New App → From scratch
```

Example application name:

```text
BASI-SOC
```

Under:

```text
OAuth & Permissions
```

configure the required bot permissions.

Example scopes used during the lab:

```text
channels:join
channels:read
chat:write
files:read
im:read
mpim:read
reactions:read
reactions:write
usergroups:read
usergroups:write
```

Install the application into the Slack workspace.

Copy the:

```text
Bot User OAuth Token
```

The token begins with:

```text
xoxb-
```

> **Security:** Never commit Slack bot tokens, API keys, passwords, or other secrets to GitHub.

---

# 15. Add the Slack Bot to the Channel

Inside the target Slack channel:

```text
/invite @BASI-SOC
```

The bot must have access to the channel before n8n can send messages there.

---

# 16. Build the n8n Workflow

The n8n workflow contains three main stages:

```text
Webhook
   ↓
Ollama
   ↓
Slack
```

### Node 1 — Webhook

Create a Webhook node.

Configuration:

```text
HTTP Method: POST
```

Copy the **Production Webhook URL** and configure it as the Splunk alert action.

---

## Node 2 — Ollama

Use the Ollama **Message a Model** operation.

Example configuration:

```text
Resource: Text
Operation: Message a Model
Model: phi3:mini
Role: User
```

Prompt:

```text
You are a SOC analyst assistant. Write a short, factual Slack alert summary based only on the data below. Do not speculate about attack type, threat actors, or geolocation — only state what the data shows. Keep it under 60 words. End with one proportionate next step.

Alert name: {{ $json.body.search_name }}
Host: {{ $json.body.result.ComputerName }}
User: {{ $json.body.result.user }}
Source IP: {{ $json.body.result.src_ip }}
Event time: {{ $json.body.result._time }}
```

The purpose of this prompt is to keep the model focused on **evidence-based triage** rather than allowing it to invent additional context.

---

# 17. Slack Notification

Add a Slack **Send a Message** node.

Example message:

```text
🚨 SOC Alert Triage

{{ $('Message a model').item.json.content }}
```

The final message contains the AI-generated summary of the Splunk alert.

---

# 18. Activate the Workflow

Enable the n8n workflow:

```text
Workflow → Active
```

The complete automation is now:

```text
Failed Login
     ↓
Windows Security Event 4625
     ↓
Splunk
     ↓
SPL Detection
     ↓
Splunk Alert
     ↓
n8n Webhook
     ↓
Ollama / Phi-3 Mini
     ↓
AI Triage Summary
     ↓
Slack
```

---

# 19. Simulate the Detection

On the Windows Server VM, intentionally enter an incorrect password during a login attempt.

Windows should generate:

```text
Event ID: 4625
```

Search for the event in Splunk:

```spl
index="basi-soc" EventCode=4625
```

---

# 20. Validate the Pipeline

Once the failed login is generated, verify each stage.

### Windows

Confirm Event ID `4625` exists.

### Splunk

Confirm the event is indexed:

```spl
index="basi-soc" EventCode=4625
```

### Splunk Alert

Confirm the scheduled detection fires.

### n8n

Check the workflow execution history and verify that the webhook received the alert.

### Ollama

Confirm the local model generated a response.

### Slack

Confirm the final SOC notification appears in the configured channel.

---

# Example Alert Flow

```text
[Windows]
Failed Login

      ↓

[Security Event]
Event ID 4625

      ↓

[Splunk]
Detection Rule

      ↓

[Splunk Alert]
Webhook Trigger

      ↓

[n8n]
Workflow Orchestration

      ↓

[Ollama]
Local AI Triage

      ↓

[Slack]
SOC Notification
```

---

# Security Considerations

This project is designed as a **controlled home lab**.

Important security practices:

* Keep the lab isolated from production systems.
* Do not expose Splunk, n8n, Ollama, or Slack credentials directly to the Internet.
* Store API tokens and credentials outside Git.
* Do not commit `.env` files containing secrets.
* Use environment variables or n8n credentials for sensitive values.
* Use intentionally generated authentication failures only against systems you own or are authorized to test.

---

# What I Learned

This project helped me understand how different SOC components connect together instead of learning each tool in isolation.

### SIEM

Splunk can collect Windows telemetry and turn raw events into detections using SPL.

### Detection Engineering

A simple authentication event such as `4625` can become an automated security detection.

### SOAR / Automation

n8n can act as the glue between security products and communication platforms.

### AI-Assisted Triage

A local LLM can provide a first-pass summary while keeping the data-processing component inside the lab.

### Alert Delivery

Slack provides a practical interface for delivering detection results to analysts.

---

# Future Improvements

Possible next steps for this lab:

* Add brute-force detection based on repeated Event ID `4625` events.
* Add successful-login correlation using Event ID `4624`.
* Add MITRE ATT&CK mappings.
* Enrich source IP addresses with threat-intelligence services.
* Add alert severity classification.
* Integrate additional Windows telemetry.
* Add case management with TheHive.
* Add analyst acknowledgement and response workflows.
* Build dashboards for authentication activity.
* Add detection tuning to reduce false positives.
* Add multiple Windows endpoints.

---

# Technologies Used

```text
Splunk Enterprise
Splunk Universal Forwarder
Windows Server
Ubuntu Server
n8n
Ollama
Phi-3 Mini
Slack
Docker
VirtualBox
```

---

# Project Outcome

The final lab demonstrates a complete security automation lifecycle:

```text
DETECT
  ↓
ENRICH / TRIAGE
  ↓
AUTOMATE
  ↓
NOTIFY
```

A Windows authentication failure becomes a Splunk detection, the detection automatically triggers an n8n workflow, Ollama performs local first-level triage, and Slack delivers the resulting alert to the SOC notification channel.

This provides a practical foundation for expanding the lab into a larger home SOC environment with additional detections, threat intelligence, case management, and automated response.


## Screenshots

### 1. Splunk — Failed Login Detection

Splunk detecting Windows failed login events using Event ID `4625`.

![Splunk Failed Login Detection](images/01-splunk-failed-login-detection.png)


### 2. n8n — Alert Automation Workflow

n8n receiving the Splunk webhook, processing the alert with Ollama, and forwarding the generated summary to Slack.

![n8n Alert Automation Workflow](images/02-n8n-alert-automation-workflow.png)


### 3. Slack — Automated Alert Notification

Slack receiving the automated SOC alert generated by the n8n workflow.

![Slack Alert Notification](images/03-slack-alert-notification.png)



---

## Author

**Basith Mohammed Ali**

Cybersecurity | SOC | Penetration Testing

* GitHub: [Basithmohammedali](https://github.com/Basithmohammedali)
* Medium: [@basithmohammedali7](https://medium.com/@basithmohammedali7)

---

## Disclaimer

This project is intended for **educational and authorized security testing purposes only**.

All attacks and security events should be generated only within systems and environments that you own or have explicit permission to test.
