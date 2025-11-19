| Brightness parameters    | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
| brightness multiplier    | int, -255 to 255    | 0             | Negative values darken the image while positive brighten |
| tile height              | int, e.g. 1 to 100  | 32            |                                 |
| randomize (?)            | boolean, 0 or 1     | 1             | 0 = reverse order, 1 = random shuffle |
| scramble probability     | float, 0.0 to 1.0   | 1.0           | probability of tile being moved |

This filter darkens or brightens the wallpaper.

Example:

**Before**

![brightness_before.jpg](filters/brightness/brightness_before.jpg)

**Brighten**

```rb
{ effect = "brightness", params = ( 50 ) },
```
![brightness_after_brighten.jpg](filters/brightness/brightness_after_brighten.jpg)

**Darken**

```rb
{ effect = "brightness", params = ( -50 ) },
```
![brightness_after_darken.jpg](filters/brightness/brightness_after_darken.jpg)

Back to [[Filters]].
