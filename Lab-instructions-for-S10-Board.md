# Introduction
Due to travel restrictions during the coronavirus lockdown, the Stratix 10 SoC development kit for Graphcore development work is in a temporary location to enable continued physical access. 
 
## Board physical configuration
The board is configured with Ethernet, USB and PCI Express interfaces connected, and a relay board controlling boot mode and power.  


# Connecting to the lab server
## Access request
Access to the lab server is available remotely after obtaining an account as follows:
1.	Request a lab login account from Kris.chaplin@intel.com , providing a requested username and public SSH key.
2.	You will be provided with a temporary password.  This will not allow you to login to the SSH account, but is required for other actions such as sudo access when logged in.  Please change this password with the passwd tool after first login. 
3.	With great power comes great responsibility.  Please do not abuse sudo privileges, and only use this to get out of trouble (killing a user’s minicom session that they forgot to stop) and for extracting root file systems.

Once you have an account, you can login to the server using the following hostname and port using your SSH certificate and requested username.  Please note that login is with certificate only.  Passwords will not be accepted via SSH.

lab.kernelgeek.org SSH port 43022

## Environment setup
In order to use JTAG and Quartus tools for FSBL insertion into a bitstream, as well as ARM-DS license, the following environment variables and paths are required:

`export LM_LICENSE_FILE=/opt/licenses/1c697aa15213_1633080370574.dat`

`export QUARTUS_ROOTDIR=/opt/intelFPGA_pro/21.3/quartus`

`export PATH=/opt/linaro/bin:$QUARTUS_ROOTDIR/bin:$PATH`

`export PATH=/opt/riscv-none-embed-gcc/8.3.0-1.1/bin:$PATH`

`export PATH=/opt/eclipse:$PATH`

`export PATH=$QUARTUS_ROOTDIR/../syscon/bin:$PATH`


## Connecting to the board.
The board is a shared resource, and there is only one of them.  Please ensure that nobody else is using the board through _[tbd mechanism - calendar? Teams?]_
Start a minicom session in one terminal (“`minicom ttyUSB1`”) , and in another terminal, power on the board with the following command:
`/opt/tools.s10_on_qspi.sh`
This command will power off the board if already on, set the correct mode pins for operation and then power on the board.  It is expected to see console output on Minicom at this stage, as u-boot starts up.


By default, the board is setup to boot from TFTP for the kernel and device tree and nfs mount the root filesystem.

## Network, power and USB connectivity
The Stratix 10 SoC development board is connected to the same LAN as the lab server.  The server and board have NAT-translated access to the internet as a shared resource.  Inbound connectivity to the lab machine is via SSH on port 43022 remotely and port 22 locally.
File storage
Files can be stored in your home directory and also on /nfs and /var/lib/tftpboot .  Please use unique names or folders to store your work.  Files can be copied using scp from your remote machine.

## Booting the board
Boot of the board is via QSPI boot flash or JTAG bitstream only.  Either of these methods requires a bitstream to be available that contains the U-boot SPL first stage boot loader along with the FPGA configuration image.  The QSPI device is pre-configured with a sample bitstream and FSBL to enable the board to boot.  Bitstreams can be used to more rapidly test FSBL modifications without writing to QSPI, and also for recovery.
To boot from QSPI, run the script file:
/opt/tools/s10_on_qspi.sh
To boot from JTAG, run the script file:
/opt/tools/s10_on_jtag.sh
And then load the bitstream of your choice with the Quartus programming tools.

## U-boot Environment
A default environment is setup on the board.  The environment is stored in a sector of the SD card and remains constant over boots.  The following environment variables have been setup as reference - the bold ones at the top are the most likely to be adjusted during testing and development, but feel free to change things as needed.  If an environment is important, please save it to a file also, as instructed in “Saving a u-boot environment to a file on the SD card”:

`bootcmd=setenv ipaddr 192.168.1.223; setenv serverip 192.168.1.43; bridge enable; tftp 0x0c100000 ase_s10/ase.bin; go 0x0c100000; tftp ${loadaddr} ase_s10/${bootfile}; run mmcfitboot`

`bootargs=earlycon panic=-1 root=/dev/nfs rw nfsroot=192.168.1.43:/nfs/gc/rootfs,nolock,vers=4,tcp ip=dhcp`

`bootfile=kernel.itb`

`baudrate=115200`

`board_id=0`

`bootdelay=5`

`bootimagesize=0x01F00000`

`fatscript=if fatload mmc 0:1 ${scriptaddr} ${scriptfile};then source ${scriptaddr}:script; fi`

`fdt_addr=8000000`

`fdtcontroladdr=7fa3e520`

`fdtimage=socfpga_stratix10_socdk.dtb`

`fdtimagesize=0x00010000`

`linux_qspi_enable=if sf probe; then echo Enabling QSPI at Linux DTB...;fdt addr ${fdt_addr}; fdt resize;fdt set /soc/spi@ff8d2000 status okay;if fdt set 
/soc/clocks/qspi-clk clock-frequency ${qspi_clock}; i`

`loadaddr=0x2000000`

`mmcboot=setenv bootargs earlycon panic=-1 root=${mmcroot} rw rootwait;booti ${loadaddr} - ${fdt_addr}`

`mmcfitboot=bootm ${loadaddr}`

`mmcfitload=mmc rescan;load mmc 0:1 ${loadaddr} ${bootfile}`

`mmcload=mmc rescan;load mmc 0:1 ${loadaddr} ${bootfile};load mmc 0:1 ${fdt_addr} ${fdtimage}`

`mmcroot=/dev/mmcblk0p2`

`nandboot=setenv bootargs earlycon panic=-1 root=${nandroot} rw rootwait rootfstype=jffs2; booti ${loadaddr} - ${fdt_addr}`

`nandfitboot=setenv bootargs earlycon panic=-1 root=${nandroot} rw rootwait rootfstype=jffs2; `

`nfsroot=/nfs/gc/rootfs`

`bootm ${loadaddr}`

`nandfitload=nand read ${loadaddr} kernel`

`nandload=nand read ${loadaddr} kernel; nand read ${fdt_addr} dtb`

`nandroot=/dev/mtdblock5`

`qspi_clock=<0x17d78400>`

`qspiboot=setenv bootargs earlycon root=/dev/mtdblock1 rw rootfstype=jffs2 rootwait;booti ${loadaddr} - ${fdt_addr}`

`qspibootimageaddr=0x020E0000`

`qspifdtaddr=0x020D0000`

`qspifitboot=setenv bootargs earlycon root=/dev/mtdblock1 rw rootfstype=jffs2 rootwait;bootm ${loadaddr}`

`qspifitload=sf read ${loadaddr} ${qspibootimageaddr} ${bootimagesize}`

`qspiload=sf read ${loadaddr} ${qspibootimageaddr} ${bootimagesize};sf read ${fdt_addr} ${qspifdtaddr} ${fdtimagesize}`

`rsu_log_level=7`

`rsu_status=rsu dtb; rsu display_dcmf_version; rsu display_dcmf_status; rsu display_max_retry`

`scriptaddr=0x02100000`

`scriptfile=u-boot.scr`

`smc_fid_rd=0xC2000007`

`smc_fid_upd=0xC2000009`

`smc_fid_wr=0xC2000008`

`socfpga_legacy_reset_compat=1`

`stderr=serial0@ffc02000`

`stdin=serial0@ffc02000`

`stdout=serial0@ffc02000`

Any environment variable can be changed (please don’t change bootdelay to 0 - that’s hard to recover from), and can be saved across boots by using 
`saveenv`
Saving a u-boot environment to a file on the SD card
To preserve a set of environment variables for future use, and to mitigate others using saveenv and overwriting them, you can also save your environment to a uniquely-named file:

`env export -c 0x04000000 `

`fatwrite mmc 0:1 0x04000000 myenv.env $filesize`

On a future boot, this can then be recovered with the following commands:

`fatread mmc 0:1 0x05000000 myenv.env `

`env import -c 0x05000000 $filesize`

You can then of course save them with saveenv to persist.  The file “default.env” has been created with the default environment variables.
