# Troubleshooting Notes – Lab 153

## 1. WPA Command Not Found

### Symptom

PowerShell does not recognize `wpa.exe`.

### Verification

```powershell
Get-Command wpa.exe -ErrorAction SilentlyContinue
```

### Observed Result

WPA was available at:

```text
C:\Tools\Windows Performance Toolkit\wpa.exe
```

Version:

`11.7.395.0`

### Resolution

Launch WPA using its full executable path or use the command discovered by `Get-Command`.

```powershell
wpa.exe "C:\DFIR-Lab153\source\lab152-general-trace.etl"
```

---

## 2. ETL Source File Verification

### Symptom

The analysis workspace needs a copy of the ETL file from Lab 152.

### Verification

```powershell
Test-Path "C:\DFIR-Lab152\traces\lab152-general-trace.etl"
```

### Observed Result

```text
True
```

### Resolution

Copy the trace into the Lab 153 source directory.

```powershell
Copy-Item `
    "C:\DFIR-Lab152\traces\lab152-general-trace.etl" `
    "C:\DFIR-Lab153\source\lab152-general-trace.etl"
```

---

## 3. ETL Hash Verification

### Symptom

The analysis copy must be checked against the original source.

### Verification

```powershell
Get-FileHash "C:\DFIR-Lab152\traces\lab152-general-trace.etl" -Algorithm SHA256

Get-FileHash "C:\DFIR-Lab153\source\lab152-general-trace.etl" -Algorithm SHA256
```

### Observed Result

Both files returned:

```text
418688877A9479C0C5E039F0B4B3788D31E1E2E51BB75EDE6F7FF04CE413A6E8
```

### Resolution

No corrective action was required. The matching hashes support that the copied ETL matched the source during verification.

---

## 4. Correctly Identifying the CPU Usage (Precise) Row

### Symptom

The earlier Step 09 report attributed 82.40% CPU Usage to PID 29608.

### Finding

The extracted WPA table shows:

- Line 1: 82.40%
- Line 6, selected PowerShell row: 0.69%

The process series identifies `powershell.exe (29608)` as the selected process, and the extracted table marks Line 6 as selected.

### Resolution

Use the value from the actual PowerShell row:

```text
powershell.exe (29608): 0.69%
```

Do not attribute the 82.40% value to PowerShell.

Always verify the row-to-process mapping before documenting a WPA percentage.

---

## 5. Understanding Sampled and Precise CPU Metrics

### Symptom

CPU Usage (Precise) and CPU Usage (Sampled) show different percentages.

### Observed Values

| WPA view | PowerShell PID 29608 |
|---|---:|
| CPU Usage (Precise) | 0.69% |
| CPU Usage (Sampled) | 0.61% |

### Explanation

These views use different measurement approaches. Their percentages are not directly interchangeable.

### Resolution

Document each metric with its WPA view name and preserve the selected table context. Do not combine them into one CPU percentage or assume that a small difference indicates an error.

---

## 6. Interpreting Disk Complete Time

### Symptom

Disk Usage displays values such as 194.332727200 and 235.550890900 seconds.

### Explanation

These are Complete Time measurements in the WPA Disk Usage view. They are not absolute wall-clock timestamps.

### Resolution

Do not compare these values directly with the workload log's timestamps.

For process attribution, examine the relevant WPA disk table columns and available process or stack details. The extracted table alone does not establish that PID 29608 initiated the listed operations.

---

## 7. Missing Investigation Summary

### Symptom

The final workspace validation returned:

```text
False
```

for:

```text
C:\DFIR-Lab153\reports\investigation-summary.txt
```

### Explanation

The Step 09 findings file was created, but the consolidated investigation summary had not yet been created at the time of validation.

### Resolution

Create the final investigation summary after reviewing and consolidating the evidence.

---

## 8. Empty Evidence or Exports Directories

### Symptom

The final directory listing did not display any files under the evidence or exports directories.

### Explanation

The available output does not establish that screenshots or CSV exports were saved there.

### Resolution

Save relevant WPA screenshots and any exported analysis tables into their respective directories. Verify the files afterward:

```powershell
Get-ChildItem "C:\DFIR-Lab153\evidence" -Recurse -File

Get-ChildItem "C:\DFIR-Lab153\exports" -File
```

Do not document an export as completed until the file exists and has been checked.

---

## 9. Wazuh Record Interpretation

### Observation

Wazuh Discover displayed an archive record containing:

```text
"C:\Tools\Windows Performance Toolkit\wpa.exe" C:\DFIR-Lab153\source\lab152-general-trace.etl
```

### Interpretation

This supports that the WPA executable was launched with the Lab 153 ETL file as a command-line argument.

It does not independently prove that Wazuh captured the controlled workload's CPU or disk activity.

### Resolution

Keep the Wazuh executable-launch observation separate from WPA's performance measurements. Correlate them only where timestamps and event details support the relationship.
