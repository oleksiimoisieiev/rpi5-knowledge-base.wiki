# XEN sources

repo: https://github.com/xen-troops/xen.git

branch: xen-4.19-xt0.1

# XEN build

Follow instructions in INSTALL document.

# XEN boot

Copy *xen* binary to RPI5 boot partition.

In RPI5 config.txt file select '''xen''' binary to boot instead of standard kernel.

```
{noformat}
<syntaxhighlight lang="console">
[all]
#dtparam=uart0_console
enable_uart=1
pciex4_reset=0
#kernel=zephyr.bin
kernel=u-boot.bin
#kernel=xen
#kernel=zephyrh.bin
uart_2ndstage=1
</syntaxhighlight>
{noformat}
```