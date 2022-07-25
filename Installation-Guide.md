# Pre-Install

This EFI does not include SMBIOS values and ROM. First fill it up before using!
You can use [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) to generate the numbers.

## BIOS Settings

* Secure Boot Control: Off
* LAN PXE OPROM: Off

## Replacing NVMe SSD

To use macOS with pm991 installed, follow this [link](https://github.com/tylernguyen/x1c6-hackintosh/issues/43) to add `HackrNVMeFamily.kext` and `SSDT-NVME.aml` to your EFI. To boot on pm991, install macOS on a compatible drive and clone the partition to pm991.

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

## Set DVMT pre-allocated to 64M

This is needed to enable 4K display output.
Values below are only applicable for NT350XCR/350XCJ with BIOS version P00RFS.
**Double check your BIOS version!! Wrong offset might brick your machine!!**

|Item|Address|Configuration|Options|Default|Recommended|
|:---:|:---:|:---:|:---:|:---:|:---:|
|DVMT Pre-Allocated Video Memory|0xF5|SaSetup|0x0:0M, 0x1:32M, 0x2:64M|0x1|0x2|
|DVMT Total GFX Memory|0xF6|SaSetup|0x1:128M, 0x2:256M, 0x3:MAX|0x2|0x3|

Boot [modified GRUB](https://github.com/datasone/grub-mod-setup_var) and type following commands:

```grub
setup_var_cv SaSetup 0xf5 0x1 0x2
setup_var_cv SaSetup 0xf6 0x1 0x3
```

After setting DVMT to 64M, you can remove `framebuffer-unifiedmem` property from `DeviceProperties`.
