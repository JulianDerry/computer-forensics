# Computer Forensics

Windows and general computer forensics covering disk artifacts, registry and file system analysis, data recovery, password and hash recovery, and steganographic examination.

Part of the **JulianDerry DFIR Portfolio**.

---

## Overview

Most incident response cases begin and end on a Windows endpoint, and evidence often survives in places a user assumes are gone: formatted drives, timestomped files, password-protected documents, and images with data hidden within their pixel channels.

This repository documents disk, USB, browser, file recovery, and memory forensics investigations, built to the same standard applied across the rest of the portfolio: **what the artifact shows, and what it can be shown to prove.**

---

## Case Index

| Investigation | What it covers | Status | Repository |
|--------------|----------------|--------|------------|
| **WannaCry Ransomware Forensic Investigation** | Bare-metal lab observations, acquisition hashes and initial incident findings | Lab report | [WannaCry Investigation](wannacry-ransomware-investigation) |
| **NTFS Host-Based USB Forensics** | USB device activity reconstruction from an E01 image using KAPE, Registry Explorer, and Eric Zimmerman tools | ✅ Complete | [NTFS Host-Based USB Forensics](/usb-forensics/nfts-host-based-usb-forensics) |
| **USB Data Exfiltration Investigation** | FAT32 E01 image examined with Autopsy and Sleuth Kit to trace USB-based data exfiltration | ✅ Complete | [USB Data Exfiltration Investigation](usb-forensics/usb-data-exfiltration-investigation) |
| **Windows Event Logs & Registry Correlation** | Correlating event logs with registry logs | ✅ Complete | [Windows Event Logs & Registry Correlation](windows-event-log-and-registry-correlation) |
| **Correlating Event Logs with Registry Hives** | Verifying event timelines using Event Logs and Registry Hives | ✅ Complete | [Event Log & Registry Correlation](event-log-registry-correlation) |
| **Browser Forensics Examination** | Chrome browser history examined with Browser History Examiner and cross-checked against Autopsy | ✅ Complete | [Browser History Examiner](browser-forensics-investigation/browser-history-examiner) |
| **NTFS Timestomping Detection** | Timestomping simulation and detection using KAPE and MFTECmd with MFT timeline analysis | ✅ Complete | [NTFS Timestomping Detection](ntfs-timestomping-detection-Kape) |
| **NTFS Copy vs Timestomp Forensics** | Detection and analysis of copied files and timestamp manipulation using FTK Imager and MFT Explorer | ✅ Complete | [NTFS Copy vs Timestomp Forensics](ntfs-copy-vs-timestomp-forensics) || **Formatted USB Data Recovery** | Recovery of deleted data from a formatted USB drive using Magnet AXIOM Process and Examine | ✅ Complete | [Formatted USB Data Recovery](formatted-usb-data-recovery) |
| **Forensic Lifecycle of a File Created Using CLI** | NTFS forensic analysis of a file created via PowerShell CLI, including `$MFT`, `$UsnJrnl`, and KAPE artifact correlation | ✅ Complete | [Forensic Lifecycle of a File Created Using CLI](forensic-lifecycle-of-a-file-created-using-cli) |
| **PNG Image Steganography Investigation** | Recovery of concealed data hidden within a PNG image's pixel channels | ✅ Complete | [Steganography Forensics](steganography/png-steganography-forensics) |
| **Metadata and Steghide Flag Recovery** | PicoCTF challenge involving metadata analysis, Base64 decoding, and Steghide extraction | ✅ Complete | [Metadata and Steghide Flag Recovery](steganography/metadata-steghide-flag-recovery) |
| **MD5 Hash Recovery** | Identification and cracking of an unknown MD5 hash using Hashcat | ✅ Complete | [MD5 Hash Recovery](hash-cracking/md5-hash-recovery) |
| **Microsoft Office 2013 Password Recovery** | Offline password cracking of a protected Office document using Office2John and Hashcat | ✅ Complete | [Office 2013 Password Recovery Forensics](office-2013-password-recovery-forensics) |
| **Windows Memory Forensics & Artifact Correlation** | Windows 11 RAM analysis using Volatility 3, with KAPE/PSReadLine and Prefetch corroboration | ✅ Complete | [Windows Memory Forensics & Artifact Correlation](memory-forensics/windows-memory-forensics-&-artifacts_correlation) | 

---

## Planned Coverage

The following areas are planned but do not yet have dedicated case folders:

- Windows Disk Forensics
- Windows Registry and User Activity
- Windows Event Log Investigation

---

## Methodology

Every investigation follows a consistent forensic workflow:

1. Identification
2. Preservation
3. Acquisition
4. Hash Verification
5. Examination
6. Analysis
7. Correlation
8. Timeline Reconstruction
9. Reporting

Automated parsing and password-cracking tools are used where appropriate, but all significant findings are manually verified against the underlying artifacts before being reported.

---

## Toolkit

- FTK Imager
- Autopsy
- Sleuth Kit
- Magnet AXIOM
- KAPE
- MFTECmd
- Registry Explorer
- Eric Zimmerman's tools
- USB Detective
- Timeline Explorer
- Browser History Examiner
- Hashcat
- John the Ripper
- Steghide
- Volatility 3
- Python
- PowerShell
- Belkasoft RAM Capture

---

## Evidence & Reporting Standard

Each investigation includes:

- Acquisition method and chain of custody
- Hash verification
- Artifact examination and analysis
- Timeline reconstruction (where applicable)
- What the evidence established
- What the evidence did **not** establish
- Limitations and forensic considerations

All investigations are conducted using training datasets, laboratory environments, or authorized evidence sources for educational and professional portfolio purposes. No confidential client evidence is included.

---

## Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/julian-derry-936271312/) [![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/CyberSamuraiDev)
