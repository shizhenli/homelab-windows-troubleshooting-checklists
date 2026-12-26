# Windows, Mac & Peripheral Checklists

Verification-first PowerShell and filesystem checks for Windows 11 printers, Bluetooth audio, SMB shares, PST archives, iPhone photo exports, and UTM ARM VMs.

```powershell
# Wireless printer port & spooler verification
Get-Printer | Select-Object Name, PortName, PrinterStatus, DriverName
Get-PrinterPort | Select-Object Name, PrinterHostAddress, PortNumber
Get-Service Spooler | Select-Object Status, StartType

# SMB credential & network share cache check
net use
cmdkey /list
Test-NetConnection -ComputerName <nas-ip> -Port 445
```

## Hub-by-Hub Reference Guides

### Windows Wireless Printer Help ([Hub](https://windows-printer.handytasklab.com/))

- [Windows 11 Printer Offline: Queue, Network & Port Fix](https://windows-printer.handytasklab.com/guides/windows-wireless-printer-help/)
- [All Printers Offline Windows 10: Fix the Queue Status](https://windows-printer.handytasklab.com/guides/windows-wireless-printer-help-all-printers-offline-windows-10-1794652470-6/)
- [Brother Printer Offline After Sleep: Windows 11 Wake Fix](https://windows-printer.handytasklab.com/guides/windows-wireless-printer-help-brother-printer-goes-offline-in-sleep--1794652459-3/)
- [HP Printer Offline on Wi-Fi: Windows 11 Spooler & Port Fix](https://windows-printer.handytasklab.com/guides/windows-wireless-printer-help-hp-printer-offline-but-connected-to-wi-1794652451-2/)
- [HP Printer False Offline Flag: SNMP & Port 9100 Fix](https://windows-printer.handytasklab.com/guides/windows-wireless-printer-help-hp-printer-offline-but-connected-to-wi-1794661211-10/)

### Windows Bluetooth Headset Help ([Hub](https://windows-bluetooth.handytasklab.com/))

- [Windows Bluetooth Headset No Sound: Output and Mic Routing Fix](https://windows-bluetooth.handytasklab.com/guides/windows-bluetooth-headset-help/)
- [Bluetooth Headphones Stuttering Windows 11: Stop Audio Dropouts](https://windows-bluetooth.handytasklab.com/guides/windows-bluetooth-headset-help-bluetooth-headphones-stuttering-window-1794652402-7/)
- [Bluetooth Headset Mic Not Working on Windows 11: Fix](https://windows-bluetooth.handytasklab.com/guides/windows-bluetooth-headset-help-bluetooth-headset-microphone-not-worki-1794652391-4/)
- [Bluetooth Headset Connected, No Sound on Windows 11](https://windows-bluetooth.handytasklab.com/guides/windows-bluetooth-headset-help-windows-bluetooth-headset-connected-bu-1794652383-2/)

### Windows Network Share Help ([Hub](https://windows-network-share.handytasklab.com/))

- [Windows Network Share Not Showing: Verify SMB Access First](https://windows-network-share.handytasklab.com/guides/windows-network-share-help/)
- [Credential Prompt Rejects Correct Password: Isolate Stored Entry](https://windows-network-share.handytasklab.com/guides/windows-network-share-help-network-credentials-prompt-1794652422-3/)
- [Network Drive Disconnected After Reboot: Fix Persistent Mapping](https://windows-network-share.handytasklab.com/guides/windows-network-share-help-network-drive-disconnected-after-reboo-1794652433-5/)
- [SMB Share Access Denied: Correct Account Still Rejected](https://windows-network-share.handytasklab.com/guides/windows-network-share-help-smb-share-access-denied-1794646006-2/)
- [Windows Share Keeps Asking for Credentials: Break the Prompt Loop](https://windows-network-share.handytasklab.com/guides/windows-network-share-help-windows-share-keeps-asking-for-credent-1794646002-1/)

### Missing Files After PC Transfer ([Hub](https://missing-files.handytasklab.com/))

- [Files Missing After PC Transfer: Compare Source and Destination](https://missing-files.handytasklab.com/guides/missing-files-after-pc-transfer/)
- [Copy User Profile to New PC: Fix Missing Desktop and AppData](https://missing-files.handytasklab.com/guides/missing-files-after-pc-transfer-copy-user-profile-to-new-pc-1794652082-2/)
- [External Drive Files Missing After Transfer: Diagnose and Restore](https://missing-files.handytasklab.com/guides/missing-files-after-pc-transfer-external-drive-files-missing-after-tra-1794652085-3/)
- [Files Not Copied to New Computer: Fix Empty User Folders](https://missing-files.handytasklab.com/guides/missing-files-after-pc-transfer-files-not-copied-to-new-computer-1794645662-1/)
- [Windows Migration Missing Folders: Recover User Data](https://missing-files.handytasklab.com/guides/missing-files-after-pc-transfer-windows-migration-missing-folders-1794652074-1/)

### Outlook PST Archive Help ([Hub](https://outlook-pst.handytasklab.com/))

- [Outlook PST Missing Folders: Verify Export Root and Subfolders](https://outlook-pst.handytasklab.com/guides/outlook-pst-archive-help/)
- [Outlook Archive PST Will Not Open: Fix the Password Prompt](https://outlook-pst.handytasklab.com/guides/outlook-pst-archive-help-outlook-archive-pst-will-not-open-1794659867-2/)
- [PST Backup While Outlook Is Open: Lock, Copy, and Verify](https://outlook-pst.handytasklab.com/guides/outlook-pst-archive-help-outlook-pst-backup-1794645750-4/)
- [PST Backup While Outlook Open: Diagnose the Lock First](https://outlook-pst.handytasklab.com/guides/outlook-pst-archive-help-outlook-pst-backup-while-outlook-open-1794659878-5/)
- [Outlook PST Corrupt File Error: Diagnose Before Repair](https://outlook-pst.handytasklab.com/guides/outlook-pst-archive-help-outlook-pst-corrupt-file-error-1794659896-10/)

### iPhone Photo Export Help ([Hub](https://iphone-photo-export.handytasklab.com/))

- [iPhone Export Missing Files or Live Photos: Reconcile the Count](https://iphone-photo-export.handytasklab.com/guides/iphone-photo-export-external-drive/)
- [iPhone Export to ExFAT Drive: Fix 'Not Writable' Errors](https://iphone-photo-export.handytasklab.com/guides/iphone-photo-export-external-drive-iphone-export-external-drive-exfat-1794661361-2/)
- [Reconcile an Interrupted iPhone Export With Missing Live Photos](https://iphone-photo-export.handytasklab.com/guides/iphone-photo-export-external-drive-iphone-export-interrupted-or-live-phot-1794652490-2/)
- [iPhone Photo Dates Changed After Export: Fix Timestamp Shifts](https://iphone-photo-export.handytasklab.com/guides/iphone-photo-export-external-drive-iphone-photo-dates-changed-after-expor-1794661420-14/)
- [iPhone Photo Export Hangs at Preparing: Fix the Stall Fast](https://iphone-photo-export.handytasklab.com/guides/iphone-photo-export-external-drive-iphone-photo-export-hangs-at-preparing-1794661369-4/)

### UTM Windows 11 ARM Help ([Hub](https://utm-windows.handytasklab.com/))

- [UTM Windows 11 ARM No Disk: Virtio Driver and Disk Fix](https://utm-windows.handytasklab.com/guides/utm-windows-11-arm-mac/)
- [UTM Network Not Working: Fix the Missing Windows 11 ARM NIC](https://utm-windows.handytasklab.com/guides/utm-windows-11-arm-mac-utm-network-not-working-1794645967-5/)
- [UTM Shared Folder Not Working: Fix Missing Windows Drive](https://utm-windows.handytasklab.com/guides/utm-windows-11-arm-mac-utm-shared-folder-not-working-1794645952-3/)
- [UTM Snapshots Not Restoring: Fix Stalled Windows 11 ARM Restore](https://utm-windows.handytasklab.com/guides/utm-windows-11-arm-mac-utm-snapshots-not-restoring-1794660814-1/)
- [UTM Virtual Machine Slow: Windows 11 ARM Shutdown and Disk Fixes](https://utm-windows.handytasklab.com/guides/utm-windows-11-arm-mac-utm-virtual-machine-slow-1794645983-7/)

---
[Back to README](../README.md) &middot; [HandyTaskLab Full Directory](https://handytasklab.com/guides/)
