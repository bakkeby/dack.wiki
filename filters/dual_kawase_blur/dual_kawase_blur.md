| Dual kawase blur parameters | Argument            | Default value | Notes                           |
|-----------------------------|---------------------|---------------|---------------------------------|
| the number of iterations    | int, e.g. 5         | 0             |                                 |
| blur radius (pixels)        | int, e.g. 5 to 15   | 0             |                                 |

A dual kawase blur implementation that does several iterations for a smoother blur effect.

Example:

**Before**

![dual_kawase_blur_before.jpg](filters/dual_kawase_blur/dual_kawase_blur_before.jpg)

**Dual kawase blur**

```rb
{ effect = "dual_kawase_blur", params = ( 5, 15 ) },
```
![dual_kawase_blur_after.jpg](filters/dual_kawase_blur/dual_kawase_blur_after.jpg)

Also see the simpler [blur](blur) filter.

Back to [[Filters]].
