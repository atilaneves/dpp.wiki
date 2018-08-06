Currently all C code is being translated as `@nogc nothrow`. It's possible this won't be correct with callbacks and may change in the future.

As for other attributes, and even if `@nogc nothrow` is no longer the default, one can:

```
@safe @nogc pure nothrow {
#include "header.h"
}
```