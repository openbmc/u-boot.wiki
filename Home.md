Welcome to the u-boot wiki!

# Development 

## In progress 

* Aspeed architecture framework for the G4/G5
 * cleaning up config options. see [commit](https://github.com/legoater/u-boot/commit/91613343a6d9fa22cf41af54132ee3d3d2fa527e) which did the merge with the initial patch.
 * add CONFIG_OF_CONTROL and CONFIG_OF_LIBFDT

* Hacks to remove
 * loading ramdisk to RAM [hack](https://github.com/legoater/u-boot/commit/2a96217c4031f0ede7a636cc19e096d4b7382ae4). It seems to be a U-Boot issue when dealing with ramdisk. Adding a device tree would help. 
 * spi-nor driver [hack](https://github.com/legoater/u-boot/commit/58d9bb7f4409ca058eca0c28f30bd91d8a7afbdb) 
 * mmu disablement [hack](https://github.com/legoater/u-boot/commit/d7eafea4b90970ce078161db0c35ad79b45a7e26) for the ARM1176 

* Drivers 
 * fdt support, required for drivers
 * spi-nor driver, must have for environment. see [SPI-NOR/MTD addition](http://lists.denx.de/pipermail/u-boot/2016-October/269101.html).
 * [ftgmac100](https://github.com/legoater/u-boot/commit/c8fc9ba74181a467c54e742ddabefee4eaf30c19) driver
 * I2C driver (Maxim)
 * NCSI support

* Boards
 * Zaius support

## Not for mainline 

* [aspeednic](https://github.com/legoater/u-boot/commit/d88c7a82e6791e05f149772ef7a4a7df259dda63) driver, but has NCSI support

# Upstream

## target for v2017.03

* aspeed architecture framework for the G4/G5
* no mmu disablement hack.

## v2016.11

* cdrx dev branch on [v2016.11-rc2](https://github.com/legoater/u-boot/commits/v2016.11-aspeed-openbmc)

## v2016.07
* openbmc [stable](https://github.com/openbmc/u-boot/commits/v2016.07-aspeed-openbmc) branch.
