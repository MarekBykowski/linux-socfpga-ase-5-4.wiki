[**HOME**](Home) » [**Build instructions**](Build-Instructions) » Clone the repository

# A clone of Linux kernel repository

To get a local copy of the Linux kernel source tree, either check out the tip of the ***extender*** branch (should work for the most of time), or a specific tag (should work at all times but you may not get the latest changes). An example of cloning and checking out the ***extender*** branch is as follows:

```
git clone -b extender git@gitlab.shared.pub.tds.tieto.com:AsePhaseTwo/linux-socfpga-ase-5-4.git
```

# Extender defconfigs    

To build extender driver use one of the two defconfigs, debug extender_debug_defconfig or production extender_defconfig respectively. The debug defconfig enables some of the features from kernel hacking while the production defconfig doesn't have them.

```text
make extender_defconfig
make -j 8 ARCH=arm64 CROSS_COMPILE=aarch64-linux-
```

where *-j* is the number of CPUs to be used in parallel for building.