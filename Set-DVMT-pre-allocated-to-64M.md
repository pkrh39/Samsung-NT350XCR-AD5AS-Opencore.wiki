This is needed to enable 4K display output.
Values below are only applicable for NT350XCR/350XCJ with BIOS version P00RFS and P01RFS.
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

After setting DVMT to 64M, you can remove `framebuffer-stolenmem` property from `DeviceProperties`.
