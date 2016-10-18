Welcome to the u-boot wiki!

# Development 

## In progress 

* Aspeed architecture framework for the G4/G5
 * cleaning up config options. see these [commits](https://github.com/legoater/u-boot/commits/v2016.11-aspeed-openbmc). The plan is to merge them all in the initial patch.
 * add CONFIG_OF_CONTROL and CONFIG_OF_LIBFDT

* Hacks to remove
 * loading ramdisk to RAM [hack](https://github.com/legoater/u-boot/commit/21d5287a6c36219cbcc7524c140b29c6f4dc6082). It seems to be a U-Boot issue when dealing with ramdisk. Adding a device tree would help. 
 * spi-nor driver hacks should be moved to their own patch. 
 * mmu disablement [hack](https://github.com/legoater/u-boot/commit/50812645a37b067a7346a924da3e9e0bc1d29eb9) for the ARM1176 

* Drivers 
 * fdt support, required for drivers
 * spi-nor driver, must have for environment. see [SPI-NOR/MTD addition](http://lists.denx.de/pipermail/u-boot/2016-October/269101.html).
 * ftgmac100 driver 
 * I2C driver (Maxim)
 * NCSI support

## Not for mainline 

* aspeednic driver, but has NCSI support

# Upstream

## target for v2017.03

* aspeed architecture framework for the G4/G5
* no mmu disablement hack.

## In v2016.11

* Starting
