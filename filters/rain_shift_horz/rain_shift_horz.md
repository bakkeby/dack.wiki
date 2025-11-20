| Rain shift parameters    | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
| maximum pixel shift      | int                 | 0             |                                 |

The aim of this filter is to generate some distortion that may resemble rain (horizontal version).

Example:

**Before**

![rain_shift_horz_before.jpg](filters/rain_shift_horz/rain_shift_horz_before.jpg)

**Horizontal rain shift**

```rb
{ effect = "rain_shift_horz", params = ( 10 ) },
```
![rain_shift_horz_after.jpg](filters/rain_shift_horz/rain_shift_horz_after.jpg)

Also see:
   - [rain_shift_vert](rain_shift_vert)

Back to [[Filters]].
