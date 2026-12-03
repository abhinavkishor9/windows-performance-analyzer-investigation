# Investigation Notes – Lab 153

## 1. Investigation Overview

This investigation examines the ETL trace collected during Lab 152. The trace was opened in Windows Performance Analyzer to review process-level CPU activity and disk utilization.

The controlled workload was executed through PowerShell. Its log identifies PID 29608 and records the workload start and finish times. WPA and Wazuh observations were reviewed as supporting evidence.

## 2. Evidence Intake and Integrity

### Source ETL

Source:

`C:\DFIR-Lab152\traces\lab152-general-trace.etl`

Analysis copy:

`C:\DFIR-Lab153\source\lab152-general-trace.etl`

File size:

`1,539,309,568 bytes`

SHA256:

`418688877A9479C0C5E039F0B4B3788D31E1E2E51BB75EDE6F7FF04CE413A6E8`

The source and copied ETL files returned the same SHA256 hash.

**Assessment:** The hash comparison supports that the copied analysis file matched the source file during verification.

## 3. Workload Execution Evidence

Source log:

`C:\DFIR-Lab153\metadata\workload-log.txt`

Recorded values:

| Field | Value |
|---|---|
| Process | powershell.exe |
| PID | 29608 |
| Start | 2026-12-02 08:55:16.654 +05:30 |
| CPU iterations | 221693 |
| Disk workload completed | 2026-12-02 08:55:31.806 +05:30 |
| Workload finished | 2026-12-02 08:55:31.806 +05:30 |

The recorded workload interval is approximately 15.152 seconds.

The log confirms the process ID and workload boundaries recorded by the workload script. It does not provide a separate timestamp for CPU workload completion.

## 4. CPU Usage (Precise)

WPA displayed `powershell.exe (29608)` in the CPU Usage (Precise) process series.

The extracted table identifies the selected PowerShell row as Line 6:

| Field | Displayed value |
|---|---:|
| Count | 579 |
| CPU Usage sum | 15,901.520100 |
| % CPU Usage sum | 0.69 |

The same table contains an 82.40% value on Line 1. The extracted row information does not identify that value as belonging to PID 29608.

**Correction:** The earlier Step 09 report recorded 82.40% as the PowerShell CPU Usage value. This attribution was incorrect based on the extracted screenshot. The selected PowerShell row shows 0.69%.

The WPA table should be interpreted using the actual row-to-process mapping, not by assuming that the first table row belongs to the selected process.

## 5. CPU Usage (Sampled)

WPA displayed the following process entry:

`powershell.exe (29608)`

Displayed `% Weight Sum`:

`0.61`

This is a sampled CPU metric. It uses a different measurement approach from CPU Usage (Precise), so the two percentages should not be directly compared as if they represented the same calculation.

The observation supports that PID 29608 appears in the sampled CPU analysis. It does not independently establish the exact amount of CPU consumed during only the 15.152-second workload interval.

## 6. Disk Usage

WPA displayed Disk 0 activity at Normal priority.

Extracted Complete Time values:

| I/O type | Complete Time (s) |
|---|---:|
| Read | 194.332727200 |
| Write | 235.550890900 |
| Write | 235.640456700 |
| Write | 189.297474400 |
| Write | 188.888992200 |
| Write | 154.356238200 |

These values represent I/O completion-time measurements in the WPA view. They are not absolute timestamps.

The extracted table does not establish which process initiated each listed operation. Therefore, the disk activity cannot be conclusively attributed to PID 29608 using these values alone.

## 7. Trace Timeline

The WPA screenshots show a trace timeline with:

- Start: 0.004262100 seconds
- End: 314.212183800 seconds
- Duration: 314.207921700 seconds

These values describe the displayed trace-relative timeline. They are not directly equivalent to the workload log's wall-clock timestamps.

A more precise temporal correlation would require selecting the relevant WPA time interval and confirming the relationship between trace-relative time and the workload's recorded start time.

## 8. Wazuh Telemetry

Wazuh Discover displayed a record in:

`wazuh-archives-4.x-2026.12.03`

Relevant fields:

| Field | Value |
|---|---|
| Agent name | DESKTOP-9MMM37V |
| Agent ID | 001 |
| Executable | `C:\Tools\Windows Performance Toolkit\wpa.exe` |
| File version | 11.7.395.48728 |
| Integrity level | High |
| SHA256 | `3CFAB105EE080AC3EDC1FA22183C793033E6B64D5D6839E97E037EC3FBF23BD8` |

Recorded command line:

```text
"C:\Tools\Windows Performance Toolkit\wpa.exe" C:\DFIR-Lab153\source\lab152-general-trace.etl
```

**Assessment:** The Wazuh record supports that the WPA executable was launched with the Lab 153 ETL file as an argument.

The available record does not establish that Wazuh captured the controlled PowerShell workload's CPU consumption or the disk operations shown in WPA.

## 9. Evidence Assessment

### Confirmed

- The ETL file was copied from the Lab 152 trace directory.
- Source and copied ETL SHA256 hashes matched.
- The workload log identifies `powershell.exe`, PID 29608.
- WPA displayed PID 29608 in CPU Usage (Precise).
- The selected PowerShell row showed 0.69% CPU Usage in the extracted precise table.
- WPA displayed 0.61% CPU weight for PID 29608 in the sampled view.
- Disk 0 read/write activity was visible.
- Wazuh recorded the WPA executable launch and its ETL command-line argument.

### Not Established

- Exact overlap between the controlled workload interval and the selected WPA CPU activity.
- Process-level attribution of the listed Disk 0 operations to PID 29608.
- That the 82.40% precise CPU value belongs to the controlled PowerShell process.
- That the Wazuh record proves CPU or disk activity performed by the workload.
- That all screenshots and CSV exports were saved into the Lab 153 evidence directories.

## 10. Conclusion

The investigation successfully opened and examined the Lab 152 ETL trace in WPA. The controlled PowerShell process, PID 29608, was visible in both precise and sampled CPU analysis.

The extracted WPA data shows 0.69% for the selected PowerShell row in CPU Usage (Precise) and 0.61% in CPU Usage (Sampled). The earlier attribution of 82.40% to PowerShell has been corrected.

Disk activity was observed, but the available table does not support process-level attribution. Wazuh provides additional evidence of the WPA launch and the ETL file used for analysis.

The findings support process visibility and tool-execution correlation, while exact time correlation and disk attribution remain unresolved.
