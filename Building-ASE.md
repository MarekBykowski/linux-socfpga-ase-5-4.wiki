# Extender defconfigs    

To build extender driver use one of the two defconfigs, debug extender_debug_defconfig or production extender_defconfig respectively. The debug defconfig enables some from the kernel hacking features while the production don't.

```text
make extender_defconfig
make -j 8 ARCH=arm64 CROSS_COMPILE=aarch64-linux-
```

where *-j* is the number of CPUs to be used in parallel for building.