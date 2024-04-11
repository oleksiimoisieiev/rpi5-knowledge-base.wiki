bblayers.conf

> BBPATH = "${TOPDIR}"
> BBFILES ?= ""

> BBLAYERS ?= " \
>   /home/amoiseev/work/rpi5/yocto/poky/meta \
>   /home/amoiseev/work/rpi5/yocto/poky/meta-poky \
>   /home/amoiseev/work/rpi5/yocto/poky/meta-yocto-bsp \
>   /home/amoiseev/work/rpi5/yocto/meta-raspberrypi \
>   /home/amoiseev/work/rpi5/yocto/meta-openembedded/meta-oe \

local.conf should be updated with: 

> ENABLE_UART = "1"
> MACHINE = "raspberrypi5"

# Layers

> git://git.yoctoproject.org/poky - scartchgap  
> git://git.yoctoproject.org/meta-raspberrypi - master  
> https://git.openembedded.org/meta-openembedded - scartchgap  

# build

> bitbake core-image-minimal