# riqsort
`riqsort.h` is a small single-header C sorting library using a **Dutch National Flag-style partition** with recursion.

- Defines `riqsort(int *arr, size_t len)`, which sorts an integer array in ascending order.
- Has an optional **test mode** (`RIQSORT_TEST`) containing a `main()` that sorts and prints 100 sample integers.
- Has an optional **implementation mode** (`RIQSORT_IMPLEMENTATION`) that includes the actual sorting code.
- Uses three pointers to partition values into:
  - less than the pivot
  - equal to the pivot
  - greater than the pivot
- Recursively sorts the less-than and greater-than partitions.
- Swaps elements with a macro and relies on the GNU C `typeof` extension.
- Includes `stddef.h` for `size_t` and `stdio.h` only for the test/implementation output.
