[**HOME**](Home) » User manual

# Trace events

The extender has been fitted with the extensive trace events. To use them you should enable them beforehand. As some of the events get logged to the buffer at boot-up you may enable them from bootargs
`bootargs = [...] trace_event=intel_extender`. To learn more on trace events read on:

Part 1 : http://lwn.net/Articles/379903/   
Part 2 is http://lwn.net/Articles/381064/  
Part 3 is http://lwn.net/Articles/383362/  

# Test extender

To test the extender there has been built an extenesive test suite testing the extender driver both from el0 and el1. To use it clone the testset repository `https://gitlab.shared.pub.tds.tieto.com/AsePhaseTwo/ase_facilities.git.` It contains a couple of facilities but the most of use to us is extender_el0 that includes: 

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

`build.sh` builds on the host using the aarch64 tool chain provided and copies all to the rootfs. As we have been using the three rootfs we copy to the three.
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