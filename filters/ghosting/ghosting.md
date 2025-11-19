| Ghosting parameters        | Argument            | Default value | Notes                           |
|----------------------------|---------------------|---------------|---------------------------------|
| horizontal offset (pixels) | int, e.g. 5         | 0             | A positive value shifts the ghost image to the left, while a negative value shifts the ghost image to the right |
| blend factor               | float, 0.0 to 1.0   | 0             | Start with 0.5 and try lower values |

Blends the image with a shifted copy.

Example:

**Before**

![ghosting_before.jpg](filters/ghosting/ghosting_before.jpg)

**Ghosting**

```rb
{ effect = "ghosting", params = ( -20, 0.3 ) },
```
![ghosting_after.jpg](filters/ghosting/ghosting_after.jpg)

Back to [[Filters]].
