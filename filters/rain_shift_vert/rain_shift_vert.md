| Rain shift parameters    | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
| maximum pixel shift      | int                 | 0             |                                 |

The aim of this filter is to generate some distortion that may resemble rain.

Example:

**Before**

![rain_shift_vert_before.jpg](filters/rain_shift_vert/rain_shift_vert_before.jpg)

**Vertical rain shift**

```rb
{ effect = "rain_shift_vert", params = ( 10 ) },
```
![rain_shift_vert_after.jpg](filters/rain_shift_vert/rain_shift_vert_after.jpg)

Also see:
   - [rain_shift_horz](rain_shift_horz)

Back to [[Filters]].
