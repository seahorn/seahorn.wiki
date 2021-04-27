
```
#include <seahorn/seahorn.h>

bool nd_bool();
int nd_int();

int main() {
  int x = nd_int();
  int y = nd_int();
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
; Function Attrs: nounwind
define dso_local i32 @main() local_unnamed_addr #4 {
entry:
  tail call void @seahorn.fn.enter() #7
  %_0 = bitcast i32 (...)* @nd_int to i32 ()*
  %_1 = tail call i32 %_0() #7
  %_2 = bitcast i32 (...)* @nd_int to i32 ()*
  %_3 = tail call i32 %_2() #7
  %_4 = bitcast i1 (...)* @nd_bool to i1 ()*
  %_5 = tail call zeroext i1 %_4() #7
  %_6 = select i1 %_5, i32 %_1, i32 %_3
  %_7 = icmp eq i32 %_6, %_3
  tail call void @verifier.assume.not(i1 %_7)
  tail call void @seahorn.fail()
  br label %entry.split

entry.split:                                      ; preds = %entry
  ret i32 42
}

```
