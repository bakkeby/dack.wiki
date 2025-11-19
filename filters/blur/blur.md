| Blur parameters          | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
| blur radius (pixels)     | int, e.g. 1 to 15   | 0             | box-blur based, heavy performance penalty at higher values |

Simple blur filter that softens the image.

Example:

**Before**

![blur_before.jpg](filters/blur/blur_before.jpg)

**Blur**

```rb
{ effect = "blur", params = ( 5 ) },
```
![blur_after.jpg](filters/blur/blur_after.jpg)

Also see [dual_kawase_blur](dual_kawase_blur).

Back to [[Filters]].

