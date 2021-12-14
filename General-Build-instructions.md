# General build instructions
## Arm-trusted firmware

```
git clone https://github.com/altera-opensource/arm-trusted-firmware
cd arm-trusted-firmware
git checkout -f -b demo 22e72eb
make realclean; make bl31 CROSS_COMPILE=aarch64-linux-gnu- PLAT=stratix10 DEPRECATED=1 HANDLE_EA_EL3_FIRST=0
cd ..
```

## Linux
```
git clone git@github.com:KrisChaplin/linux-socfpga-ase.git
cd linux-socfpga-ase
git checkout extender-memtest-5.10
export ARCH=arm64
export CROSS_COMPILE=aarch64-none-linux-gnu-
make defconfig
make -j 24
cd ..
```

## u-boot
```
git clone httsp://github.com/altera-opensource/u-boot-socfpga.git
cd u-boot-socfpga
git checkout -f -b demo 7340de1
git am ../patches/u-boot/*.patch
export CROSS_COMPILE=aarch64-linux-gnu-; export ARCH=arm
make mrproper && make socfpga_stratix10_atf_defconfig
ln -s ../arm-trusted-firmware/build/stratix10/release/bl31.bin .
ln -s ../linux-socfpga-ase/arch/arm64/boot/Image .
ln -s ../linux-socfpga-ase/arch/arm64/boot/dts/altera/socfpga_stratix10_socdk.dtb linux.dtb
wget https://releases.rocketboards.org/release/2021.04/gsrd/agilex_gsrd/u-boot.txt
make -j 48
cp -v *.itb /srv/tftp/ase_s10/
cd ..
```


# U-boot patches for ASE and bridge enable support
## 0001-Config-Add-bridge-enable-to-Stratix-10-bootcmd-and-c.patch
```
From 37a0c7dd465e4d2b0b2f5210d68f624e82950391 Mon Sep 17 00:00:00 2001
From: Kris Chaplin <kris.chaplin@linux.intel.com>
Date: Wed, 1 Dec 2021 08:49:53 +0000
Subject: [PATCH 1/2] Config: Add bridge enable to Stratix 10 bootcmd and
 change to tftp load

Signed-off-by: Kris Chaplin <kris.chaplin@linux.intel.com>
---
 configs/socfpga_stratix10_atf_defconfig | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)

diff --git a/configs/socfpga_stratix10_atf_defconfig b/configs/socfpga_stratix10_atf_defconfig
index 5946e31045..9be8e73c24 100644
--- a/configs/socfpga_stratix10_atf_defconfig
+++ b/configs/socfpga_stratix10_atf_defconfig
@@ -22,7 +22,7 @@ CONFIG_BOOTDELAY=5
 CONFIG_USE_BOOTARGS=y
 CONFIG_BOOTARGS="earlycon panic=-1"
 CONFIG_USE_BOOTCOMMAND=y
-CONFIG_BOOTCOMMAND="run fatscript; run mmcfitload; run mmcfitboot"
+CONFIG_BOOTCOMMAND="setenv ipaddr 192.168.1.223; setenv serverip 192.168.1.43; bridge enable; tftp ${loadaddr} ase_s10/${bootfile}; run mmcfitboot"
 CONFIG_SPL_CRC32_SUPPORT=y
 CONFIG_SPL_SPI_LOAD=y
 CONFIG_SPL_ATF=y
--
2.25.1
```

## 0002-Add-ASE-to-tftp-boot-command.patch
```
From db24086a7d82a03c66c87106e4de86c7c9c1a078 Mon Sep 17 00:00:00 2001
From: Kris Chaplin <kris.chaplin@linux.intel.com>
Date: Tue, 7 Dec 2021 16:11:29 +0000
Subject: [PATCH 2/2] Add ASE to tftp boot command

Signed-off-by: Kris Chaplin <kris.chaplin@linux.intel.com>
---
 configs/socfpga_stratix10_atf_defconfig | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)

diff --git a/configs/socfpga_stratix10_atf_defconfig b/configs/socfpga_stratix10_atf_defconfig
index 9be8e73c24..67e78adf2c 100644
--- a/configs/socfpga_stratix10_atf_defconfig
+++ b/configs/socfpga_stratix10_atf_defconfig
@@ -22,7 +22,7 @@ CONFIG_BOOTDELAY=5
 CONFIG_USE_BOOTARGS=y
 CONFIG_BOOTARGS="earlycon panic=-1"
 CONFIG_USE_BOOTCOMMAND=y
-CONFIG_BOOTCOMMAND="setenv ipaddr 192.168.1.223; setenv serverip 192.168.1.43; bridge enable; tftp ${loadaddr} ase_s10/${bootfile}; run mmcfitboot"
+CONFIG_BOOTCOMMAND="setenv ipaddr 192.168.1.223; setenv serverip 192.168.1.43; bridge enable; tftp 0x0c100000 ase_s10/ase.bin; go 0x0c100000; tftp ${loadaddr} ase_s10/${bootfile}; run mmcfitboot"
 CONFIG_SPL_CRC32_SUPPORT=y
 CONFIG_SPL_SPI_LOAD=y
 CONFIG_SPL_ATF=y
--
2.25.1
```


