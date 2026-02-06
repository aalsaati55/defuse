# Defuse - Malware Analysis & Mitigation Project

## Project Overview
This project demonstrates the complete lifecycle of malware analysis and mitigation in a controlled virtual environment. The analysis focuses on the `maltrack.exe` malware sample (Fynloski), including behavioral analysis, persistence identification, network communication analysis, and the development of a Python-based removal tool that successfully eradicates the malware.

## Table of Contents
1. [Environment Setup](#environment-setup)
2. [Malware Analysis](#malware-analysis)
3. [Removal Program](#removal-program)
4. [Mitigation Report](#mitigation-report)
5. [Remediation Recommendations](#remediation-recommendations)
6. [Ethical Considerations](#ethical-considerations)
7. [Conclusion](#conclusion)
8. [References](#references)

---

## Environment Setup

### Virtual Machine Configuration
- **Virtualization Software**: VMware Workstation
- **Operating System**: Windows 10 (64-bit)
- **RAM**: 4GB
- **CPU**: 4 cores
- **Disk**: 60GB
- **Network Configuration**: 
  - Phase 1 (Behavior Analysis): Host-Only (isolated)
  - Phase 2 (Network Analysis): NAT (temporary)

### Critical Snapshots Created
1. **Clean_Windows_10_Base**: Fresh Windows installation
2. **Malware_Staged_Not_Executed**: Tools downloaded, malware staged
3. **Ready_For_Analysis**: All tools installed, ready for execution

### Analysis Tools Installed
- **Sysinternals Suite**:
  - Process Monitor (Procmon.exe)
  - Process Explorer (procexp.exe)
  - Autoruns (autoruns.exe)
  - TCPView (Tcpview.exe)
- **Python 3.11.8** with `psutil` library
- **PowerShell** for string analysis

---

## Malware Analysis

### Initial Observations
Upon execution, the malware runs silently without any visible GUI. Process Explorer immediately revealed a new process `maltrack.exe` running in the background. The malware exhibited self-spawning behavior and continued running until manually terminated.

### Behavior Analysis

**Process Information:**
- **Process Name**: `maltrack.exe`
- **Process ID**: 6892 (initial), 6328 (subsequent execution)
- **Parent Process**: `mal-track.exe` (self-spawning)
- **Image Type**: x86 (32-bit)
- **Description**: "Remote Service Application"
- **Command Line**: `"C:\Users\Analyst\Documents\maltrack\maltrack.exe"`
- **Behavior**: Continuous background execution, no GUI, no respawn when killed

**Persistence Mechanisms:**
- **Registry Key**: `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run`
  - **Value Name**: `Mal-Track`
  - **Value Data**: `C:\Users\Analyst\Documents\maltrack\maltrack.exe`
- **Startup Folders**: None detected
- **Scheduled Tasks**: None detected
- **Services**: None detected

**File System Changes:**
- **Original Location**: `C:\Malware\Fynloski(ON VM ONLY)\mal-track\maltrack.exe`
- **Copied To**: `C:\Users\Analyst\Documents\maltrack\maltrack.exe`
- **Directory Created**: `C:\Users\Analyst\Documents\maltrack\`

**Network Activity:**
- **Attacker IP Address**: `127.0.0.1` (localhost/loopback)
- **Dynamic Analysis**: No external connections observed in TCPView
- **Static Analysis**: Binary contains hardcoded `127.0.0.1` references
- **Conclusion**: Training sample with no real C2 communication

### Analysis Walkthrough

#### Phase 1: Host-Only Network (Behavior Analysis)

**Step 1: Baseline Preparation**
- Created `C:\Analysis\` folder for logs
- Launched Process Monitor (capture OFF, display cleared)
- Opened Process Explorer
- Ran Autoruns and saved baseline to `C:\Analysis\autoruns_baseline.arn`
- Verified network isolation (Host-Only adapter)

**Step 2: Malware Execution**
- Extracted malware from `Fynloski(ON VM ONLY).zip`
- Enabled Process Monitor capture
- Executed `maltrack.exe`
- Immediately observed new process in Process Explorer

**Step 3: Process Analysis**
- Identified process name: `maltrack.exe` (PID 6892)
- Right-clicked process → Properties to view details
- Noted self-spawning behavior and file path
- Observed continuous background execution

**Step 4: Registry Analysis**
- Filtered Process Monitor for `maltrack.exe` activity
- Observed multiple `RegQueryKey` and `RegOpenKey` operations
- Opened Registry Editor (regedit)
- Navigated to `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`
- Confirmed `Mal-Track` entry with path to malware
- Verified in Autoruns under Logon tab

**Step 5: File System Analysis**
- Navigated to `C:\Users\Analyst\Documents\`
- Found newly created `maltrack` directory
- Confirmed malware copied itself to this location

#### Phase 2: NAT Network (Network Analysis)

**Step 6: Network Configuration**
- Reverted to `Ready_For_Analysis` snapshot
- Changed VM network adapter to NAT
- Powered on VM

**Step 7: Network Traffic Capture**
- Launched TCPView
- Re-executed malware
- Monitored for network connections
- Result: No external connections observed

**Step 8: Static Analysis**
- Opened PowerShell in VM
- Navigated to malware directory
- Executed: `Select-String -Path .\maltrack.exe -Pattern '\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}'`
- Found multiple references to `127.0.0.1`
- Conclusion: Localhost-only communication (training sample)

---

## Removal Program

### Program Functionality

The removal program (`malware_remover.py`) is a Python-based tool that systematically eradicates the malware through a four-step process:

1. **Process Termination**: Identifies and kills all `maltrack.exe` processes
2. **Persistence Removal**: Deletes the registry Run key entry
3. **Artifact Deletion**: Removes malware files and directories
4. **Endpoint Extraction**: Displays the attacker IP address (127.0.0.1)

Each step includes **verification** to confirm successful removal, displaying before/after status for transparency.

### Technical Implementation

**Language Used**: Python 3.11

**Dependencies**:
- `psutil`: Process management and termination
- `winreg`: Windows Registry manipulation
- `shutil`: Directory removal
- `os`: File system operations

**Key Features:**

1. **Admin Privilege Check**: Ensures script runs with administrator rights
2. **Process Enumeration**: Uses `psutil.process_iter()` to find malware processes
3. **Registry Verification**: Checks if Run key exists before and after removal
4. **Complete Directory Removal**: Uses `shutil.rmtree()` to delete entire malware folder
5. **Verification Output**: Displays True/False for each removal step
6. **Static Endpoint Display**: Shows attacker IP discovered through analysis

**Malware Configuration** (hardcoded from analysis):
```python
MALWARE_PROCESS_NAME = "maltrack.exe"
RUN_KEY_PATH = r"Software\Microsoft\Windows\CurrentVersion\Run"
RUN_VALUE_NAME = "Mal-Track"
MALWARE_MAIN_DIR = r"C:\Users\Analyst\Documents\maltrack"
ATTACKER_ENDPOINT = "127.0.0.1"
```

### Usage Instructions

**Prerequisites**:
- Python 3.x installed
- `psutil` library: `pip install psutil`
- Administrator privileges

**Execution**:
```powershell
# Open PowerShell as Administrator
cd C:\Tools
python malware_remover.py
```

**Expected Output**:
```
============================================================
DEFUSE - MALWARE REMOVAL TOOL (VM ONLY)
============================================================
[+] Admin privileges confirmed

[*] Starting removal...

[*] Killing process: maltrack.exe
[+] Found maltrack.exe (PID 1148) -> killing
[+] Process terminated

[*] Removing registry persistence (Run key)
[*] Run value exists before: True
[+] Deleted Run value: Mal-Track
[*] Run value exists after:  False

[*] Deleting malware artifacts
[*] Malware directory exists before: True
[+] Deleted folder: C:\Users\Analyst\Documents\maltrack
[*] Malware artifacts exist after: False

[*] Attacker / endpoint info
[+] Endpoint (static indicator): 127.0.0.1
[*] Note: 127.0.0.1 is loopback/localhost (training sample, no external C2 observed).

============================================================
[+] Removal finished
============================================================
Process killed: True
Persistence removed: True
Artifacts deleted: True
Endpoint/IP displayed: 127.0.0.1

Next: reboot VM and confirm Autoruns/Process Explorer show nothing.
```

**Verification Steps**:
1. Check Process Explorer - no `maltrack.exe` running
2. Check Autoruns - no `Mal-Track` entry
3. Check file system - `C:\Users\Analyst\Documents\maltrack\` deleted
4. Reboot VM - malware does not restart

---

## Mitigation Report

### Email Report

```
To: security@organization.com
From: AbdulMajeed AlSaati
Role: Malware Analyst
Subject: Malware Analysis Report: Successful Mitigation of maltrack.exe (Fynloski)
Date: February 6, 2026

Dear Security Team,

I am writing to report the successful analysis and complete mitigation of the maltrack.exe malware sample (Fynloski) identified during an educational malware analysis exercise conducted in a controlled virtual environment.

═══════════════════════════════════════════════════════════════════════════════

EXECUTIVE SUMMARY

Malware Name: maltrack.exe (Fynloski sample)
Classification: Training/Educational malware with registry-based persistence
Threat Level: Low (no external command-and-control observed; localhost-only endpoint)
Status: Successfully eradicated and verified

═══════════════════════════════════════════════════════════════════════════════

MALWARE BEHAVIOR ANALYSIS

The malware sample exhibits the following characteristics:

1. Execution Behavior:
   - Runs silently in the background without user interaction
   - Process name: maltrack.exe (x86, 32-bit)
   - Description: "Remote Service Application"
   - Does not respawn when terminated (relies on persistence mechanism)

2. File System Activity:
   - Copies itself from initial execution location to:
     C:\Users\Analyst\Documents\maltrack\maltrack.exe
   - Creates dedicated directory for persistence

3. Persistence Mechanism:
   - Registry Run key: HKCU\Software\Microsoft\Windows\CurrentVersion\Run
   - Value name: "Mal-Track"
   - Ensures automatic execution on user logon

4. Network Communication:
   - Static analysis revealed hardcoded endpoint: 127.0.0.1 (localhost)
   - Dynamic monitoring (TCPView): No external network connections observed
   - Conclusion: Training sample with loopback-only communication

═══════════════════════════════════════════════════════════════════════════════

ANALYSIS METHODOLOGY

Phase 1 - Isolated Behavior Analysis (Host-Only Network):
• Established baseline using Process Monitor, Process Explorer, and Autoruns
• Executed malware in controlled Windows 10 VM environment
• Monitored process creation, registry modifications, and file system changes
• Identified persistence mechanism through Autoruns and Registry Editor

Phase 2 - Network Analysis (NAT Configuration):
• Configured VM with NAT for network monitoring
• Utilized TCPView for real-time connection monitoring
• Performed static string analysis using PowerShell
• Confirmed localhost-only communication pattern

═══════════════════════════════════════════════════════════════════════════════

MITIGATION ACTIONS TAKEN

A Python-based removal tool (malware_remover.py) was developed and executed with the following results:

✓ Process Termination: maltrack.exe successfully killed (PID 1148)
✓ Persistence Removal: Registry Run key deleted and verified
✓ Artifact Deletion: Complete removal of malware directory
✓ Verification: All removal steps confirmed with before/after checks

Removal Tool Output:
- Process killed: True
- Persistence removed: True
- Artifacts deleted: True
- Endpoint/IP displayed: 127.0.0.1

═══════════════════════════════════════════════════════════════════════════════

VERIFICATION OF ERADICATION

Post-removal verification confirmed complete eradication:

Immediate Verification:
• Process Explorer: No maltrack.exe process detected
• Autoruns: No "Mal-Track" entry in Logon tab
• File System: C:\Users\Analyst\Documents\maltrack\ successfully removed
• Registry: Run key value confirmed deleted

Reboot Test:
• System rebooted successfully
• No malware process restart observed
• Autoruns scan remains clean
• System integrity maintained

Conclusion: Complete and verified eradication achieved.

═══════════════════════════════════════════════════════════════════════════════

ATTACKER INFORMATION

Endpoint Identified: 127.0.0.1 (localhost/loopback)

Analysis Context:
This malware sample is configured for training and educational purposes. The use of a loopback address (127.0.0.1) instead of an external IP confirms this is not an active threat with real command-and-control infrastructure. Dynamic network monitoring with TCPView confirmed no external connections were established during execution.

This finding is consistent with educational malware samples designed for safe analysis in controlled environments.

═══════════════════════════════════════════════════════════════════════════════

INDICATORS OF COMPROMISE (IOCs)

File Indicators:
• Process Name: maltrack.exe
• File Path: C:\Users\*\Documents\maltrack\maltrack.exe
• Description: "Remote Service Application"
• Image Type: x86 (32-bit)

Registry Indicators:
• Key: HKCU\Software\Microsoft\Windows\CurrentVersion\Run
• Value: Mal-Track
• Data: Path to malware executable

Behavioral Indicators:
• Silent execution without GUI
• Self-replication to user Documents folder
• Registry-based persistence
• Continuous background process execution

═══════════════════════════════════════════════════════════════════════════════

RECOMMENDATIONS

Immediate Actions:
1. Deploy endpoint detection and response (EDR) solutions with registry monitoring
2. Implement application whitelisting to prevent unauthorized executable execution
3. Monitor registry Run keys for unauthorized modifications
4. Restrict execution permissions from user-writable directories

Long-term Strategies:
1. Conduct regular security awareness training on malware prevention
2. Implement automated patch management for operating systems and applications
3. Deploy network segmentation to limit lateral movement
4. Establish regular system backup and recovery procedures
5. Utilize SIEM solutions for log correlation and threat detection

═══════════════════════════════════════════════════════════════════════════════

COMPLIANCE AND ETHICS

All analysis activities were conducted in accordance with ethical hacking best practices:
• Isolated virtual environment (VMware with Host-Only network)
• No real-world systems affected
• No malware distribution or unauthorized deployment
• Educational purpose within authorized program guidelines
• Complete documentation maintained for audit purposes

═══════════════════════════════════════════════════════════════════════════════

DOCUMENTATION AVAILABLE

Complete project documentation includes:
• Detailed analysis logs with timestamps and observations
• Removal tool source code (malware_remover.py)
• Step-by-step methodology and walkthrough
• Verification screenshots and evidence
• Ethical considerations and compliance documentation

All materials are available upon request for review or audit purposes.

═══════════════════════════════════════════════════════════════════════════════

Please feel free to reach out if you require additional information, clarification, or access to the complete analysis documentation.

Best regards,

AbdulMajeed AlSaati
Malware Analyst - Defuse Project
Reboot01 Cybersecurity Program
Date: February 6, 2026
```

---

## Remediation Recommendations

### Prevention Strategies

1. **Endpoint Protection**
   - Deploy robust antivirus/EDR solutions with real-time monitoring
   - Enable Windows Defender or enterprise-grade security software
   - Configure automatic threat detection and quarantine

2. **User Education**
   - Train users on phishing and social engineering tactics
   - Implement security awareness programs
   - Establish clear protocols for handling suspicious files

3. **Network Segmentation**
   - Isolate critical systems from general user networks
   - Implement VLANs and firewall rules
   - Restrict lateral movement capabilities

4. **Patch Management**
   - Keep operating systems and applications updated
   - Implement automated patch deployment
   - Prioritize critical security updates

5. **Application Whitelisting**
   - Control executable permissions using AppLocker or similar tools
   - Restrict execution from user-writable directories (e.g., Documents, Downloads)
   - Implement least privilege principles

6. **Registry Monitoring**
   - Monitor changes to Run keys and other persistence locations
   - Alert on unauthorized registry modifications
   - Use tools like Autoruns for regular audits

### Detection Strategies

1. **Registry Monitoring**
   - Monitor `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`
   - Monitor `HKLM\Software\Microsoft\Windows\CurrentVersion\Run`
   - Alert on new or modified entries

2. **Process Monitoring**
   - Track unusual process creation patterns
   - Monitor for processes running from user directories
   - Detect self-spawning or parent-child anomalies

3. **Network Monitoring**
   - Track unusual network connections
   - Monitor for connections to suspicious IPs
   - Implement network traffic analysis (NTA)

4. **File System Monitoring**
   - Monitor file creation in user directories
   - Track executable files in non-standard locations
   - Implement file integrity monitoring (FIM)

5. **SIEM Integration**
   - Correlate logs from multiple sources
   - Create detection rules for known IOCs
   - Implement automated alerting and response

### Specific IOCs for This Malware

**File Indicators:**
- Process name: `maltrack.exe`
- File path: `C:\Users\*\Documents\maltrack\maltrack.exe`
- Description: "Remote Service Application"

**Registry Indicators:**
- Key: `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`
- Value: `Mal-Track`

**Behavioral Indicators:**
- Silent execution without GUI
- Self-replication to Documents folder
- Registry-based persistence
- Continuous background process

---

## Ethical Considerations

### Ethical Hacking Report

**Importance of Controlled Environments:**

Malware analysis must be conducted in isolated virtual environments to prevent:
- **Host system infection**: Malware cannot escape the VM to infect the host machine
- **Network propagation**: Isolated networks prevent malware from spreading to other systems
- **Data exfiltration**: Network isolation prevents sensitive data theft
- **Unintended consequences**: Snapshots allow reverting to clean states

This project utilized:
- VMware virtualization with hardware isolation
- Host-Only network adapter for complete isolation during analysis
- Multiple snapshots for safe experimentation and recovery
- Disabled shared folders and drag-and-drop features

**Legal and Ethical Boundaries:**

Responsible malware analysis requires:
- **Educational purpose only**: This analysis was conducted for learning, not malicious intent
- **Controlled environment**: All activities confined to isolated VM
- **No distribution**: Malware samples not shared or distributed
- **No real-world deployment**: Tools and knowledge used only in authorized contexts
- **Proper authorization**: Analysis conducted within educational program guidelines

**Risks of Uncontrolled Execution:**

Executing malware outside controlled environments can result in:
- **System compromise**: Complete loss of system integrity and data
- **Data loss**: Ransomware or destructive payloads
- **Network infection**: Spreading to other systems on the network
- **Legal consequences**: Unauthorized access or damage to systems
- **Privacy violations**: Exposure of sensitive personal or organizational data
- **Financial impact**: Costs associated with remediation and recovery

**Responsible Disclosure:**

When discovering vulnerabilities or malware:
- **Report to appropriate authorities**: Security teams, vendors, or CERT organizations
- **Provide detailed documentation**: Include IOCs, behavior analysis, and mitigation steps
- **Allow time for remediation**: Give organizations time to patch before public disclosure
- **Follow disclosure policies**: Adhere to coordinated vulnerability disclosure practices
- **Protect sensitive information**: Avoid exposing victim data or exploitation details

**Project Compliance:**

This project adhered to ethical standards by:
- Using only provided educational malware samples
- Conducting all analysis in isolated virtual environments
- Not attempting to contact real C2 servers or external systems
- Documenting findings for educational and defensive purposes only
- Following responsible disclosure practices in reporting format

---

## Conclusion

This project successfully demonstrated the complete malware analysis and mitigation lifecycle:

**Key Achievements:**
1. ✅ Established secure, isolated analysis environment with proper VM configuration
2. ✅ Executed malware safely and monitored behavior using industry-standard tools
3. ✅ Identified all persistence mechanisms (registry Run key)
4. ✅ Discovered file system changes and malware replication behavior
5. ✅ Analyzed network communication patterns (localhost-only)
6. ✅ Developed functional Python removal tool with verification capabilities
7. ✅ Successfully eradicated malware with confirmed post-removal verification
8. ✅ Documented complete analysis process and findings

**Technical Skills Demonstrated:**
- Virtual machine configuration and snapshot management
- Windows process and registry analysis
- Network traffic monitoring and analysis
- Static and dynamic malware analysis techniques
- Python programming for security automation
- Windows API interaction (psutil, winreg)
- Systematic verification and testing methodologies

**Lessons Learned:**
- Importance of baseline establishment before malware execution
- Value of multiple analysis tools for comprehensive understanding
- Critical role of snapshots in iterative testing and development
- Necessity of verification steps in removal processes
- Significance of controlled environments in malware analysis
- Practical application of ethical hacking principles

**Real-World Applications:**
The skills and methodologies demonstrated in this project are directly applicable to:
- Incident response and malware remediation
- Security operations center (SOC) analysis
- Threat intelligence and IOC development
- Endpoint detection and response (EDR) rule creation
- Security tool development and automation

This project reinforces the importance of systematic, ethical, and thorough approaches to cybersecurity challenges.

---

## References

### Tools and Documentation
- [Sysinternals Suite](https://docs.microsoft.com/en-us/sysinternals/) - Microsoft
- [Process Monitor Documentation](https://docs.microsoft.com/en-us/sysinternals/downloads/procmon)
- [Process Explorer Documentation](https://docs.microsoft.com/en-us/sysinternals/downloads/process-explorer)
- [Autoruns Documentation](https://docs.microsoft.com/en-us/sysinternals/downloads/autoruns)
- [Python psutil Library](https://psutil.readthedocs.io/)
- [Windows Registry Documentation](https://docs.microsoft.com/en-us/windows/win32/sysinfo/registry)

### Malware Analysis Resources
- Practical Malware Analysis by Michael Sikorski and Andrew Honig
- The Art of Memory Forensics by Michael Hale Ligh et al.
- Windows Internals by Mark Russinovich and David Solomon

### Ethical Hacking Guidelines
- EC-Council Ethical Hacking Guidelines
- SANS Institute Security Resources
- OWASP Security Principles

### Project Resources
- Reboot01 Cybersecurity Program
- Defuse Project Specifications
- Educational Malware Sample: Fynloski (maltrack.exe)
