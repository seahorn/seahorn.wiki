
```
#include <seahorn/seahorn.h>

bool nd_bool(void);
int nd_int(void);

int main() {
  int x = nd_int();
  assume(x == 2);
  int y = nd_int();
  assume(y < 2);
  sassert(x > y);
  int z = nd_bool() ? x : y;
  sassert(z == y);
  return 0;
}
```

## Single Assert Form

```
sea bpf ~/seahorn/example.c --log=opsem --keep-temp --temp-dir=/tmp/example --oll=/tmp/example.sa.ll
```


```
define dso_local i32 @main() local_unnamed_addr #4 {
entry:
  tail call void @seahorn.fn.enter() #7
  %_0 = tail call i32 @nd_int() #7
  %_1 = icmp eq i32 %_0, 2
  tail call void @verifier.assume(i1 %_1) #7
  %_2 = tail call i32 @nd_int() #7
  %_3 = icmp slt i32 %_2, 2
  tail call void @verifier.assume(i1 %_3) #7
  %_4 = icmp sgt i32 %_0, %_2
  br i1 %_4, label %_5, label %verifier.error

_5:                                               ; preds = %entry
  %_6 = tail call zeroext i1 @nd_bool() #7
  %_7 = select i1 %_6, i32 %_0, i32 %_2
  %_8 = icmp eq i32 %_7, %_2
  tail call void @verifier.assume.not(i1 %_8)
  br label %verifier.error

verifier.error:                                   ; preds = %_5, %entry
  tail call void @seahorn.fail()
  br label %verifier.error.split

verifier.error.split:                             ; preds = %verifier.error
  ret i32 42
}
```

## Single Assume Single Assert Form
```
sea bpf ~/seahorn/example.c --log=opsem --keep-temp --temp-dir=/tmp/example --oll=/tmp/example.sasa.ll --horn-unify-assumes
```

```
define dso_local i32 @main() local_unnamed_addr #4 {
entry:
  tail call void @seahorn.fn.enter() #7
  %_0 = tail call i32 @nd_int() #7
  %_1 = icmp eq i32 %_0, 2
  %_2 = and i1 true, %_1
  %_3 = tail call i32 @nd_int() #7
  %_4 = icmp slt i32 %_3, 2
  %_5 = and i1 %_2, %_4
  %_6 = icmp sgt i32 %_0, %_3
  br i1 %_6, label %_7, label %verifier.error

_7:                                               ; preds = %entry
  %_8 = tail call zeroext i1 @nd_bool() #7
  %_9 = select i1 %_8, i32 %_0, i32 %_3
  %_10 = icmp eq i32 %_9, %_3
  %_11 = xor i1 %_10, true
  %_12 = and i1 %_5, %_11
  br label %verifier.error

verifier.error:                                   ; preds = %_7, %entry
  %assume.flag.0 = phi i1 [ %_12, %_7 ], [ %_5, %entry ]
  call void @verifier.assume(i1 %assume.flag.0)
  tail call void @seahorn.fail()
  br label %verifier.error.split

verifier.error.split:                             ; preds = %verifier.error
  ret i32 42
}
```

## GSSA form
```
sea bpf ~/seahorn/example.c --log=opsem --keep-temp --temp-dir=/tmp/example --oll=/tmp/example.gssa.ll --horn-unify-assumes --horn-gsa
```

```
define dso_local i32 @main() local_unnamed_addr #4 {
entry:
  tail call void @seahorn.fn.enter() #7
  %_0 = tail call i32 @nd_int() #7
  %_1 = icmp eq i32 %_0, 2
  %_2 = and i1 true, %_1
  %_3 = tail call i32 @nd_int() #7
  %_4 = icmp slt i32 %_3, 2
  %_5 = and i1 %_2, %_4
  %_6 = icmp sgt i32 %_0, %_3
  br i1 %_6, label %_7, label %verifier.error

_7:                                               ; preds = %entry
  %_8 = tail call zeroext i1 @nd_bool() #7
  %_9 = select i1 %_8, i32 %_0, i32 %_3
  %_10 = icmp eq i32 %_9, %_3
  %_11 = xor i1 %_10, true
  %_12 = and i1 %_5, %_11
  br label %verifier.error

verifier.error:                                   ; preds = %_7, %entry
  %assume.flag.0 = phi i1 [ %_12, %_7 ], [ %_5, %entry ]
  call void @verifier.assume(i1 %assume.flag.0)
  tail call void @seahorn.fail()
  br label %verifier.error.split

verifier.error.split:                             ; preds = %verifier.error
  ret i32 42
}
```

## Pure Dataflow(PD) form
```
sea bpf ~/seahorn/example.c --log=opsem --keep-temp --temp-dir=/tmp/example --oll=/tmp/example.df.ll --horn-vcgen-only-dataflow --horn-unify-assumes --horn-gsa
```

```
define dso_local i32 @main() local_unnamed_addr #4 {
entry:
  tail call void @seahorn.fn.enter() #7
  %_0 = tail call i32 @nd_int() #7
  %_1 = icmp eq i32 %_0, 2
  %_2 = and i1 true, %_1
  %_3 = tail call i32 @nd_int() #7
  %_4 = icmp slt i32 %_3, 2
  %_5 = and i1 %_2, %_4
  %_6 = icmp sgt i32 %_0, %_3
  br i1 %_6, label %_7, label %verifier.error

_7:                                               ; preds = %entry
  %_8 = tail call zeroext i1 @nd_bool() #7
  %_9 = select i1 %_8, i32 %_0, i32 %_3
  %_10 = icmp eq i32 %_9, %_3
  %_11 = xor i1 %_10, true
  %_12 = and i1 %_5, %_11
  br label %verifier.error

verifier.error:                                   ; preds = %_7, %entry
  %assume.flag.0 = phi i1 [ %_12, %_7 ], [ %_5, %entry ]
  call void @verifier.assume(i1 %assume.flag.0)
  tail call void @seahorn.fail()
  br label %verifier.error.split

verifier.error.split:                             ; preds = %verifier.error
  ret i32 42
}
```

## Reduced PD form
```
sea bpf ~/seahorn/example.c --log=opsem --keep-temp --temp-dir=/tmp/example --oll=/tmp/example.rdf.ll --horn-vcgen-only-dataflow --horn-unify-assumes --horn-gsa  --horn-bmc-coi
```

```
define dso_local i32 @main() local_unnamed_addr #4 {
entry:
  tail call void @seahorn.fn.enter() #7
  %_0 = tail call i32 @nd_int() #7
  %_1 = icmp eq i32 %_0, 2
  %_2 = and i1 true, %_1
  %_3 = tail call i32 @nd_int() #7
  %_4 = icmp slt i32 %_3, 2
  %_5 = and i1 %_2, %_4
  %_6 = icmp sgt i32 %_0, %_3
  br i1 %_6, label %_7, label %verifier.error

_7:                                               ; preds = %entry
  %_8 = tail call zeroext i1 @nd_bool() #7
  %_9 = select i1 %_8, i32 %_0, i32 %_3
  %_10 = icmp eq i32 %_9, %_3
  %_11 = xor i1 %_10, true
  %_12 = and i1 %_5, %_11
  br label %verifier.error

verifier.error:                                   ; preds = %_7, %entry
  %assume.flag.0 = phi i1 [ %_12, %_7 ], [ %_5, %entry ]
  call void @verifier.assume(i1 %assume.flag.0)
  tail call void @seahorn.fail()
  br label %verifier.error.split

verifier.error.split:                             ; preds = %verifier.error
  ret i32 42
}
```

## Single Assert Form

```
sea bpf ~/seahorn/example.c --log=opsem --keep-temp --temp-dir=/tmp/example --oll=/tmp/example.sa.ll
```


```

```

## Single Assume Single Assert Form


