# Global Seed

GMXorWow sets up a randomized global-level `XorWow` seed for you by default. To use it for randomization, simply prepend `x` to any of the following random-related functions.

| Standard GML | GMXorWow Global Seed |
| --- | --- |
| `array_shuffle(array, [offset], [length])` | `xarray_shuffle(array, [offset], [length])` |
| `array_shuffle_ext(array, [offset], [length])` | `xarray_shuffle_ext(array, [offset], [length])` |
| `ds_list_shuffle(list)` | `xds_list_shuffle(list)` |
| `ds_grid_shuffle(grid)` | `xds_grid_shuffle(grid)` |
| `irandom(n)` | `xirandom(n)` |
| `irandom_range(m, n)` | `xirandom_range(m, n)` |
| `random(n)` | `xrandom(n)` |
| `random_range(m, n)` | `xrandom_range(m, n)` |

## Manipulating the Global Seed

You can work with the global seed directly using these functions:

- `xrandomize()`: Randomize the current global seed.
- `xrandom_get_seed`:
	- `xrandom_get_seed()` (default) or `xrandom_get_seed(false)`: Return a clone of the current global seed.
	- `xrandom_get_seed(true)`: Return the current global seed directly.
- `xrandom_set_seed(seed)`: Set the global seed to `seed`, which must be one of the types accepted as an [Independent Seed](Independent-Seeds).

