| Invert parameters        | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
| path                     | string              |               | Path to image file or directory |
| blend strength           | float, 0.0 to 1.0   | 1.0           |                                 |
| blend mode               | string              | "overlay"     | See [blending modes](Blending_modes) |

This filter loads an image to be used as an overlay mask, as in an image that is tiled repeated
across the entire wallpaper.

What is great about this is that you can apply a wide range of masks to get a certain look and
feel, from various RGB masks simulating CRT screens to scanlines and other patterns.

You can also create your own using the RetroTink 4K mask editor:
   - https://infine.st/rt4k-mask-editor/

Example:

**Before**

![mask_before.jpg](filters/mask/mask_before.jpg)

[honeycomb.png](filters/mask/honeycomb.png)

**Mask**

```rb
{ effect = "mask", params = ( "~/Graphics/masks/honeycomb.png", 1.0 ) },
```
![mask_after.jpg](filters/mask/mask_after.jpg)

```rb
{ effect = "mask", params = ( "~/Graphics/masks/A Grille Dense RGB.png", 1.0 ) },
```
![mask_after2.jpg](filters/mask/mask_after2.jpg)

This is a variant of the [image](image) and [wallpaper](wallpaper) filters.

Back to [[Filters]].
