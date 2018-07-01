Here, only show simply explain **what is it**.
Base of this page is **How to use library?** and **When it can help you?**.

And this library contains my preference, and maybe custom pattern for my preference a little.

## What is MemoryPool?

Simply definition in here:

- By using this, user can get allocated memory smoothly. This allocated memory is managed in this.
- It can use like a prototype to use constructor.

## How to show by C?

Store list of allocated data. To search fast, data size is *modified to 2^x bit size*.

like following:

<img width="1000" alt="hhs_init.png" src="https://qiita-image-store.s3.amazonaws.com/0/252277/40da43c9-83eb-c23f-a297-8b155d7b5735.png">

When init/get memory:
<img width="1000" alt="初期構想_free.png" src="https://qiita-image-store.s3.amazonaws.com/0/252277/e555b6d2-741f-c35f-c957-559d21d12398.png">

When release memory:

<img width="1000" alt="hhs_free.png" src="https://qiita-image-store.s3.amazonaws.com/0/252277/472ef84d-23cb-e83a-8438-ef763339e11e.png">


## design

### Class

Only MemoryPool class which has allocated memory list as above.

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
- Ubuntu 18.04 Desktop