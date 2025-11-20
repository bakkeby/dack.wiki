| Scanlines parameters     | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
| spacing (pixels)         | int                 | 0             |                                 |
| intensity                | float, 0.0 to 1.0   | 0.0           | lower numbers gives more intense results |

Simple filter that adds scanlines.

Example:

**Before**

![scanlines_before.jpg](filters/scanlines/scanlines_before.jpg)

**Scanlines**

```rb
{ effect = "scanlines", params = ( 2, 0.2 ) },
```
![scanlines_after.jpg](filters/scanlines/scanlines_after.jpg)

Also see:
   - [mask](mask)

Back to [[Filters]].
