Here, only show simply explain *what is it*.
Base of this page is *How to use library?* and *When it can help you?*.

And this library contains my preference, and maybe custom pattern for my preference a little.

## What is MemoryPool?

Simply definition in here:

- By using this, user can get allocated memory smoothly. This allocated memory is managed in this.
- It can use like a prototype to use constructor.

## How to show by C?

Store list of allocated data, which size modify *modified to 2^x bit size*.
like following:

<img width="700" alt="init.png" src="https://github.com/developer-kikikaikai/design_pattern_for_c_doc/blob/master/base_classdesign/mempool/memorypool_init.png">

And memory instances update by using input constructor if you want.

When get memory:

<img width="700" alt="get.png" src="https://github.com/developer-kikikaikai/design_pattern_for_c_doc/blob/master/base_classdesign/mempool/mempool_get.png">

When release memory:

<img width="700" alt="relrease.png" src="https://github.com/developer-kikikaikai/design_pattern_for_c_doc/blob/master/base_classdesign/mempool/mempool_release.png">


## design

### Class

Only MemoryPool class which has allocated memory list as above.

### API Definition

Please see [Doxygen](https://developer-kikikaikai.github.io/design_pattern_for_c_doc/docs/memorypool_8h.html).
Raw code is [here](https://github.com/developer-kikikaikai/design_pattern_for_c/blob/master/memorypool/include/memorypool.h)

### How to use:

1. to call `mpool_create`, Create `MemoryPool` instance (has list of allocate memory pointer initialize by `constructor`)
2. `mpool_get` to get allocated memory.
3. `mpool_release` to release allocated memory (this means not free, only unset used flag)
4. If you want to do all used memory loop, please use `FOR_ALL_USEDMEM` macro.

#### sample

Please see [test code](https://github.com/developer-kikikaikai/design_pattern_for_c/blob/master/memorypool/test/main.c).

### Operating environment

Support Linux

I check:
- Ubuntu(18.04 Desktop)
- Cent OS(7.5.1804)