# Global Seed

GMXorWow sets up a randomized global-level `XorWow` seed for you by default. To use it for randomization, simply prepend `x` to any of the following random-related functions.

| Standard GML | GMXorWow Global Seed |
| --- | --- |
| `array_shuffle(array)` | `xarray_shuffle(array)` |
| `ds_list_shuffle(list)` | `xds_list_shuffle(list)` |
| `ds_grid_shuffle(grid)` | `xds_grid_shuffle(grid)` |
| `irandom(n)` | `xirandom(n)` |
| `irandom_range(m, n)` | `xirandom_range(m, n)` |
| `random(n)` | `xrandom(n)` |
| `random_range(m, n)` | `xrandom_range(m, n)` |

## Manipulating the Global Seed

You can work with the global seed directly using these functions:

- `xrandomize()`: Randomize the current global seed.
- `xrandom_get_seed()`: Return the current global seed.
- `xrandom_set_seed(seed)`: Set the global seed to `seed`, which must be one of the types accepted as an [Independent Seed](Independent-Seeds).
