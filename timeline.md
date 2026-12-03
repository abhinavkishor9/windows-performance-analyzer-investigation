# Investigation Timeline – Lab 153

## 1. Workspace Preparation

**Date:** 2026-12-03

- Created the Lab 153 workspace at `C:\DFIR-Lab153`.
- Created the source, metadata, analysis, exports, evidence, reports, and logs directories.
- Verified that the directory structure was present.

## 2. ETL Evidence Acquisition

- Verified that the Lab 152 ETL source existed.
- Copied `lab152-general-trace.etl` into the Lab 153 source directory.
- Confirmed the copied file size was 1,539,309,568 bytes.
- Compared source and copied SHA256 hashes.
- Both files returned:

```text
418688877A9479C0C5E039F0B4B3788D31E1E2E51BB75EDE6F7FF04CE413A6E8
```

**Assessment:** The analysis copy matched the source file during hash verification.

## 3. Workload Metadata Collection

Copied the Lab 152 workload log into the Lab 153 metadata directory.

Recorded workload information:

| Event | Timestamp |
|---|---|
| Workload started | 2026-12-02 08:55:16.654 +05:30 |
| Disk workload completed | 2026-12-02 08:55:31.806 +05:30 |
| Workload finished | 2026-12-02 08:55:31.806 +05:30 |

Additional recorded details:

- Process: `powershell.exe`
- PID: `29608`
- CPU iterations: `221693`

The CPU completion event did not have a separate timestamp in the workload log.

## 4. WPA Availability and Trace Examination

- Verified WPA availability through PowerShell.
- Identified WPA version `11.7.395.0`.
- Opened the copied ETL trace in Windows Performance Analyzer.
- Confirmed that the trace exposed CPU, disk, memory, and other available analysis views.

## 5. CPU Usage (Precise)

- Located `powershell.exe (29608)` in the CPU Usage (Precise) process series.
- Reviewed the extracted data table.
- Identified the selected PowerShell row as Line 6.
- Recorded its displayed CPU Usage value as 0.69%.
- Corrected the earlier mistaken attribution of 82.40% to the PowerShell process.

## 6. CPU Usage (Sampled)

- Located `powershell.exe (29608)` in CPU Usage (Sampled).
- Recorded its displayed CPU weight as 0.61%.
- Kept the sampled metric separate from the precise CPU measurement.

## 7. Disk Usage Examination

- Reviewed Disk 0 activity.
- Observed read and write operations at Normal priority.
- Recorded the displayed Complete Time values.
- Identified the limitation that the extracted values do not establish process-level attribution.

## 8. Wazuh Telemetry Review

**Date:** 2026-12-03

- Reviewed the Wazuh archive index `wazuh-archives-4.x-2026.12.03`.
- Located a record for `wpa.exe`.
- Observed the command line containing the Lab 153 ETL path.
- Recorded the executable version, integrity level, and SHA256.
- Treated the record as evidence of WPA execution, not as proof of workload performance activity.

## 9. Correlation Findings

Created:

`C:\DFIR-Lab153\reports\step09-correlation-findings.txt`

The findings recorded the workload PID, execution interval, WPA CPU observations, disk activity, and investigation limitations.

The initial CPU Usage (Precise) interpretation was subsequently corrected using the extracted WPA table row mapping.

## 10. Final Workspace Validation

The final validation confirmed:

- ETL source file: Present
- Workload metadata: Present
- Investigation summary: Not present at validation time
- Evidence files: No files listed in the extracted validation output
- Export files: No files listed in the extracted validation output

The consolidated investigation summary and any additional evidence exports remain pending.
