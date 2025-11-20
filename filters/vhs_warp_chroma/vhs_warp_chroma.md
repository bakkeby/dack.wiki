| VHS warp chroma parameters | Argument            | Default value | Notes                         |
|----------------------------|---------------------|---------------|-------------------------------|
| band height                | int                 | 0             | the height of the band to affect |
| maximum shift              | int                 | 0             |                               |
| minimum length             | int                 | 0             | minimum length of the distortion |
| chroma separation (?)      | boolean, 0 or 1     | 0             | whether to use RGB channel separation or not |

Filter that adds VHS distortion.

The distortion effect is applied randomly. When the distortion effect is applied it will affect a
whole band, as in a given number of lines as defined by the band height value. Then each line
within that band will be distorted randomly affecting between the minimum and maximum lengths
amount of pixels.

If the filter is applied more than once then the distortions should happen roughly in the same
region, as in they will intensify.

If chroma separation is used then that means that the RGB channels may be distorted independently,
which typically results in red, blue and green stripes and speckles being present.

Example:

**Before**

![vhs_warp_chroma_before.jpg](filters/vhs_warp_chroma/vhs_warp_chroma_before.jpg)

**VHS warp chroma without chroma separation**

```rb
{ effect = "vhs_warp_chroma", params = ( 80, 80, 10, 0 ) },
```
![vhs_warp_chroma_after.jpg](filters/vhs_warp_chroma/vhs_warp_chroma_after.jpg)

**VHS warp chroma with chroma separation**

```rb
{ effect = "vhs_warp_chroma", params = ( 80, 80, 10, 1 ) },
```
![vhs_warp_chroma_after2.jpg](filters/vhs_warp_chroma/vhs_warp_chroma_after2.jpg)

Back to [[Filters]].
