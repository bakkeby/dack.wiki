| Saturation parameters    | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
| saturation multiplier    | float ±1.0          | 0.0           |                                 |

Simple filter that adjusts saturation.

A saturation multiplier of 1.0 means no change.

A value between 0.0 and 1.0 will decrease saturation.

A value above 1.0 will increase saturation.

Example:

**Before**

![saturation_before.jpg](filters/saturation/saturation_before.jpg)

**Desaturate**

```rb
{ effect = "saturation", params = ( 0.5 ) },
```
![saturation_after.jpg](filters/saturation/saturation_after.jpg)

**Increase saturation**

```rb
{ effect = "saturation", params = ( 3.0 ) },
```
![saturation_after2.jpg](filters/saturation/saturation_after2.jpg)

Back to [[Filters]].
