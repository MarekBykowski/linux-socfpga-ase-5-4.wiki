[**HOME**](Home) » User manual

# Trace events

# Test extender

There has been built extnesive test suite testing the extender driver both from el0 and el1. To use clone the testset repository https://gitlab.shared.pub.tds.tieto.com/AsePhaseTwo/ase_facilities.git.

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

