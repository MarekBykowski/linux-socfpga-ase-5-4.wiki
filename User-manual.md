[**HOME**](Home) » User manual

# Trace events

The extender has been fitted with the trace events. To use them you should enable them beforehand. As some of the events get logged to the buffer at boot-up you may enable them from bootargs
`bootargs = [...] trace_event=intel_extender`. An example log from the buffer may look like that:

```text
root@agilex:~# cat /sys/kernel/debug/tracing/trace
# tracer: nop
#
# entries-in-buffer/entries-written: 12/12   #P:4
#
#                                _-----=> irqs-off
#                               / _----=> need-resched
#                              | / _---=> hardirq/softirq
#                              || / _--=> preempt-depth
#                              ||| /     delay
#           TASK-PID     CPU#  ||||   TIMESTAMP  FUNCTION
#              | |         |   ||||      |         |
       swapper/0-1       [002] ....     0.758072: extender_fault_handler_entry: (el1) unable to handle paging request at VA ffffbd8000083060
       swapper/0-1       [002] d..1     0.759055: extender_list_free_to_allocated: (el1) win0: entry: VA ffffbd8000000000 -> PA 2000000000
       swapper/0-1       [002] ....     0.759068: extender_fault_handler_exit: (el1) resolved paging request at VA ffffbd8000083060
       swapper/0-1       [002] ....     0.759186: extender_fault_handler_entry: (el1) unable to handle paging request at VA ffffbd8020100082
       swapper/0-1       [002] d..1     0.760148: extender_list_free_to_allocated: (el1) win1: entry: VA ffffbd8020000000 -> PA 2001000000
       swapper/0-1       [002] ....     0.760149: extender_fault_handler_exit: (el1) resolved paging request at VA ffffbd8020100082
   systemd-udevd-199     [002] ....    19.531709: extender_fault_handler_entry: (el1) unable to handle paging request at VA ffffbd8010000000
   systemd-udevd-199     [002] dn.1    19.563765: extender_list_free_to_allocated: (el1) win2: entry: VA ffffbd8010000000 -> PA 2002000000
   systemd-udevd-199     [002] ....    19.567175: extender_fault_handler_exit: (el1) resolved paging request at VA ffffbd8010000000
   systemd-udevd-199     [002] ....    19.950756: extender_fault_handler_entry: (el1) unable to handle paging request at VA ffffbd8012000000
   systemd-udevd-199     [002] dn.1    19.982520: extender_list_free_to_allocated: (el1) win3: entry: VA ffffbd8012000000 -> PA 2003000000
   systemd-udevd-199     [002] ....    19.982660: extender_fault_handler_exit: (el1) resolved paging request at VA ffffbd8012000000
```

To learn more on trace events read on:
Part 1 : http://lwn.net/Articles/379903/   
Part 2 is http://lwn.net/Articles/381064/  
Part 3 is http://lwn.net/Articles/383362/  

# Test extender

To test the extender there has been built an extensive test suite testing the extender driver both from el0 and el1. To use it clone the testset repository `https://gitlab.shared.pub.tds.tieto.com/AsePhaseTwo/ase_facilities.git.` It contains a couple of facilities but the most of use to us is extender_el0 that includes: 

```text
$ tree -f
.
├── ./extender_el0
│   ├── ./extender_el0/Makefile
│   ├── ./extender_el0/Makefile_el0
│   ├── ./extender_el0/build.sh
│   ├── ./extender_el0/devmem
│   ├── ./extender_el0/devmem.c
│   ├── ./extender_el0/devmem1
│   ├── ./extender_el0/mmap_el0
│   ├── ./extender_el0/mmap_el0.c
│   ├── ./extender_el0/rdma_lots_of_tests.sh
│   ├── ./extender_el0/rdma_pingpong_test.sh
│   └── ./extender_el0/run.sh
├── ./from_graphcore
├── ./mmap_shared
├── ./tracing
└── ./vma

7 directories, 43 files
```

`build.sh` builds on the host using the aarch64 tool chain provided~

```text
export PATH=/opt/linaro/bin:$PATH
export ARCH=arm64                             
export CROSS_COMPILE=aarch64-none-linux-gnu-  

```
 and copies all to the rootfs. As we have been using the three rootfs we copy to three rootfs.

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

Once on the target run `source /run.sh`:

```text
root@agilex:~# source /run.sh                                                                
/home/root:/:/usr/local/bin:/usr/bin:/bin:/usr/local/sbin:/usr/sbin:/sbin                    
##### System Info #####                                                                      
High_RAM = 0x006000000000                                                                    
Mid_RAM = 0x004000000000                                                                     
Low_RAM = 0x002000000000                                                                     
Top_RAM = 0x008000000000                                                                     
Cores = 4                                                                                    
#######################                                                                      
                                                                                             
### testcases_el0 ###                                                                        
el0_run_same_memtest_on_one_cpu Low_RAM                                                      
el0_run_same_memtest_on_each_cpu_in_sequence Low_RAM                                         
el0_run_same_memtest_on_each_cpu_in_sequence Mid_RAM                                         
el0_run_same_memtest_on_each_cpu_in_sequence High_RAM                                        
el0_run_same_memtest_on_each_cpu_in_sequence Top_RAM                                         
el0_run_same_memtest_on_each_cpu_in_parallel Low_RAM                                         
el0_run_same_memtest_on_each_cpu_in_parallel Mid_RAM                                         
el0_run_same_memtest_on_each_cpu_in_parallel High_RAM                                        
el0_run_same_memtest_on_each_cpu_in_parallel Top_RAM                                         
el0_run_each_memtest_on_each_cpu                                                             
                                                                                             
### testcases_el1 ###                                                                        
el1_run_on_one_cpu                                                                           
el1_run_on_two_cpu                                                                           
el1_run_on_three_cpu                                                                         
el1_run_on_four_cpu                                                                          
                                                                                             
### testcases_mixed_el0_and_el1 ###                                                          
el0_run_each_memtest_on_each_cpu:el1_run_on_three_cpu                                        
copy&paste to cmdline: "el0_run_each_memtest_on_each_cpu & el1_run_on_three_cpu"             
                                                                                             
### rdma tests ###                                                                           
el0_rdma_pingpong                                                                            
el0_rdma_lots_of_tests                                                                       
                                                                                             
### All in one tests ###                                                                     
run_all                                                                                      
```

What it tells is the System capabilites, namely how many CPUs have been brought up and what FPGA addresses the four RAMs are. Then it tells what testcases you can run. To run a test you can copy any test listed on the screen, paste to the cmdline and return. When you run `run_all` all the test listed will be run.

To illustrate, if you run `el1_run_on_one_cpu` running the memtest on one of the four CPUs testing all the available FPGA RAMs, if you enable debugging, `#define DEBUG`, and by some chances have the extender trace call stabbed, you may see something like that:

```text
root@agilex:~# el1_run_on_one_cpu

###### el1_run_on_cpu 1000 #######
[  155.400360] Write: 1 0 0 0
[  155.406225] Memtest - Processor 0 Base ffffbda000000000 Len 1000
[  155.412211] extender trace call:
[  155.415438] 1: intel_extender_el1_fault+0xa4/0x41c 
[  155.415449] 2: do_translation_fault+0x64/0x100
[  155.424731] 3: do_mem_abort+0x54/0xb0
[  155.428381] 4: el1_da+0x1c/0x90
[  155.431511] 5: intel_extender_do_memtest+0x90/0x100
[  155.436373] 6: flush_smp_call_function_queue+0xb0/0x160
[  155.441578] 7: generic_smp_call_function_single_interrupt+0x1c/0x24
[  155.447823] 8: handle_IPI+0x210/0x3b0
[  155.451478] intel-extender 2000000000.extender: (el1) unable to handle paging request at VA ffffbda000000000
[  155.462200] intel-extender 2000000000.extender: (el1) mapping offset from the great virt area 2000000000
[  155.471645] intel-extender 2000000000.extender: (el1) steer: CSR val 2000000000 @ first_in->control ffff80001003d020
[  155.482126] intel-extender 2000000000.extender:  el1: l: win4: free -> allocated: holds VA ffffbda000000000 -> PA 2004000000
[  155.493309] Processor 0 - 0 errors
root@agilex:~# 
```

At any time you can run `print_tests` printing again the all tests available.