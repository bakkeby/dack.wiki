| Soft noise parameters    | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
| amount                   | float > 0.0         | 0             |                                 |
| strength                 | float, 0.0 to 1.0   | 0.01          |                                 |
| blur radius (pixels)     | int                 | 0             | Optional blur box               |

Simple filter that generates softer noise.

Each affected pixel receives a colour that is a weighted blend of its original value and a
random offset limited by `strength`.

If blur radius is specified then box‑blur is used to smooth the high‑frequency spikes.

Example:

**Before**

![soft_noise_before.jpg](filters/soft_noise/soft_noise_before.jpg)

**Soft noise without box-blur**

```rb
{ effect = "soft_noise", params = ( 1.0, 0.3, 0 ) },
```
![soft_noise_after.jpg](filters/soft_noise/soft_noise_after.jpg)

**Soft noise with box-blur**

```rb
{ effect = "soft_noise", params = ( 1.0, 0.3, 5 ) },
```
![soft_noise_after2.jpg](filters/soft_noise/soft_noise_after2.jpg)

Also see:
   - [film_grain](film_grain)
   - [noise](noise)

Back to [[Filters]].
