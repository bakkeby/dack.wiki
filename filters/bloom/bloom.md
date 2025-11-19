| Bloom parameters         | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
| brightness threshold     | int, 0-255          | 100           | lower values meaning brighter output |
| blur radius (pixels)     | int, e.g. 1 to 15   | 5             | box-blur based, heavy performance penalty at higher values |
| bloom intensity          | float, 0.0 to 1.0   | 0.9           | low to high intensity           |

This filter creates the glow/bloom effect often seen in VHS glare, neon, or CRT scanlines.

Example:

**Before**

![bloom_before.jpg](filters/bloom/bloom_before.jpg)

**Bloom**

```rb
{ effect = "bloom", params = ( 180, 5, 0.9 ) },
```

![bloom_after.jpg](filters/bloom/bloom_after.jpg)

Back to [[Filters]].
