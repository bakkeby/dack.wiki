| Constrast parameters     | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
| contrast multiplier      | float               | 0             | < 1.0 decrease contrast, > 1.0 increase contrast |

This filter allows for the image contrast to be increased or decreased.

Example:

**Before**

![contrast_before.jpg](filters/contrast/contrast_before.jpg)

**Increase contrast**

Any value above 1.0 will increase contrast, but contrast will typically be maxed out by 50.0 or so.

```rb
{ effect = "contrast", params = ( 4.1 ) },
```
![contrast_after.jpg](filters/contrast/contrast_after.jpg)

**Decrease contrast**

Any value between 0.0 and 1.0 will decrease contrast.

```rb
{ effect = "contrast", params = ( 0.5 ) },
```
![contrast_after2.jpg](filters/contrast/contrast_after2.jpg)

A negative multiplier value will additionally have the effect that the image is inverted.

```rb
{ effect = "contrast", params = ( -1.0 ) },
```
![contrast_after3.jpg](filters/contrast/contrast_after3.jpg)

Back to [[Filters]].
