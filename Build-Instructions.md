[**HOME**](Home) » Build instructions

(Building Linux kernel ASE driver)[Building ASE]  
(Building rootfs apps talking to ASE driver)[Building rootfs apps]  

# Fetching a tool-chain

We are using a tool chain from U-Boot [*readme*](https://source.denx.de/u-boot/u-boot/-/blob/master/tools/buildman/README). Quick steps are:

```text
$ ./buildman --fetch-arch=list
Checking: https://www.kernel.org/pub/tools/crosstool/files/bin/x86_64/9.2.0/
Checking: https://www.kernel.org/pub/tools/crosstool/files/bin/x86_64/7.3.0/
Checking: https://www.kernel.org/pub/tools/crosstool/files/bin/x86_64/6.4.0/
Checking: https://www.kernel.org/pub/tools/crosstool/files/bin/x86_64/4.9.4/
Available architectures: aarch64 alpha am33_2.0 arc arm bfin c6x cris csky frv h8300 hppa hppa64 i386 ia64 linux m32r m68k microblaze mips mips64 nds32 nds32le nios2 or1k powerpc powerpc64 ppc64le riscv32 riscv64 s390 sh2 sh4 sparc sparc64 tilegx tilepro x86_64 xtensa
```

```text
$ ./buildman --fetch-arch=aarch64  
Downloading toolchain for arch 'aarch64'  
Checking: https://www.kernel.org/pub/tools/crosstool/files/bin/x86_64/9.2.0/  
Downloading: https://www.kernel.org/pub/tools/crosstool/files/bin/x86_64/9.2.0/x86_64-gcc-9.2.0-nolibc-aarch64-linux.tar.xz  
 Unpacking to: /home/marek/.buildman-toolchains  
Testing  
      - looking in '/home/marek/.buildman-toolchains/gcc-9.2.0-nolibc/aarch64-linux/.'  
      - looking in '/home/marek/.buildman-toolchains/gcc-9.2.0-nolibc/aarch64-linux/bin'  
         - found '/home/marek/.buildman-toolchains/gcc-9.2.0-nolibc/aarch64-linux/bin/aarch64-linux-gcc'  
      - looking in '/home/marek/.buildman-toolchains/gcc-9.2.0-nolibc/aarch64-linux/usr/bin'  
Tool chain test:  OK, arch='aarch64', priority 5
```

# Setting the environment

ARCH and CROSS_COMPILE must be set. Tyically we place them to ~/.bashrc

```text
export PATH=/opt/linaro/bin:$PATH
export ARCH=arm64                             
export CROSS_COMPILE=aarch64-none-linux-gnu-  
```

# Extender defconfigs    

To build extender driver use one of the two defconfigs, debug or production, extender_debug_defconfig or and extender_defconfig respectively. The debug enables some from the kernel hacking features while the production don't.

```text
make extender_defconfig
make -j 8 ARCH=arm64 CROSS_COMPILE=aarch64-linux-
```

where *-j* is the number of CPUs to be used in parallel for building.