[**HOME**](Home) » [**Build instructions**](Build-Instructions) » Clone the rootfs apps

# A clone of rootfs apps
To get a local copy of the rootfs apps source tree, either check out the tip of the ***master*** branch:

```
git clone -b master git@gitlab.shared.pub.tds.tieto.com:AsePhaseTwo/ase_facilities.git
```

# Building and deploying the apps and scripts:
```text
build.sh
```

`build.sh` builds all the apps on the host using [aarch64 tool chain](https://gitlab.shared.pub.tds.tieto.com/AsePhaseTwo/linux-socfpga-ase-5-4/-/wikis/Build%20Instructions#setting-the-environment) and copies them and the scripts to the rootfs. As we have used three rootfs we copy to all of them.

`build.sh` builds on the host using [aarch64 tool chain](https://gitlab.shared.pub.tds.tieto.com/AsePhaseTwo/linux-socfpga-ase-5-4/-/wikis/Build%20Instructions#setting-the-environment) provided and copies all to the rootfs. As we have been using the three rootfs we copy to three rootfs.

```text
marek@lab-nuc:~/ase_build_reference/5.4/linux-socfpga-ase/mmap/extender_el0$ ./build.sh 
+ [[ '' = \c\l\e\a\n ]]
+ _mk Makefile_el0
+ [[ Makefile_el0 = \c\l\e\a\n ]]
+ make clean -f Makefile_el0
rm -rf mmap_el0 devmem  *.o
+ make -f Makefile_el0
aarch64-linux-gnu-gcc -ggdb -std=gnu99 -O2 -pthread -Wall  mmap_el0.c -o mmap_el0
aarch64-linux-gnu-gcc -ggdb -std=gnu99 -O2 -pthread -Wall  devmem.c -o devmem
sudo cp run.sh mmap_el0 devmem /nfs/gc/rootfs
[sudo] password for marek: 
sudo cp run.sh mmap_el0 devmem /nfs/gc/angstrom
sudo cp run.sh mmap_el0 devmem /nfs/gc/angstrom3
+ make copy -f Makefile_el0
sudo cp run.sh mmap_el0 devmem /nfs/gc/rootfs
sudo cp run.sh mmap_el0 devmem /nfs/gc/angstrom
sudo cp run.sh mmap_el0 devmem /nfs/gc/angstrom3
```


