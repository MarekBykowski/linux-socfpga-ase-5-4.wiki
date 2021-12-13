To run the simultaneous memory test example, at a shell of the target, run the following command:

```
echo 0000 > /dev/extender_memtest_device
     ^^^^
     |||\------ CPU3
     ||\------- CPU2
     |\-------- CPU1
     \--------- CPU0
```

replace a 0 with a 1 for each of the entries to run a memtest on that core - for example, to run just one memtest:

```
# echo 1000 > /dev/extender_memtest_device`
[ 8399.897630] Write: 1 0 0 0`
[ 8399.900377] Memtest - Processor 0 Base ffff800040000000 Offset 2000000000 Len 1000`
[ 8401.249441] Processor 0 - 0 errors`
```

to run two:
```
# echo 1100 > /dev/extender_memtest_device`
[ 8417.003328] Write: 1 1 0 0`
[ 8417.006099] Memtest - Processor 1 Base ffff800040000000 Offset 4000000000 Len 1000`
[ 8417.006103] Memtest - Processor 0 Base ffff800040000000 Offset 2000000000 Len 1000`
[ 8418.376221] Processor 0 - 1011712 errors`
[ 8418.389781] Processor 1 - 1012091 errors`
```

and 3 etc:
```
\# echo 1110 > /dev/extender_memtest_device`
[ 8433.442817] Write: 1 1 1 0`
[ 8433.445558] Memtest - Processor 1 Base ffff800040000000 Offset 4000000000 Len 1000`
[ 8433.445563] Memtest - Processor 0 Base ffff800040000000 Offset 2000000000 Len 1000`
[ 8433.445567] Memtest - Processor 2 Base ffff800040000000 Offset 6000000000 Len 1000`
[ 8434.837225] Processor 0 - 1005897 errors`
[ 8434.843817] Processor 1 - 1017078 errors`
# [ 8434.861273] Processor 2 - 994581 errors`
```

Each of the memtest routines 