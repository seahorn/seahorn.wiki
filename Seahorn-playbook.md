
```
#include <seahorn/seahorn.h>

bool nd_bool();
int nd_int();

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

```

## Single Assume Single Assert Form


