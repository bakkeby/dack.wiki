| VHS jitter parameters    | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
| max offset (pixels)      | int                 | 0             |                                 |

Filter that simulates the VHS jitter effect.

Example:

**Before**

![vhs_jitter_before.jpg](filters/vhs_jitter/vhs_jitter_before.jpg)

**VHS jitter**

```rb
{ effect = "vhs_jitter", params = ( 5 ) },
```
![vhs_jitter_after.jpg](filters/vhs_jitter/vhs_jitter_after.jpg)

Back to [[Filters]].
