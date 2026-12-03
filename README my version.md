# windows-performance-analyzer-investigation
## Overview
### Introduction

Windows Performance Analyzer (WPA) is a performance analysis tool included in the Windows Performance Toolkit. It is used to examine Windows Event Trace Log (ETL) files and understand system activity captured through Event Tracing for Windows (ETW).

In digital forensics and incident response, performance traces can provide useful context about process execution, CPU scheduling, disk operations, memory utilization, and other system-level activity.

This lab uses WPA to investigate an ETL trace collected during Lab 152 with Windows Performance Recorder (WPR).

### What Is Windows Performance Analyzer?

WPA reads ETL trace data and presents it through graphs, timelines, and analysis tables.

Instead of relying only on individual Windows event records, an analyst can examine how system activity is distributed over the captured trace interval.

Relevant WPA views include:

- **CPU Usage (Sampled):** Examines sampled CPU activity and process utilization.
- **CPU Usage (Precise):** Examines CPU scheduling activity using precise timing information.
- **Disk Usage:** Provides visibility into disk I/O operations and completion times.
- **Memory Utilization:** Displays memory usage by category.
- **Context Switch Analysis:** Helps examine process and thread scheduling behaviour.

The exact views and available columns depend on the ETL trace, selected profile, and WPA version.

### CPU Usage (Sampled) vs CPU Usage (Precise)

These two views provide different perspectives on CPU activity.

#### CPU Usage (Sampled)

Sampled CPU analysis uses periodic sampling to estimate where CPU execution time is being spent.

It is useful for identifying processes or stacks that appear frequently in CPU samples.

#### CPU Usage (Precise)

Precise CPU analysis uses scheduling-related trace information to examine CPU execution, ready time, and wait behaviour.

It can help an analyst investigate how processes and threads are scheduled.

The percentages from sampled and precise analysis should not automatically be treated as equivalent measurements.

### Process Correlation

A process name alone is insufficient for reliable identification.

A stronger correlation uses:

- Process name
- Process ID (PID)
- Execution timestamps
- Workload logs
- WPA process and thread information
- Supporting endpoint telemetry

In this lab, the controlled workload log identifies `powershell.exe` with PID `29608`.

The same PID appears in the WPA CPU analysis. This establishes process visibility in the trace, while exact time overlap still requires examination of the relevant WPA timeline.

### Disk Usage Analysis

Disk Usage provides information about storage I/O activity.

An analyst can examine read and write operations, priority, completion times, and available process or stack information.

However, visible disk activity does not automatically establish which process initiated an operation.

Completion-time measurements must also be distinguished from absolute wall-clock timestamps.

### Wazuh Correlation

Wazuh provides endpoint telemetry that can complement WPA analysis.

In this lab, Wazuh Discover displayed an archive record identifying the WPA executable and its command-line argument containing the Lab 153 ETL path.

This supports the observation that WPA was launched to open the trace.

Wazuh process-execution telemetry and WPA performance measurements serve different purposes. Their relationship should be established through matching process details and timestamps rather than assumed.

### Forensic Importance

WPA analysis can support investigations involving:

- Unexpected CPU utilization
- Process execution behaviour
- Resource-intensive activity
- Disk I/O investigation
- Performance anomalies
- Process and thread scheduling
- Correlation of system activity with endpoint telemetry

The analyst must distinguish observed activity from inferred causes.

A process appearing in a trace does not automatically establish malicious behaviour, and a visible disk operation does not automatically identify its originating process.

### Key Learning

The purpose of this lab is not simply to identify processes with high resource usage. It is to understand how to examine ETL evidence, interpret WPA measurements correctly, correlate process information with workload records, and document findings without overstating what the trace proves.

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

## Lab Objectives

### Primary Objectives

1. **Understand WPA analysis:** Learn how Windows Performance Analyzer opens and examines ETL traces collected through Windows Performance Recorder.

2. **Preserve trace evidence:** Copy the source ETL into a separate investigation workspace and verify its integrity using SHA256.

3. **Examine CPU activity:** Review CPU Usage (Sampled) and CPU Usage (Precise) to understand their different measurement approaches.

4. **Identify the controlled process:** Locate `powershell.exe` using PID 29608 and compare WPA observations with the workload execution log.

5. **Investigate disk activity:** Examine Disk 0 read/write activity and understand the limitations of completion-time measurements.

6. **Correlate endpoint telemetry:** Review Wazuh archive data to identify the WPA executable launch and its associated command line.

7. **Build an evidence-based timeline:** Relate workload timestamps, process information, and trace observations while distinguishing absolute timestamps from trace-relative measurements.

8. **Document findings and limitations:** Separate confirmed observations from assumptions and identify what additional evidence would be required for stronger attribution.

### Expected Learning Outcomes

By completing this lab, the analyst should be able to:

- Open and navigate an ETL trace in WPA.
- Identify relevant CPU and disk analysis views.
- Interpret process-level CPU measurements.
- Correlate a workload PID with WPA process information.
- Recognize the differences between sampled and precise CPU analysis.
- Understand why disk activity requires additional process-level correlation.
- Use Wazuh telemetry as supporting evidence.
- Produce defensible DFIR findings without making unsupported conclusions.

## Lab Scenario

### Scenario: Windows Performance Trace Analysis

During a controlled Windows performance investigation, a PowerShell workload was executed to generate CPU computation and disk activity. Windows Performance Recorder captured the system activity in an ETL trace during Lab 152.

The collected trace was transferred into a separate investigation workspace for examination using Windows Performance Analyzer.

The workload execution log recorded `powershell.exe` with PID `29608`, along with its start time, completion time, and CPU iteration count. The investigator must determine whether the controlled process is visible in the performance trace and understand what the available CPU and disk measurements reveal.

### Investigation Tasks

The analyst is expected to:

- Preserve the ETL trace and verify the integrity of the copied file.
- Examine CPU Usage (Sampled) and CPU Usage (Precise).
- Locate the controlled PowerShell process using its PID.
- Review Disk 0 activity and assess whether process-level attribution is possible.
- Compare WPA observations with the workload execution log.
- Review Wazuh telemetry for evidence of the WPA executable launch.
- Document confirmed observations, limitations, and unresolved questions.

### Investigation Considerations

The trace contains activity from the wider Windows environment, not just the controlled PowerShell workload. Other processes may contribute to CPU and disk activity.

The analyst must therefore avoid attributing every visible operation to the test process.

CPU sampled and precise measurements must be interpreted according to their respective methods. Disk completion-time values must not be mistaken for absolute timestamps.

Wazuh records can provide supporting endpoint execution evidence, but a WPA launch record does not independently prove the resource consumption of the controlled workload.

### Expected Outcome

The investigation should establish whether the controlled process is represented in WPA's CPU analysis, document the available CPU and disk observations, and identify what can be correlated with Wazuh telemetry.

The final report must distinguish confirmed findings from assumptions and clearly identify any evidence needed to establish exact temporal overlap or process-level disk attribution.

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

