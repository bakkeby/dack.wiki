| Vignette parameters      | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
| overall strength         | float, 0.0 to 1.0   | 0.5           | lower values meaning darker vignette |
| horizontal edge fraction | float, 0.0 to 1.0   | 0.1           |                                 |
| vertical edge fraction   | float, 0.0 to 1.0   | 0.1           |                                 |
| corner radius (pixels)   | int                 | 50            |                                 |
| smoothness exponent      | float               | 2.0           |                                 |

Simple filter that just vignettes the colours.

Example:

**Before**

![vignette_before.jpg](filters/vignette/vignette_before.jpg)

**Vignette**

```rb
{ effect = "vignette", params = ( 0.5, 0.1, 0.1, 240, 0.4 ) },
```
![vignette_after.jpg](filters/vignette/vignette_after.jpg)

Back to [[Filters]].
