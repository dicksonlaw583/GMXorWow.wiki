# Independent Seeds

Independent seeds can be created using any of the three constructors:

- `XorWow(...)`
- `XorShift32(...)`
- `XorShift128(...)`

Simply prepend `s` to the random-related function's name and call it as a method of the seed. Here is an example:

```
var seed = new XorWow("foo");
x = seed.sirandom(room_width);
y = seed.sirandom(room_height);
```

| Standard GML | GMXorWow Independent Seed |
| --- | --- |
| `array_shuffle(array, [offset], [length])` | `seed.sarray_shuffle(array, [offset], [length])` |
| `array_shuffle_ext(array, [offset], [length])` | `seed.array_shuffle_ext(array, [offset], [length])` |
| `ds_list_shuffle(list)` | `seed.sds_list_shuffle(list)` |
| `ds_grid_shuffle(grid)` | `seed.sds_grid_shuffle(grid)` |
| `irandom(n)` | `seed.sirandom(n)` |
| `irandom_range(m, n)` | `seed.sirandom_range(m, n)` |
| `random(n)` | `seed.srandom(n)` |
| `random_range(m, n)` | `seed.srandom_range(m, n)` |

## Manipulating an Independent Seed

Independent seeds have these methods that allow you to work with them:

- `srandomize()`: Randomize this seed.
- `toArray()`: Return an array representing this seed's state.
- `toStruct()`: Return a struct representing this seed's state.
- `clone()`: Return a clone of this seed.

## More on Constructor Parameters

- `XorWow(...)`
    - If given no arguments: Initialize based on current date and current_time (non-deterministic).
    - If given 1 string argument: Initialize based on SHA1 hash of the given string (deterministic).
    - If given 1 array or struct argument: Initialize directly to the seed numbers given (deterministic).
    - If given 6 numeric arguments: Initialize directly to the 6 seed numbers (deterministic).
- `XorShift32(...)`
    - If given no arguments: Initialize based on current date and current_time (non-deterministic).
    - If given 1 string argument: Initialize based on SHA1 hash of the given string (deterministic).
    - If given 1 array or struct argument: Initialize directly to the seed number given (deterministic).
    - If given 1 numeric argument: Initialize directly to the seed number (deterministic).
- `XorShift128(...)`
    - If given no arguments: Initialize based on current date and current_time (non-deterministic).
    - If given 1 string argument: Initialize based on SHA1 hash of the given string (deterministic).
    - If given 1 array or struct argument: Initialize directly to the seed numbers given (deterministic).
    - If given 4 numeric arguments: Initialize directly to the 4 seed numbers (deterministic).

