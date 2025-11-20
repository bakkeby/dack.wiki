| Noise parameters         | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
| noise strength           | float, 0.0 to 1.0   | 0             |                                 |

Simple filter that adds noise by corrupting pixels. This means that the noise pixels will have
more or less random colours.

Example:

**Before**

![noise_before.jpg](filters/noise/noise_before.jpg)

**Noise**

```rb
{ effect = "noise", params = ( 0.10 ) },
```
![noise_after.jpg](filters/noise/noise_after.jpg)

Also see:
   - [film_grain](film_grain)
   - [soft_noise](soft_noise)

Back to [[Filters]].
