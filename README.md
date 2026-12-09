# riqsort

`riqsort.h` is a small single-header C sorting library using a **Dutch National Flag-style partition** with recursion.

## Status

This is a learning project, not a battle-tested production library. 

## Features

- Single header: `#define RIQSORT_IMPLEMENTATION` in one `.c` file.
- No external dependencies beyond the C standard library.

## Usage

In exactly one `.c` file:

```c
#define RIQSORT_IMPLEMENTATION
#include "riqsort.h"
```

In other files, just include the header:

```c
#include "riqsort.h"
```

Example:

```c
#include <stdio.h>
#define RIQSORT_IMPLEMENTATION
#include "riqsort.h"

int main() {
    int arr[100] = {
        12, 5, 78, 34, 90, 23, 67, 45, 89, 10,
        56, 3, 99, 41, 72, 18, 64, 37, 81, 26,
        53, 8, 95, 14, 69, 42, 87, 31, 76, 20,
        58, 6, 92, 39, 74, 16, 61, 48, 83, 28,
        50, 1, 97, 35, 70, 22, 66, 44, 85, 11,
        55, 4, 88, 33, 79, 19, 63, 47, 91, 25,
        52, 9, 94, 38, 71, 15, 60, 49, 84, 30,
        57, 2, 96, 36, 73, 21, 65, 46, 86, 13,
        54, 7, 93, 40, 77, 17, 62, 43, 82, 27,
        51, 0, 98, 32, 75, 24, 68, 29, 80, 100
    };
    riqsort(arr, sizeof(arr)/sizeof(int));
    for (size_t i = 0; i < sizeof(arr)/sizeof(int); i++) {
        printf("%d ", arr[i]);
    }
    return 0;
}
```

## Limitations

- Only int support for now.

## License

MIT. See `LICENSE`.
