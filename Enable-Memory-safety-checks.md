# HOWTO enable memory safety checks

TBD: Add about `is_alloc` fn

## Prerequisites
Ability to run `sea` command with options from command line

## Setup source code

Let us look at an example C source file(`read_only_sat.c`) with mem safety checking enabled.

In this case we want to check that `a` is not written to after `sea_reset_modified` has been called.
This check will fail(`sat`) because of assignment `a = a + 1`. 

Note that tracking can be enabled|disabled by using the function `sea_tracking_on|off`.

```
#include "seahorn/seahorn.h"

extern void sea_reset_modified(char *);
extern bool sea_is_modified(char *);
extern void sea_tracking_on();
extern void sea_tracking_off();

int main(int argc, char **argv) {
  int a = 5;
  sea_tracking_on();
  sea_reset_modified((char *)&a);
  a = a + 1;
  sassert(!sea_is_modified((char *)&a));
  sea_tracking_off();
  return 0;
}
```

## Running with seahorn

```
sea bpf -g --horn-bmc-engine=mono --bmc=opsem read_only_sat.c --horn-bv2-extra-widemem --horn-bv2-tracking-mem
```

* Memory safety is provied by tracking memory. We turn on tracking memory using `--horn-bv2-tracking-mem`. 
* Since tracking memory has only been tested with extra wide memory, we also turn that on using `--horn-bv2-extra-widemem`

Expected output:
```
Info: pointer size: 4, word size: 4 (BvOpSem2.cc:2295)
Info: Trackable memory is present (BvOpSem2ExtraWideMemMgr.cc:35)
Warning: Skipping global variable marked by llvm.metadata section: @llvm.used (BvOpSem2.cc:2193)
Functions:
NONE
Globals:
NONE
!3 Alloca of 4 bytes:   %_2 = alloca i32, align 4, !sea.dsa.allocsite !23
sat  // <-- shows assert failed
```


### See Counterexample

We can ask seahorn to provide a satisfying assignment. To do this we add the `--log=cex` flag.

```
sea bpf -g --horn-bmc-engine=mono --bmc=opsem read_only_sat.c --horn-bv2-extra-widemem --horn-bv2-tracking-mem --cex=log
```

Expected output:

```
Trace
Begin trace
entry:
  %sm4 struct(struct(extract-value(extract-value(main@%sm4, 0), 0)_0, const-array(bv(32), 0:bv(8)), const-array(bv(32), 0:bv(8)), const-array(bv(32), 0:bv(8))), extract-value(main@%sm4, 1)_0, extract-value(main@%sm4, 2)_0)
  %sm = call i32 @shadow.mem.store(i32 0, i32 %sm4, i8* null), !shadow.mem !2, !shadow.mem.def !23
  %sm struct(struct(extract-value(extract-value(main@%sm4, 0), 0)_0, const-array(bv(32), 0:bv(8)), const-array(bv(32), 0:bv(8)), store(const-array(bv(32), 0:bv(8)), 0xbf6ffffc:bv(32), 1:bv(8))), extract-value(main@%sm4, 1)_0, extract-value(main@%sm4, 2)_0)
  %_2 = alloca i32, align 4, !sea.dsa.allocsite !23
  %_2 struct(0xbf6ffffc:bv(32), 0:bv(32), 4:bv(64))
  argc = argc
  argv = argv
  %_3 = bitcast i32* %_2 to i8*, !dbg !34
  %_3 struct(0xbf6ffffc:bv(32), 0:bv(32), 4:bv(64)) [test/opsem2/trackingmem/read_only_sat.c:12]
  a = i32 5 5
  %sm1 = call i32 @shadow.mem.store(i32 0, i32 %sm, i8* null), !dbg !35, !shadow.mem !2, !shadow.mem.def !23
  %sm1 struct(struct(store(extract-value(extract-value(main@%sm4, 0), 0)_0, 0xbf6ffffc:bv(32), 5:bv(32)), const-array(bv(32), 0:bv(8)), const-array(bv(32), 0:bv(8)), store(const-array(bv(32), 0:bv(8)), 0xbf6ffffc:bv(32), 1:bv(8))), extract-value(main@%sm4, 1)_0, extract-value(main@%sm4, 2)_0) [test/opsem2/trackingmem/read_only_sat.c:12]
  store i32 5, i32* %_2, align 4, !dbg !35, !tbaa !36
  tail call void @sea.tracking_on() #8, !dbg !40
  a = _2 struct(0xbf6ffffc:bv(32), 0:bv(32), 4:bv(64))
  %sm2 = call i32 @shadow.mem.store(i32 0, i32 %sm1, i8* null), !dbg !41, !shadow.mem !2, !shadow.mem.def !42
  %sm2 struct(struct(store(extract-value(extract-value(main@%sm4, 0), 0)_0, 0xbf6ffffc:bv(32), 5:bv(32)), const-array(bv(32), 0:bv(8)), const-array(bv(32), 0:bv(8)), store(const-array(bv(32), 0:bv(8)), 0xbf6ffffc:bv(32), 1:bv(8))), extract-value(main@%sm4, 1)_0, extract-value(main@%sm4, 2)_0) [test/opsem2/trackingmem/read_only_sat.c:14]
  call void @sea.reset_modified(i8* nonnull %_3) #8, !dbg !41
  call void @shadow.mem.load(i32 0, i32 %sm2, i8* null), !dbg !43, !shadow.mem !2, !shadow.mem.use !23
  %_4 = load i32, i32* %_2, align 4, !dbg !43, !tbaa !36
  %_4 (5:bv(32)) [test/opsem2/trackingmem/read_only_sat.c:15]
  a = _4 (5:bv(32))
  %_5 = add nsw i32 %_4, 1, !dbg !44
  %_5 (6:bv(32)) [test/opsem2/trackingmem/read_only_sat.c:15]
  a = _5 (6:bv(32))
  %sm3 = call i32 @shadow.mem.store(i32 0, i32 %sm2, i8* null), !dbg !45, !shadow.mem !2, !shadow.mem.def !23
  %sm3 struct(struct(store(extract-value(extract-value(main@%sm4, 0), 0)_0, 0xbf6ffffc:bv(32), 6:bv(32)), const-array(bv(32), 0:bv(8)), store(const-array(bv(32), 0:bv(8)), 0xbf6ffffc:bv(32), 1:bv(8)), store(const-array(bv(32), 0:bv(8)), 0xbf6ffffc:bv(32), 1:bv(8))), extract-value(main@%sm4, 1)_0, extract-value(main@%sm4, 2)_0) [test/opsem2/trackingmem/read_only_sat.c:15]
  store i32 %_5, i32* %_2, align 4, !dbg !45, !tbaa !36
  a = _2 struct(0xbf6ffffc:bv(32), 0:bv(32), 4:bv(64))
  call void @shadow.mem.load(i32 0, i32 %sm3, i8* null), !dbg !46, !shadow.mem !2, !shadow.mem.use !42
  %_6 = call i1 @sea.is_modified(i8* nonnull %_3) #8, !dbg !46
  %_6 true [test/opsem2/trackingmem/read_only_sat.c:16]
  tail call void @verifier.assume(i1 %_6), !dbg !46
  tail call void @seahorn.fail()
  br label %entry.split
entry.split:
  ret i32 42
End trace
```

Each line of IR has the satisying assignment on the next line.  It's easiest to read the trace backwards. Let's find the line where the task failed. It's this one.

```
  %_6 = call i1 @sea.is_modified(i8* nonnull %_3) #8, !dbg !46
  %_6 true [test/opsem2/trackingmem/read_only_sat.c:16]
```

The snippet above gives the source line where `@sea.is_modified` is coming from. We get the source line because we used the `-g` option in `sea`.

These are the lines where the modification takes place (causing `@sea.is_modified` to be `true`)

```
%_4 (5:bv(32)) [test/opsem2/trackingmem/read_only_sat.c:15]
  a = _4 (5:bv(32))
  %_5 = add nsw i32 %_4, 1, !dbg !44
  %_5 (6:bv(32)) [test/opsem2/trackingmem/read_only_sat.c:15]
  a = _5 (6:bv(32))
```

This is not evident from the trace but can help one run the program mentally to guess what must have happened.
