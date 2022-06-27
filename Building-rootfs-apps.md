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

`build.sh` does two things for us: builds all the apps on the host using [aarch64 tool chain](https://gitlab.shared.pub.tds.tieto.com/AsePhaseTwo/linux-socfpga-ase-5-4/-/wikis/Build%20Instructions#setting-the-environment) and copies them and the scripts to the rootfs. As we have used three rootfs we copy to the three of them.

