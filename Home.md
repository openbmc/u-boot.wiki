Welcome to the u-boot wiki!

# Development 

## In progress 

* Aspeed architecture framework for the G4/G5
 * see initial [commit](https://github.com/legoater/u-boot/commit/9648e4da6cd610d4130e1fae5d6aaa65adbd4aad) which puts in place the Aspeed architecture for G4 and G5.
 * has a console, a timer, a reset but no driver 
 * config is clean enough 
 * may be still too many Aspeed definitions which we should continue to cleanup 
 * does misc lowlevel inits and DRAM calibration, which is **THE** problem
 
* rewrite of lowlevel_init : 
  * checkout this [branch](https://github.com/legoater/u-boot/commits/v2016.11-aspeed-openbmc-sdmc) for early work on this topic. 
  * Missing :  
    * DRAM calibration algo (using static calibration values does not seem to work)
    * AST2500 support

* Image type/device tree
 * add CONFIG_OF_CONTROL and CONFIG_OF_LIBFDT. This should fix ramdisk loading.
 * use FIT images (Rick)

* Hacks to remove
 * loading ramdisk to RAM [hack](https://github.com/legoater/u-boot/commit/4376f4f7b9d0b7176810a0da59fdd3e064a8b713). It seems to be a U-Boot issue when dealing with ramdisk. Adding device tree support should remove the hack. 
 * mmu disablement [hack](https://github.com/legoater/u-boot/commit/c17a8847ca6c1fa8b00c16bd78a70a61cc1f0569) for the ARM1176. **Fixed** with the latest tree.

* Drivers 
 * fdt support is required for new drivers
 * [spi-nor](https://github.com/legoater/u-boot/commit/8c97c9258410f5108b1b13372280f47eba8f5960) needs to be rewritten. See [SPI-NOR/MTD addition](http://lists.denx.de/pipermail/u-boot/2016-October/269101.html).
 * [ftgmac100](https://github.com/legoater/u-boot/commit/8385e09b2ac47ad71c39264ed71886f99b226d86) driver. Needs cleanups.
 * NCSI support (Gavin)
 * I2C driver (Maxim)

* Boards
 * Zaius support

## Not for mainline 

* [aspeednic](https://github.com/legoater/u-boot/commit/7b87915862d4036f419972ad4301f98328b27ef7) driver, but has NCSI support

# Upstream

## target for v2017.03

* Aspeed architecture framework for the G4/G5

## v2016.11

* cdrx dev branch on [v2016.11-rc3+](https://github.com/legoater/u-boot/commits/v2016.11-aspeed-openbmc)

## v2016.07
* openbmc [stable](https://github.com/openbmc/u-boot/commits/v2016.07-aspeed-openbmc) branch.
