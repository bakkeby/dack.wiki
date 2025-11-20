| Image parameters         | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
| path                     | string              |               | Path to image file or directory |
| target monitor           | int, xrandr index   | 0             | Primary monitor is 0            |
| blend strength           | float, 0.0 to 1.0   | 1.0           |                                 |
| blend mode               | string              | normal        | See [blending_modes](blending_modes) |
| position                 | string              | "center"      | "center", "tile" or "relative"  |
| relative X position      | int                 | 0             |                                 |
| relative Y position      | int                 | 0             |                                 |

The image filter is identical to the [wallpaper](wallpaper) filter just that it is intended for
smaller images that have transparency.

An example use case could be to have a personal logo, or that "Activate Windows" overlay if you
want.

By default the image will be centered, but a position relative to the screen can also be use
specified. Note that the relative position indicates the starting x and y placement of the image
and it does not take the size of the image into account. Another option if absolute positioning
is required would be to create a transparent image the size of the monitor the image or images
as you please within that.

If a directory is specified then a file within that directory will be picked randomly.

Example:

**Before**

![image_before.jpg](filters/image/image_before.jpg) ![dice.png](filters/image/dice.png)

**Image**

```rb
{ effect = "image", params = ( "~/Graphics/png/dice.png" ) }
```
![image_after.jpg](filters/image/image_after.jpg)

Alternatively with 30% opacity.

```rb
{ effect = "image", params = ( "~/Graphics/png/dice.png", 0, 0.30, "normal", "relative", 2440, 630 ) }
```
![image_after2.jpg](filters/image/image_after2.jpg)

Back to [[Filters]].
