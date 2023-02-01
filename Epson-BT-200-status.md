Branch v2022.10-epson contains support for the Moverio BT-200 device

# omap4_embt2ws_defconfig
creates a bootloader with can be installed by
```
install-epson-bt200-sdcard.sh /dev/sdX
```
Commands like
```
ums 0 mmc 0 (for uSD)
ums 0 mmc 1 (for eMMC)
```
can be used to export storage via usb mass storage. That seems to work stable
Big problem: kernel hangs somewhere around some clock suspend during boot

This bootloader can also be chainloaded from the ancient factory u-boot by
```
fatload mmc 0:1 0x80800000 /u-boot.bin
go 0x80800000
```
that should ideally be stored in a sdboot.scr meeting certain requirements.
If u-boot is loaded this way, kernels will not hang like described above.
Explanation: something does the factory x-loader (better) which the new SPL
does not do. And it is not the RAM controller...

# omap4_embt2ws_xloader_defconfig

u-boot.bin (not img) can be stored at sector 512, factory x-loader at sector 256
and it will be able to boot kernels