# Oops I dropped my artifacts! - Stealer simulator 
![cart](https://i.giphy.com/media/v1.Y2lkPTc5MGI3NjExcDhmd2E5NWZlbGd0MnZtZGNzZGZzbGE1Nmhkbjl2Y3BkYnk1cHdlMyZlcD12MV9naWZzX3NlYXJjaCZjdD1n/MDJ9IbxxvDUQM/giphy.gif)

## Overview
`Chimera`, is a **stealer emulator** written in C#. It is designed to mimic the typical behaviors of off the shelf stealer without causing actual harm. Its primary purpose is to serve as an training and testing tool for security analysts and Endpoint Detection and Response (EDR) systems. By simulating realistic malicious behaviors in a safe and controlled manner, it helps cybersecurity professionals understand malware tactics, improve detection capabilities, and validate security tools.

This simulator is **non-destructive**, meaning it does not encrypt real files, exfiltrate sensitive data, or damage systems. Instead, it uses safe operations like writing to temporary files and contacting `example.com` to emulate malware actions ethically.

The key objectives of the simulator are:
- **Training security analysts** to recognize and respond to malware behaviors, track operations, and cleanup a system.
- **Testing EDR systems** to ensure they can detect novel stealer threats.
- **Developing detection rules** based on simulated malicious activities.

---

## What It Is: Simulated Behaviors
The simulator replicates several Tactics, Techniques, and Procedures (TTPs) commonly used by real-world stealers. These behaviors are carefully crafted to trigger security tools and provide realistic training scenarios. Below are the key features it emulates:

### 1. Anti-Analysis Techniques
- **Sandbox Detection**: Checks for virtual machine processes (e.g., `vboxservice.exe`, `vmtoolsd.exe`) and exits if detected, mimicking malware that evades sandbox analysis.
- **Debugger Detection**: Uses `Debugger.IsAttached` to identify debugging attempts, simulating evasion from analysts.
- **Random Delays**: Introduces sleep intervals to bypass sandbox timeouts.

### 2. Persistence Mechanisms
- Simulates adding itself to the Windows Registry (`HKCU\Software\Microsoft\Windows\CurrentVersion\Run`) to ensure execution on startup, a common persistence tactic.

### 3. Data Exfiltration
- Pretends to send data to a Command and Control (C2) server via a fake HTTP POST request to `http://example.com/fake_c2_endpoint`, mimicking exfiltration without real network harm. Please adjust as you wish. 

### 4. File Encryption
- Creates a dummy file in the temporary directory and applies a mock XOR encryption, simulating evasion behavior without affecting real data.

### 5. Process Injection
- Opens a handle to a legitimate process (e.g., `notepad.exe`) with full access rights, mimicking code injection techniques used to hide malicious activity without actual injection.

### 6. Sensitive Data Collection
- **Clipboard Access**: Attempts to grab clipboard contents (safely truncated) to simulate data theft.
- **Browser Artifacts**: Scans for browser files (e.g., Chrome’s `Login Data`, `History`, Firefox profiles) to mimic credential harvesting.
- **File Scanning**: Searches directories like Desktop, Documents, Downloads, and Music for sensitive file names (e.g., `wallet.dat`, `Passwords.txt`).

### 7. Dynamic API Resolution
- Resolves the `Sleep` API using `GetModuleHandle` and `GetProcAddress`, a technique malware uses to avoid static detection.

### 8. String Obfuscation
- Decodes Base64-encoded strings at runtime (e.g., registry paths), simulating how malware hides key information.

---

## Purpose: Analyst Training and Beyond

### 1. Analyst Training
- **Understanding Malware**: Analysts can observe how malware evades detection, persists, and steals data, gaining hands-on experience with realistic scenarios.
- **Response Skills**: By analyzing the simulator’s actions, analysts practice identifying and mitigating threats, preparing them for real incidents.

### 2. EDR Testing
- **Detection Validation**: The simulator triggers EDR alerts with its behaviors, allowing teams to verify that their security tools detect stealer threats.
- **Rule Creation**: Analysts can use the simulator’s actions to craft detection rules, improving EDR effectiveness against similar malware without having to have an incident first.

### 3. Sandbox Evaluation
- Running the simulator in sandboxes (e.g., Any.Run) helps analysts study evasion techniques and assess sandbox limitations, enforcing the habit of going beyond the initial triaging.

---

## How It Can Be Used

### 1. Compile the Code
- Save the C# code as `chimera.cs`.
- Compile it using the .NET Framework’s C# compiler:
  ```cmd
  C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe /out:frostbite.exe frostbite.cs
  ```
- The code is compatible with C# 5, ensuring it works with older .NET versions.

### 2. Set Up a Controlled Environment
- **Virtual Machine (VM)**: Use VirtualBox or VMware to isolate the simulator from production systems.
- **Sandbox**: Test it in online platforms like Any.Run for automated analysis.
- **Dummy Data**: Add fake files (e.g., browser profiles, `Passwords.txt`) to simulate a realistic environment.

### 3. Execute and Observe
- **Run the Simulator**: Launch `chimera.exe` in the VM or sandbox, or introduce a custom loader/delivery method (malvertising, phishing, VBA, clickfix, etc).
- **Monitor EDR**: If an EDR tool is installed, watch for alerts (e.g., registry modifications, process access).
- **Review Logs**: The simulator outputs console logs (e.g., "Simulated C2 POST to: http://example.com/fake_c2_endpoint") for analysis.
- **Sandbox Reports**: In platforms like Any.Run, examine behavior reports for flagged actions.

### 4. Analyze and Improve
- **EDR Tuning**: Adjust detection rules based on triggered alerts to catch similar real-world threats.
- **Training Exercises**: Use the simulator in workshops to teach analysts how to investigate malware, collect forensics, track behaviour and actions, and clean up.

---

## Example  Scenario
Imagine a SOC team wants to test or sharpen their juniour analysts DFIR ability:
1. They compile `chimera.exe` and deploy it in a VM with dummy files or simulate a infection chain.
2. The simulator runs, attempting registry persistence, mock encryption, and fake C2 communication.
3. The EDR flags the registry write and process injection attempt, etc.
4. The analyst treats the alert as a real detection and conducts an IR with a report.
---



