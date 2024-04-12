# u-boot sources

**repo:** https://source.denx.de/u-boot/u-boot.git

**branch:** master

**commit:** 2d357e4dbea0dd2fd23002bdf2e18f901aec2d99

# u-boot build

Follow instructions in **doc/board/broadcom/raspberrypi.rst** document.

```
make rpi_arm64_defconfig CROSS_COMPILE=<path>/zephyr-sdk-0.16.3/aarch64-zephyr-elf/bin/aarch64-zephyr-elf-
make CROSS_COMPILE=<path>/zephyr-sdk-0.16.3/aarch64-zephyr-elf/bin/aarch64-zephyr-elf-
```

# u-boot boot

Copy **u-boot.bin** binary to RPI5 boot partition.

In RPI5 **config.txt** file select **u-boot.bin** binary to boot instead of standard kernel.

```
[all]
enable_uart=1
uart_2ndstage=1
kernel=u-boot.bin
```

# u-boot boot log

```
NOTICE:  BL31: v2.6(release):v2.6-239-g2a9ede0bd
NOTICE:  BL31: Built : 14:26:57, Jun 22 2023

U-Boot 2024.04-00549-g2d357e4dbe (Apr 12 2024 - 16:01:24 +0300)

DRAM:  1020 MiB (effective 8 GiB)
mbox: Header response code invalid
RPI 5 Model B (0xd04170)
Core:  21 devices, 10 uclasses, devicetree: board
MMC:   mmc@fff000: 0, mmc@1100000: 1
Loading Environment from FAT... Unable to read "uboot.env" from mmc0:1... 
In:    serial,usbkbd
Out:   serial,vidconsole
Err:   serial,vidconsole
mbox: Header response code invalid
bcm2835: Could not query MAC address
Net:   No ethernet found.
starting USB...
No working controllers found
Hit any key to stop autoboot:  0 
U-Boot> 
```

# u-boot Linux kernel boot

Below u-boot scrip will boot standard RPI5 Linux kernel. Note that boot uses FDT prepared by RPI5 firmware and placed at ${fdt_addr}.
It's also required to set **kernel_comp_addr_r** and **kernel_comp_size** to boot compressed kernel.
```
setenv kernel_comp_addr_r 0x0A000000
setenv kernel_comp_size 12000000
fatload mmc 0 ${kernel_addr_r} kernel_2712.img
booti ${kernel_addr_r} - ${fdt_addr}
```

# u-boot links

[PATCH v5 0/7] rpi5: initial support
https://lists.denx.de/pipermail/u-boot/2024-January/544224.html

https://hechao.li/2021/12/20/Boot-Raspberry-Pi-4-Using-uboot-and-Initramfs/

https://forums.raspberrypi.com/viewtopic.php?t=330177

https://stackoverflow.com/questions/69899667/raspberry-pi-4b-u-boot-bootloader-device-tree-addresses-dtb

