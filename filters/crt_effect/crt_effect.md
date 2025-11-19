| CRT effect parameters    | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
| scanline intensity       | float, 0.0 to 1.0   | 0.3           |                                 |
| flicker strength         | float, 0.0 to 0.2   | 0.05          |                                 |
| phosphor stripes (?)     | boolean, 0 or 1     | 0             | Whether to include the phosphor stripes effect |
| invert stripes (?)       | boolean, 0 or 1     | 0             | Whether to invert the phosphor stripes |
| glow intensity           | float, 0.0 to 1.0   | 0.25          | Adds glow/bloom effect          |

A combination filter that aims to create a CRT look by integrating various effects.

Example:

**Before**

![crt_effect_before.jpg](filters/crt_effect/crt_effect_before.jpg)

**crt_effect**

```rb
{ effect = "crt_effect", params = ( 0.3, 0.05, 1, 0, 0.25 ) },
```
![crt_effect_after.jpg](filters/crt_effect/crt_effect_after.jpg)

Back to [[Filters]].

