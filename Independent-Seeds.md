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
| [`array_shuffle(array, [offset], [length])`](https://manual.yoyogames.com/#t=GameMaker_Language%2FGML_Reference%2FVariable_Functions%2Farray_shuffle.htm) | `seed.sarray_shuffle(array, [offset], [length])` |
| [`array_shuffle_ext(array, [offset], [length])`](https://manual.yoyogames.com/#t=GameMaker_Language%2FGML_Reference%2FVariable_Functions%2Farray_shuffle_ext.htm) | `seed.sarray_shuffle_ext(array, [offset], [length])` |
| [`ds_grid_shuffle(grid)`](https://manual.yoyogames.com/#t=GameMaker_Language%2FGML_Reference%2FData_Structures%2FDS_Grids%2Fds_grid_shuffle.htm) | `seed.sds_grid_shuffle(grid)` |
| [`ds_list_shuffle(list)`](https://manual.yoyogames.com/#t=GameMaker_Language%2FGML_Reference%2FData_Structures%2FDS_Lists%2Fds_list_shuffle.htm) | `seed.sds_list_shuffle(list)` |
| [`irandom(n)`](https://manual.yoyogames.com/#t=GameMaker_Language%2FGML_Reference%2FMaths_And_Numbers%2FNumber_Functions%2Firandom.htm) | `seed.sirandom(n)` |
| [`irandom_range(m, n)`](https://manual.yoyogames.com/#t=GameMaker_Language%2FGML_Reference%2FMaths_And_Numbers%2FNumber_Functions%2Firandom_range.htm) | `seed.sirandom_range(m, n)` |
| [`random(n)`](https://manual.yoyogames.com/#t=GameMaker_Language%2FGML_Reference%2FMaths_And_Numbers%2FNumber_Functions%2Frandom.htm) | `seed.srandom(n)` |
| [`random_range(m, n)`](https://manual.yoyogames.com/#t=GameMaker_Language%2FGML_Reference%2FMaths_And_Numbers%2FNumber_Functions%2Frandom_range.htm) | `seed.srandom_range(m, n)` |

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
    - If given 1 string argument and 1 numeric argument: Initialize based on SHA1 hash of the given string and hash version number (deterministic).
    - If given 1 array or struct argument: Initialize directly to the seed numbers given (deterministic).
    - If given 6 numeric arguments: Initialize directly to the 6 seed numbers (deterministic).
- `XorShift32(...)`
    - If given no arguments: Initialize based on current date and current_time (non-deterministic).
    - If given 1 string argument: Initialize based on SHA1 hash of the given string (deterministic).
    - If given 1 string argument and 1 numeric argument: Initialize based on SHA1 hash of the given string and hash version number (deterministic).
    - If given 1 array or struct argument: Initialize directly to the seed number given (deterministic).
    - If given 1 numeric argument: Initialize directly to the seed number (deterministic).
- `XorShift128(...)`
    - If given no arguments: Initialize based on current date and current_time (non-deterministic).
    - If given 1 string argument: Initialize based on SHA1 hash of the given string (deterministic).
    - If given 1 string argument and 1 numeric argument: Initialize based on SHA1 hash of the given string and hash version number (deterministic).
    - If given 1 array or struct argument: Initialize directly to the seed numbers given (deterministic).
    - If given 4 numeric arguments: Initialize directly to the 4 seed numbers (deterministic).

## String Hash Version Number

If you are seeding with a string and require an exact match with results from an older version of this extension (e.g. for procedural generation), you can set a version number as an additional argument after the seed string (e.g. `new XorWow("foo", 0)`), or set a global override in the `GMXORWOW_STRING_KEY_HASH_VERSION` macro from `__GMXORWOW_CONFIG__`.

- 1: The hashing scheme as of v1.3.0.
- 0: The hashing scheme as of v1.2.0. For backwards compatibility only.
	- **Warning:** Version 0 has a potential bias towards low values for the first 4 numbers.
	- To resolve this, use version 1 or higher, or call `__rand__` up to 4 times. Source: [\#2](https://github.com/dicksonlaw583/GMXorWow/issues/2)
