[**HOME**](Home) » Notes

# Depreciated method for passing the EXTENDER_START through END

It is depreciated but yet supported - the address the extender map area starts and ends can be passed through the platform data, a void pointer, that is a pointer that can point to any data. The requirement then is the client device must be populated from within the extender device similarilu to this:

```text
extender: extender@f9000000 {
			compatible = "intel,extender";
			reg = <0xf9000000 0x200000>,  /*Address span extender CSR*/
			      <0x90000000 0xfffffff>; /*Address span extender windowed slave*/
			reg-names = "control", "windowed_slave";
			fpga_address_space = <0x0000000 0x000000000 0x00000080 0x10000000>;

			extenderclient: extenderclient {
				compatible = "intel,extender-client";
			};
		};

```

```text
/* Pass on extra data to the child/ren */                                  
static const struct of_dev_auxdata intel_extender_auxdata[] = {            
        OF_DEV_AUXDATA("intel,extender-client", 0, NULL, &great_virt_area),
        /* put here all the extender clients */                            
        { /* sentinel */ },                                                
};  
ret = of_platform_populate(extender->dev->of_node, NULL,          
                           intel_extender_auxdata, extender->dev);
```

A client driver receives the area from
```text
void __iomem *base = *(void __iomem **)(&pdev->dev)->platform_data;                   
```

# Kernel changes that may affect the extender port to higher Linux version

One of them is a change in how the 5-level page translation lookup, conforming to the generic, got adopted to arm64 supporting up to 4 levels:

> 5.10
> pgd_t *pgdp;
> p4d_t *p4dp; 
> pud_t *pudp;  
> pmd_t *pmdp;  
> pte_t *ptep;  
> 
> 5.4
> pgd_t *pgdp;
> pud_t *pudp;     
> pmd_t *pmdp;     
> pte_t *ptep;  

The commit introducing the change is:

> commit e9f6376858b9799148d07e58b72b681d4b8fa4c7
> Author: Mike Rapoport rppt@kernel.org
> Date:   Thu Jun 4 16:46:23 2020 -0700
> 
>     arm64: add support for folded p4d page tables
> 
>     Implement primitives necessary for the 4th level folding, add walks of p4d
>     level where appropriate, replace 5level-fixup.h with pgtable-nop4d.h and
>     remove __ARCH_USE_5LEVEL_HACK.

It is worth to take a note of it when porting the extender from Linux version 5.4 to greater.