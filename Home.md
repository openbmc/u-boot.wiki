Welcome to the u-boot wiki!

# Development 

## In progress 

* Aspeed architecture framework for the G4/G5
 * cleaning up config options. see [commit](https://github.com/legoater/u-boot/commit/b41d8b9fa79eeecd1569811b513621a310aaaf27) which did the merge with the initial patch.
 * rewrite a minimal lowlevel_init : 
    * LPC patching for ast2300 (we can kill that)
    * uart init (if SDRAM calibration is done. we can keep or move to a C file)
    * SDRAM calibration (we could use static calibration values instead)
    * SDRAM size calculation (may be we can move that in a C part)
    * video clock setting (one reg setting)
    * JTAG master (one reg setting) 
    * RMII/RGMII clock setting (one reg setting) 
    * GPIO massive reset (not sure if this is useful, should ask Andrew)
    * SPI Calibration (done in C, can be moved elsewhere)

* Image type/device tree
 * add CONFIG_OF_CONTROL and CONFIG_OF_LIBFDT ?
 * use FIT images
 * fix ramdisk loading

* Hacks to remove
 * loading ramdisk to RAM [hack](https://github.com/legoater/u-boot/commit/4376f4f7b9d0b7176810a0da59fdd3e064a8b713). It seems to be a U-Boot issue when dealing with ramdisk. Adding a device tree would help. 
 * spi-nor driver [hack](https://github.com/legoater/u-boot/commit/8c97c9258410f5108b1b13372280f47eba8f5960) 
 * mmu disablement [hack](https://github.com/legoater/u-boot/commit/c17a8847ca6c1fa8b00c16bd78a70a61cc1f0569) for the ARM1176 

* Drivers 
 * fdt support is required for new drivers
 * spi-nor driver, must have for environment. see [SPI-NOR/MTD addition](http://lists.denx.de/pipermail/u-boot/2016-October/269101.html).
 * [ftgmac100](https://github.com/legoater/u-boot/commit/8385e09b2ac47ad71c39264ed71886f99b226d86) driver
 * I2C driver (Maxim)
 * NCSI support

* Boards
 * Zaius support

## Not for mainline 

* [aspeednic](https://github.com/legoater/u-boot/commit/7b87915862d4036f419972ad4301f98328b27ef7) driver, but has NCSI support

# Upstream

## target for v2017.03

* aspeed architecture framework for the G4/G5
* no mmu disablement hack.

## v2016.11

* cdrx dev branch on [v2016.11-rc2](https://github.com/legoater/u-boot/commits/v2016.11-aspeed-openbmc)

## v2016.07
* openbmc [stable](https://github.com/openbmc/u-boot/commits/v2016.07-aspeed-openbmc) branch.
