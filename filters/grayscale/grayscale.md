| Grayscale parameters     | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
| red coefficients         | float               | 0.299         | Optional                        |
| green coefficients       | float               | 0.587         |                                 |
| blue coefficients        | float               | 0.114         |                                 |

Removes colours making the image grayscale.

Optionally the RGB coefficients parameters can be changed to control the luminance calculation.
By default the Rec. 601 coefficients is used, i.e. (R × 0.299 + G × 0.587 + B × 0.114).

Example:

**Before**

![grayscale_before.jpg](filters/grayscale/grayscale_before.jpg)

**grayscale**

```rb
{ effect = "grayscale", params = ( ) },
```
![grayscale_after.jpg](filters/grayscale/grayscale_after.jpg)

```rb
{ effect = "grayscale", params = ( 0.134, 0.259, 0.607 ) },
```
![grayscale_after2.jpg](filters/grayscale/grayscale_after2.jpg)

Back to [[Filters]].
