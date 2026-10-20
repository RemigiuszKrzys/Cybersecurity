# Exercise 15 — Windows Process Investigation with Wazuh

## 1. Objective

The objective of this exercise was to investigate Windows process creation events in Wazuh, examine PowerShell activity, and assess whether the available telemetry supported a correlation between process creation and PowerShell script execution.

The exercise demonstrates a basic SOC L1 workflow: event discovery, examination of event fields, timeline analysis, and evidence-based classification.

## 2. Lab Environment

- **SIEM:** Wazuh
- **Endpoint:** Windows-Lab
- **Operating system:** Windows 10
- **Endpoint IP:** `192.168.1.102`
- **Events analyzed:** Windows Event ID 4688 and Event ID 4104

## 3. Connectivity Verification

The Windows endpoint's connectivity to the Wazuh manager was tested using PowerShell:

```powershell
Test-NetConnection 192.168.1.103 -Port 1514 -InformationLevel Quiet
```

**Result:** `True`

This confirmed that the endpoint could establish a TCP connection to the Wazuh manager on port 1514.

## 4. Event ID 4688 — Process Creation

The following Wazuh query was used to locate the controlled Notepad process:

```text
data.win.system.eventID:4688 AND data.win.eventdata.newProcessName:*notepad.exe*
```

One matching event was found.

### Observed fields

- **Rule ID:** `67027`
- **Rule description:** `A process was created`
- **Rule level:** `3`
- **Agent IP:** `192.168.1.102`
- **Process:** `C:\Windows\System32\notepad.exe`
- **Parent process:** `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe`
- **Command line:** `"C:\Windows\system32\notepad.exe"`

### Analysis

The process relationship was consistent with the controlled test: Notepad had been launched from PowerShell using `Start-Process notepad.exe`.

The observed process creation was classified as **Benign / Expected Activity** because it was intentionally generated during the lab exercise.

## 5. Event ID 4104 — PowerShell Script Block Logging

The following query was used to inspect PowerShell script block events:

```text
data.win.system.eventID:4104
```

Wazuh returned 29 matching events within the selected time range.

One event contained a script that exported local security policy settings with `secedit`, searched the exported configuration for `ResetLockoutCount`, and removed the temporary file.

### Analysis

The observed script was consistent with checking a Windows security policy setting. However, the event was not directly associated with the controlled Notepad launch.

Another event at approximately `19:59:11` had the description `Powershell executing process discovery` (Rule ID `91815`, level 4). The controlled Notepad process creation was recorded at approximately `20:00:05`.

Because the timestamps and event contents did not establish a direct relationship, these events were not treated as a confirmed correlation.

## 6. Correlation Results

The investigation confirmed that:

1. Wazuh collected Windows process creation events (4688).
2. The controlled Notepad process was recorded with PowerShell as its parent process.
3. Wazuh also collected PowerShell script block events (4104).
4. A direct correlation between the controlled Notepad launch and a corresponding 4104 event was **not confirmed**.

This distinction is important: events involving the same host or process family should not be linked without supporting evidence.

## 7. SOC L1 Assessment

**Classification:** Benign / Expected Activity for the controlled Notepad launch.

**Evidence:** The process path, command line, parent process, and known lab action were consistent with the test.

**Limitations:** The investigation did not establish a direct 4688–4104 correlation for the Notepad launch. The findings apply to the events examined and do not prove that all activity on the endpoint was benign.

## 8. Skills Demonstrated

- Searching and filtering Windows events in Wazuh
- Examining process creation telemetry
- Interpreting parent-child process relationships
- Reviewing PowerShell script block logging
- Comparing event timestamps
- Distinguishing confirmed facts from assumptions
- Documenting evidence and investigation limitations

## 9. Screenshots

Add screenshots to the repository and update the filenames below to match the uploaded files.

- `Exercise-15-Wazuh-Notepad-4688.png` — process creation event and search results
- `Exercise-15-Wazuh-4688-Details.png` — Notepad process details and PowerShell parent
- `Exercise-15-Wazuh-4104-Events.png` — PowerShell script block event results
- `Exercise-15-Wazuh-4104-Details.png` — script block details

If the images are stored in the repository root, reference them as follows:

```markdown
![Notepad process creation event](Exercise-15-Wazuh-Notepad-4688.png)

![Event 4688 details](Exercise-15-Wazuh-4688-Details.png)

![PowerShell Event 4104 results](Exercise-15-Wazuh-4104-Events.png)

![PowerShell script block details](Exercise-15-Wazuh-4104-Details.png)
```

## 10. Conclusion

This exercise demonstrated how Wazuh can be used to investigate Windows process creation and PowerShell activity. The controlled Notepad launch was successfully identified in Event ID 4688, and the parent process confirmed that PowerShell initiated the launch.

PowerShell Event ID 4104 telemetry was also available, but the available evidence did not confirm a direct correlation between the Notepad launch and a corresponding script block event.

The investigation therefore documents both the confirmed findings and the remaining limitation, following an evidence-based SOC L1 approach.
