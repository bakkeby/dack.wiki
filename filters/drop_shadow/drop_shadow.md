| Drop shadow parameters   | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
| opacity                  | float, 0.0 to 1.0   | 0.5           |                                 |
| angle                    | -360.0 to 360.0     | 45.0          | Shadow angle in degrees         |
| distance                 | float               | 20.0          | Distance of shadow              |
| size                     | float               | 12.0          | Size of shadow                  |
| noise                    | float, 0.0 to 1.0   | 0.0           |                                 |
| blend mode               | string              | normal        | See [blending_modes](blending_modes) |
| knockout (?)             | boolean, 0 or 1     | 0             | Whether the filter is allowed to knock out the pixels the shadow is created for |
| tint                     | hex value, e.g. #FF0000 | black     | The colour of the shadow        |

This filter aims to create a drop shadow effect. This is something that is normally done on a
transparent layer. In the context of a flat wallpaper the effect is based on the luminance of
pixels and may behave differently to what one may expect.

The tint of the shadow defaults to black, but can optionally be specified using a hex string, e.g.
"#FF0000". Note that this can not be a reference to an entry in the colors array.

Example:

**Before**

![drop_shadow_before.jpg](filters/drop_shadow/drop_shadow_before.jpg)

**Drop shadow**

```rb
{ effect = "drop_shadow", params = ( 0.9, -35.0, 30.0, 12.0, 0.0, "normal", 0, "#000000" ) },
```
![drop_shadow_after.jpg](filters/drop_shadow/drop_shadow_after.jpg)

Here is another example using a bright red colour to highlight the shadow effect created:

![tux_before.jpg](filters/drop_shadow/tux_before.jpg)

```rb
{ effect = "drop_shadow", params = ( 0.9, -35.0, 30.0, 12.0, 0.0, "normal", 0, "#FF0000" ) },
```
![tux_after.jpg](filters/drop_shadow/tux_after.jpg)

Note how the shadow is drawn on top of the image. Optionally, if we have a transparent image, then
we can load the image again on top to make the shadow appear in the background.

![tux_after2.jpg](filters/drop_shadow/tux_after2.jpg)

One can also play around with various blending modes or the knockout option.

Back to [[Filters]].
