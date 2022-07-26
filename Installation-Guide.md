# Pre-Install

This EFI does not include SMBIOS values and ROM. First fill it up before using!
You can use [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) to generate the numbers.

## BIOS Settings

* Secure Boot Control: Off
* LAN PXE OPROM: Off

## Replacing NVMe SSD

To use macOS with pm991 installed, get `HackrNVMeFamily.kext` from [here](https://github.com/tylernguyen/x1c6-hackintosh/issues/43#issuecomment-609677868) and add  to your EFI&config and enable `SSDT-NVME.aml` in `config.plist`. To boot on pm991, install macOS on a compatible drive and clone the partition to pm991.

If you want to replace the NVMe drive, avoid PM981,PM991,Micron 2200S, and SK Hynix PC711.

# Post-Install

## Sleep Settings

### Necessary Config

This is required for proper sleep on macOS. Otherwise the machine will wake up automatically during sleep.

Open Terminal.app and type these in:

```bash
sudo pmset -a powernap 0
sudo pmset -a proximitywake 0
sudo pmset -a tcpkeepalive 0
```

### Recommended Power Config

This is the power config I use. Device will go into hibernation after 2 hours of sleep.

```bash
sudo pmset -a powernap 0
sudo pmset -a proximitywake 0
sudo pmset -a tcpkeepalive 0
sudo pmset -a standby 1
sudo pmset -a standbydelayhigh 7200
sudo pmset -a standbydelaylow 7200
sudo pmset -a hibernatemode 3
sudo pmset -c womp 0
```
