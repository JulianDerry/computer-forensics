# WannaCry Ransomware Forensic Investigation

> Bare-metal Windows lab incident, evidence preservation and initial forensic findings

[![Platform](https://img.shields.io/badge/Platform-Windows_11-blue)]()
[![Tool](https://img.shields.io/badge/Tool-PALADIN_9.4.2-orange)]()
[![Status](https://img.shields.io/badge/Case-Lab_report-green)]()

---

## Table of Contents

- [Executive Summary](#executive-summary)
- [Case Information](#case-information)
- [Objectives](#objectives)
- [Environment](#environment)
- [Methodology](#methodology)
- [Timeline](#timeline)
- [Indicators and Findings](#indicators-and-findings)
- [Evidence Integrity](#evidence-integrity)
- [Response and Recovery](#response-and-recovery)
- [Limitations](#limitations)
- [Conclusion](#conclusion)
- [Tools and References](#tools-and-references)

## Executive Summary

This lab report documents a reported WannaCry incident on a Dell Latitude 7390 2-in-1 running Windows 11 Pro. The examiner recorded file renaming to `.WNCRY`, a ransom wallpaper and the Wana Decrypt0r 2.0 window. A disk image was acquired before the reported execution, and volatile memory was captured during the incident. The available screenshots support the acquisition and display observations. The underlying images and logs were not supplied for independent examination.

## Case Information

| Field | Value |
| --- | --- |
| Examiner | Julian Derry, Digital Forensics Analyst |
| Setting | Bare-metal lab |
| Incident date | 18 November 2026, as reported |
| Time zone | GMT, as recorded in the report |
| Status | Lab observations documented, follow-up analysis outstanding |
| Scope | One laptop and the recorded acquisition artifacts |
| Disk acquisition | PALADIN 9.4.2 (64-bit), as confirmed by the examiner |
| Memory capture | Belkasoft RAM Capturer |

## Objectives

- Document the pre-incident acquisition and observed file changes.
- Preserve and record hashes for disk and volatile-memory evidence.
- Reconstruct the reported sequence and identify gaps in corroboration.
- Record containment and recovery actions that still require verification.

## Environment

| Component | Recorded configuration |
| --- | --- |
| Device | Dell Latitude 7390 2-in-1 |
| Storage | Micron 1100 SATA SSD, approximately 238 GB |
| Memory | 8 GB DDR3 |
| Hostname | MX50 |
| OS | Windows 11 Pro 25H2, build 26200.9974 |
| Network | Wireless disconnected, Bluetooth disabled |
| Endpoint protection | Windows Defender reported disabled |

The report describes a disconnected system. Network isolation and protection settings were not independently verified.

## Methodology

### Phase 1: Baseline and acquisition

The examiner identifies PALADIN 9.4.2 (64-bit) as the tool used to acquire the pre-incident disk image on 17 November. The retained [verification screenshot](evidence/02-ftk-acquisition.png) shows FTK Imager 8.2.0.33 SP1 with matching MD5 and SHA1 values. It documents verification in FTK; the PALADIN acquisition log was not supplied. The original disk image was not included in the supplied material.

### Phase 2: Incident observations

The examiner reports execution at 01:50 on 18 November and visible ransom symptoms by 01:55. The [cropped ransom window](evidence/03-ransom-window-crop.jpg) shows the Wana Decrypt0r 2.0 interface. The reported five-minute duration is an observation, not a measured endpoint-wide encryption duration.

### Phase 3: Volatile memory

Belkasoft RAM Capturer was used to capture volatile memory. The examiner reports running it from USB during the incident. Capture finished after the visible encryption activity. Whether usable key material remained in memory is unknown. The [hash calculator](evidence/04-memory-hashes.png) and [PowerShell output](evidence/05-powershell-hashes.png) document selected hash calculations.

### Phase 4: Examination priorities

On verified working copies, review filesystem metadata and available event logs for file changes and process activity. Compare affected files with the baseline and record exceptions. These examinations remain outstanding in the supplied material.

## Timeline

| Local time, reported GMT | Event | Basis |
| --- | --- | --- |
| 17 Nov 2026 12:36:17 | Disk acquisition started | Report notes |
| 17 Nov 2026 13:52:33 | Disk acquisition completed | Notes and FTK verification screenshot |
| 18 Nov 2026 01:50 | Execution reported | Examiner observation |
| 18 Nov 2026 01:55 | Ransom display and extension changes reported | Notes and ransom-window photograph |
| 18 Nov 2026, time unknown | RAM capture completed after visible activity | Examiner observation |

See [timeline.csv](timeline.csv) for the portable timeline. The template also lists 11 November as an incident date. The discrepancy needs reconciliation against original records. Clock offset and exact RAM capture times are unknown.

## Indicators and Findings

| Observation | Interpretation and limit |
| --- | --- |
| Reported `.WNCRY` suffix on affected files | Consistent with the reported ransomware family. File content was not independently examined. |
| Ransom wallpaper and Wana Decrypt0r 2.0 window | Visible in the supplied photograph. The interface supports the family assessment. |
| EXE and DLL files reportedly retained their extensions | Limited to the examiner's observations. No complete file inventory was supplied. |
| VirusTotal screenshot shows 58/63 detections | [Screenshot](evidence/01-virustotal.png) shows a WannaCry-related label at the time of capture. Detection counts change. The screenshot alone does not establish the identity of the executed file. |

No process, service, scheduled-task or network telemetry was supplied. Initial access, propagation and data exfiltration are unconfirmed.

## Evidence Integrity

| Item | Recorded hash |
| --- | --- |
| Reported sample MD5 | `84c82835a5d21bbcf75a61706d8ab549` |
| Reported sample SHA1 | `5ff465afaabcbf0150d1a3ab2c2e74f3a4426467` |
| Disk image MD5 | `33274eb87244dc43b5f45b4a927305c7` |
| Disk image SHA1 | `161f8710d11ad252e6d1f126ceadedd36cb0e0f3` |
| RAM image MD5 | `ffdb9d23bbc938e50f3a31de8d71f7be` |
| RAM image SHA1 | `eed1f76259277e48d955007dbd3fe5f1b346ab29` |
| RAM image SHA256 | `6d926d1f19eda25f30bb71b1f538f840678931ebd46f176325f545f6cdf1c29b` |

The disk image was reported as approximately 238 GB. The RAM image size is inconsistent in the template and screenshot and requires checking against the original file. The FTK screenshot shows matching computed and reported disk hashes. RAM hash values are recorded from the report and calculator screenshot. PowerShell shows matching MD5 and SHA256 values, while its other displayed algorithm is SHA512. Original evidence was not available for recomputation.

Keep originals in controlled storage. Record collection and transfer details, verify working copies with SHA256 where available, and preserve the original acquisition logs. The supplied material does not contain a completed custody record. See the [evidence register](evidence-register.csv).

## Response and Recovery

The examiner reports capturing RAM during the incident. Authorization and custody transfer records were not provided and should be retained with the lab records.

The supplied report does not document completed containment, eradication or restoration. For follow-up, keep the device isolated, preserve evidence, and obtain authorization before remediation. Validate a known-good backup on a clean system and compare restored files with baseline hashes. Record the outcome and any data loss.

Recommended controls include current security updates, enabled endpoint protection, restricted network exposure and tested offline backups. The lab's disconnected state does not establish containment of any other systems.

## Limitations

- No original disk or RAM image, event logs, file inventory or signed custody records were supplied.
- The disk acquisition predates execution and cannot establish post-incident disk changes.
- The reported sample hashes and VirusTotal screenshot have not been independently tied to the executed file.
- No recovery test, business downtime estimate or evidence of data theft was recorded.
- Screenshots are excerpts from the supplied report. The ransom window was cropped for publication. Personal desktop views and unrelated screenshots were omitted.

## Conclusion

The recorded visual symptoms are consistent with WannaCry. The acquisition record and hash screenshots document the preservation effort, while attribution to a particular executed binary and the full scope of file changes remain unverified. Further examination of authorized evidence is needed to establish those details.

## Tools and References

- PALADIN 9.4.2 (64-bit) — disk acquisition
- Belkasoft RAM Capturer — volatile memory capture
- Exterro FTK Imager 8.2.0.33 SP1 — verification screenshot
- Hash Calculator & Verifier
- Windows PowerShell
- [Microsoft Get-FileHash documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash?view=powershell-5.1)
- [CISA WannaCry fact sheet](https://www.cisa.gov/sites/default/files/FactSheets/NCCIC%20ICS_FactSheet_WannaCry_Ransomware_S508C.pdf)

---

Evidence images are provided for reporting context. No executable samples or raw forensic images are included.
