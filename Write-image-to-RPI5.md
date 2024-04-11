# Start imager

Start the following command to install imager on ubuntu

sudo snap install rpi-imager

Run **imager** and start raspberry pi tool

https://www.raspberrypi.com/documentation/computers/getting-started.html

## To start with the uart do the following changes to config.txt:

  dtparam=uart0_console  
  enable_uart=1

This change should be done to config.txt on sd card

to see bootloader please add the following

  uart_2ndstage=1

## To start with custom kernel do the following changes to config.txt:

kernel=u-boot.bin

or

kernel=zephyr.bin
