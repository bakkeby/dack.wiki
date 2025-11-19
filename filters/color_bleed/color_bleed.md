| Color bleed parameters   | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
| bleed radius (pixels)    | int, e.g. 1 to 15   | 5             | box-blur based, heavy performance penalty at higher values |
| strength                 | float, 0.0 to 1.0   | 0.9           | the amount to bleed           |

This filter adds horizontal spreading of bright colours. With high strength the result may look
like motion blur.

Example:

**Before**

![color_bleed_before.jpg](filters/color_bleed/color_bleed_before.jpg)

**Color bleed**

```rb
{ effect = "color_bleed", params = ( 55, 1.0 ) },
```
![color_bleed_after.jpg](filters/color_bleed/color_bleed_after.jpg)

An excessive or nonsensical strength is allowed but behaviour is undetermined and will generally
result in what can be best described as glitch effects.

```rb
{ effect = "color_bleed", params = ( 15, -5.5 ) },
```
![color_bleed_after2.jpg](filters/color_bleed/color_bleed_after2.jpg)

Back to [[Filters]].
