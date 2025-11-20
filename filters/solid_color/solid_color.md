| Solid color parameters   | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
| hex or named color       | string              |               | E.g. "#FF0000" or "background"  |

Simple filter that just draws a solid colour.

This can be used if you prefer the simplicity of having a background that is a solid colour, or
want that as the base image to apply other filters on.

Example:

**Before**

![solid_color_before.jpg](filters/solid_color/solid_color_before.jpg)

**solid_color**

```rb
{ effect = "solid_color", params = ( "#7a3246" ) },
```
![solid_color_after.jpg](filters/solid_color/solid_color_after.jpg)

Also see:
   [tint](tint)

Back to [[Filters]].
