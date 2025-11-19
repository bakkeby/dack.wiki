| Hue parameters           | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
| hue shift (degrees)      | int, 0 to 360       | 0             |                                 |

Applies hue rotation. Rotates colors around the hue wheel while keeping brightness and saturation.

Example:

**Before**

![hue_before.jpg](filters/hue/hue_before.jpg)

**Hue**

```rb
{ effect = "hue", params = ( 259 ) },
```
![hue_after.jpg](filters/hue/hue_after.jpg)

```rb
{ effect = "hue", params = ( 120 ) },
```
![hue_after2.jpg](filters/hue/hue_after2.jpg)

```rb
{ effect = "hue", params = ( 90 ) },
```
![hue_after3.jpg](filters/hue/hue_after3.jpg)

Back to [[Filters]].
