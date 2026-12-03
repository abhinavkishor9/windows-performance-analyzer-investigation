# Windows Performance Analyzer Investigation
## Overview

Lab 153 focuses on analysing a Windows Event Trace Log (ETL) using Windows Performance Analyzer (WPA). The ETL file was collected during Lab 152 using Windows Performance Recorder (WPR), which captured a controlled PowerShell workload involving CPU computation and file creation.

The investigation examines CPU Usage (Precise), CPU Usage (Sampled), Disk Usage, process identification, and supporting Wazuh telemetry. The objective is to understand what the trace shows and correlate the observed activity with the workload log without making unsupported attribution claims.

## Lab Environment

| Component | Details |
|---|---|
| Operating System | Windows 11 Pro |
| Shell | PowerShell 7.7.0 |
| Analysis Tool | Windows Performance Analyzer 11.7.395.0 |
| WPR/WPA Source | Windows Performance Toolkit |
| SIEM | Wazuh |
| Wazuh Agent | DESKTOP-9MMM37V |
| Wazuh Agent ID | 001 |
| Workload Process | powershell.exe |
| Workload PID | 29608 |
| Source Lab | Lab 152 – Windows Performance Recorder Investigation |

## Repository / Workspace Structure

```text
C:\DFIR-Lab153\
│
├── source\
│   └── lab152-general-trace.etl
│
├── metadata\
│   ├── workload-log.txt
│   └── trace-metadata.txt
│
├── analysis\
│
├── exports\
│
├── evidence\
│
├── reports\
│   └── step09-correlation-findings.txt
│
└── logs\
```

## Investigation Objectives

- Preserve the original ETL trace by working with a copied analysis source.
- Verify the copied ETL using SHA256.
- Examine CPU activity using WPA's sampled and precise CPU views.
- Identify the controlled PowerShell process using its PID.
- Review disk activity and distinguish I/O completion-time measurements from wall-clock timestamps.
- Correlate WPA observations with the workload execution log.
- Review Wazuh archive telemetry associated with the WPA launch.
- Document confirmed observations, limitations, and unresolved questions.

## Source Evidence

### ETL Trace

| Property | Value |
|---|---|
| Source file | `lab152-general-trace.etl` |
| Analysis copy | `C:\DFIR-Lab153\source\lab152-general-trace.etl` |
| File size | 1,539,309,568 bytes |
| SHA256 | `418688877A9479C0C5E039F0B4B3788D31E1E2E51BB75EDE6F7FF04CE413A6E8` |
| WPA version | 11.7.395.0 |
| WPA trace duration shown | 314.2079217 seconds |

The source and copied ETL files produced identical SHA256 hashes, supporting that the analysis copy matched the source file at the time of verification.

### Controlled Workload

The workload log records:

- Start time: `2026-12-02 08:55:16.654 +05:30`
- Process: `powershell.exe`
- PID: `29608`
- CPU iterations: `221693`
- Disk workload completed: `2026-12-02 08:55:31.806 +05:30`
- Workload finished: `2026-12-02 08:55:31.806 +05:30`

The recorded interval from workload start to finish was approximately 15.152 seconds.

## WPA Findings

### CPU Usage (Precise)

WPA displayed `powershell.exe (29608)` in the CPU Usage (Precise) process series.

In the extracted table, the selected PowerShell row was Line 6:

- Count: 579
- CPU Usage sum: 15,901.520100
- Displayed CPU Usage: 0.69%

The table also contained an 82.40% value on Line 1. That value must not be attributed to PowerShell based on the extracted row information. The earlier Step 09 report incorrectly associated it with PID 29608.

### CPU Usage (Sampled)

WPA displayed:

- `powershell.exe (29608)`
- `% Weight Sum: 0.61`

This is a sampled CPU measurement. It is not directly interchangeable with the CPU Usage (Precise) measurement.

### Disk Usage

Disk Usage showed activity on Disk 0 at Normal priority, including read and write operations.

The extracted Complete Time values included:

- Read: 194.332727200 seconds
- Write: 235.550890900 seconds
- Write: 235.640456700 seconds
- Write: 189.297474400 seconds
- Write: 188.888992200 seconds
- Write: 154.356238200 seconds

These are WPA I/O completion-time measurements. They are not wall-clock timestamps and cannot independently establish that a particular operation was caused by the controlled workload.

## Wazuh Observation

Wazuh Discover displayed an archive record from:

`wazuh-archives-4.x-2026.12.03`

The record identified the WPA executable and its command line:

```text
"C:\Tools\Windows Performance Toolkit\wpa.exe" C:\DFIR-Lab153\source\lab152-general-trace.etl
```

Additional displayed fields included:

- Agent name: `DESKTOP-9MMM37V`
- Agent ID: `001`
- Executable: `C:\Tools\Windows Performance Toolkit\wpa.exe`
- File version: `11.7.395.48728`
- Integrity level: `High`
- SHA256: `3CFAB105EE080AC3EDC1FA22183C793033E6B64D5D6839E97E037EC3FBF23BD8`

This supports that Wazuh recorded the WPA launch and the ETL file supplied as its command-line argument. It does not, by itself, prove that Wazuh recorded the controlled workload's CPU or disk operations.

## Evidence-Based Conclusion

The copied ETL trace was hash-verified and opened successfully in WPA. WPA displayed the controlled PowerShell PID in both CPU Usage (Precise) and CPU Usage (Sampled) views. The extracted table shows 0.69% for the selected PowerShell row in the precise view and 0.61% in the sampled view.

Disk activity was visible, but the extracted information does not establish process-level attribution to the controlled workload. Wazuh independently recorded the WPA executable launch with the ETL path in its command line.

The investigation therefore establishes that the controlled process was present in WPA's CPU analysis and that Wazuh recorded the WPA launch. Exact temporal overlap and disk attribution remain limited by the available extracted evidence.

## Limitations

- The workload log does not record a separate CPU workload completion timestamp.
- The extracted WPA screenshots do not provide a clearly documented selected time range for every table.
- CPU Usage (Precise) and CPU Usage (Sampled) use different measurement methods.
- Disk completion-time values must not be treated as wall-clock timestamps.
- The available Wazuh record documents the WPA launch, not detailed CPU or disk activity.
- The final workspace check showed that `investigation-summary.txt` did not yet exist.
- The extracted evidence does not establish that screenshots or CSV exports were saved into the evidence and exports directories.

## Status

The ETL acquisition copy, hash verification, WPA examination, workload-log review, and Step 09 findings file were completed.

The final consolidated investigation summary and any additional evidence exports remain pending.
