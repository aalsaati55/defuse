# Malware Analysis Log

## Date: February 5-6, 2026
## Analyst: Malware Analysis - Defuse Project
## Malware Sample: maltrack.exe (Fynloski)

---

## Pre-Execution Baseline

### System State Before Malware
- [x] Snapshot created: `Ready_For_Analysis`
- [x] Process Monitor running (capture OFF, cleared)
- [x] Process Explorer opened
- [x] Autoruns baseline saved to `C:\Analysis\autoruns_baseline.arn`
- [x] Network set to Host-Only (isolated)
- [x] Analysis folder created: `C:\Analysis\`

---

## Execution Phase

### Phase 1: Host-Only Network (Behavior Analysis)
**Time**: February 5, 2026, ~6:30 PM
**Action**: Extracted and executed maltrack.exe from `C:\Malware\Fynloski(ON VM ONLY)\mal-track\`

### Immediate Observations:
- **New process created**: `maltrack.exe` (PID 6892, later 6328)
- **Parent process**: Self-spawning behavior observed
- **Visible behavior**: No GUI, runs silently in background
- **Process persistence**: Continues running until manually terminated

### Phase 2: NAT Network (Network Analysis)
**Time**: February 5, 2026, ~6:30 PM
**Action**: Re-executed malware with NAT network enabled
**Network monitoring**: TCPView active

### Network Observations:
- **No external connections observed** in TCPView
- **Static analysis**: Binary contains hardcoded IP `127.0.0.1` (localhost)
- **Conclusion**: Training sample with no real C2 communication

---

## Detailed Findings

### Process Analysis

**Process Name**: `maltrack.exe`
**Process ID**: 6892 (initial), 6328 (subsequent)
**Parent Process**: `mal-track.exe` (self-spawning)
**Image Type**: x86 (32-bit)
**Description**: "Remote Service Application"
**Command Line**: `"C:\Users\Analyst\Documents\maltrack\maltrack.exe"`
**Working Directory**: `C:\Users\Desktop\Malware\Fynloski(ON VM ONLY)\mal-track\`

**Behavior**:
- Process runs continuously in background
- No visible windows or user interaction
- Does not respawn when killed (relies on registry persistence)
- Copies itself to Documents folder on execution

### Registry Analysis

**Persistence Mechanism Identified**:

**Location**: `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run`
**Value Name**: `Mal-Track`
**Value Type**: `REG_SZ`
**Value Data**: `C:\Users\Analyst\Documents\maltrack\maltrack.exe`

**Process Monitor Observations**:
- Multiple `RegQueryKey` operations on `HKCR\WOW6432Node\CLSID\` (COM class queries)
- Multiple `RegOpenKey` operations on `HKCU\Software\Classes\` (user class registrations)
- Registry Run key created for automatic startup on user logon

**Verification**:
- Confirmed in Autoruns under Logon tab
- Entry shows "Remote Service Application" description
- Publisher: (Not Verified)

### Network Analysis

**Dynamic Analysis (TCPView)**:
- No external network connections observed
- No entries for `maltrack.exe` in TCPView during execution
- Only system processes (`svchost.exe`) showed network activity

**Static Analysis (String Search)**:
- PowerShell command: `Select-String -Path .\maltrack.exe -Pattern '\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}'`
- **Result**: Multiple references to `127.0.0.1` (localhost/loopback)

**Attacker Endpoint**: `127.0.0.1`
**Conclusion**: This is a training/testing malware sample configured for local communication only. No real external command & control (C2) server communication.

### File System Changes

**Original Location**:
- `C:\Malware\Fynloski(ON VM ONLY)\mal-track\maltrack.exe` (initial execution)

**Files Created**:
- `C:\Users\Analyst\Documents\maltrack\` (directory created)
- `C:\Users\Analyst\Documents\maltrack\maltrack.exe` (malware copy)

**File Operations** (Process Monitor):
- `CreateFile` operations to create maltrack directory
- `WriteFile` operations to copy executable
- File remains persistent until manually deleted

---

## Persistence Mechanisms Identified

### 1. Registry Run Key (PRIMARY PERSISTENCE)
**Location**: `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`
**Value Name**: `Mal-Track`
**Value Data**: `C:\Users\Analyst\Documents\maltrack\maltrack.exe`
**Purpose**: Ensures malware executes automatically on user logon
**Verification**: Confirmed in Autoruns and Registry Editor

### 2. Startup Folders
**Status**: None detected

### 3. Scheduled Tasks
**Status**: None detected

### 4. Services
**Status**: None detected

**Conclusion**: Malware relies solely on registry Run key for persistence. No additional persistence mechanisms observed.

---

## Indicators of Compromise (IOCs)

### File Indicators
- **Process Name**: `maltrack.exe`
- **File Path**: `C:\Users\Analyst\Documents\maltrack\maltrack.exe`
- **Original Path**: `C:\Malware\Fynloski(ON VM ONLY)\mal-track\maltrack.exe`
- **Description**: "Remote Service Application"
- **Image Type**: x86 (32-bit)

### Network Indicators
- **IP Address**: `127.0.0.1` (localhost - training sample)
- **Ports**: None observed
- **Domains**: None

### Registry Indicators
- **Key**: `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`
- **Value**: `Mal-Track`
- **Data**: Path to malware executable

### Behavioral Indicators
- Silent execution (no GUI)
- Self-replication to Documents folder
- Registry-based persistence
- Continuous background process

---

## Removal and Verification

### Removal Program Execution
**Tool**: `malware_remover.py` (Python script)
**Execution Time**: February 6, 2026

**Results**:
- ✅ **Process killed**: True - maltrack.exe terminated (PID 1148)
- ✅ **Persistence removed**: True - Registry Run key deleted
- ✅ **Artifacts deleted**: True - Malware directory removed
- ✅ **Endpoint displayed**: 127.0.0.1

### Post-Removal Verification

**Immediate Verification**:
- Process Explorer: No `maltrack.exe` process running
- Autoruns: No `Mal-Track` entry in Logon tab
- File System: `C:\Users\Analyst\Documents\maltrack\` deleted
- Registry: Run key value removed

**Reboot Test**:
- System rebooted after removal
- Process Explorer: No malware process after reboot
- Autoruns: No persistence entries
- **Conclusion**: Complete eradication confirmed

---

## Summary

The malware sample `maltrack.exe` (Fynloski) is a training/testing malware that:
1. Copies itself to the user's Documents folder
2. Establishes persistence via registry Run key
3. Runs silently in the background
4. Contains hardcoded localhost IP (no real C2 communication)
5. Can be completely removed by terminating the process, deleting registry persistence, and removing files

The removal program successfully eradicated all traces of the malware, verified through multiple tools and system reboot.
