| Wallpaper parameters     | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
| path                     | string              |               | Path to image file or directory |
| blend strength           | float, 0.0 to 1.0   | 1.0           |                                 |
| blend mode               | string              | normal        | See [blending modes](Blending_modes) |

This filter loads a wallpaper image from a file.

It takes one or more paths to image files to load, one for each monitor (ordered as per xrandr).

The path can either be to an explicit file, or it can be a directory in which case the file will
be chosen randomly.

Note that the wallpapers do not scale, but will center and crop if the wallpaper is too large.
By default support for loading farbfeld (.ff) images is integrated, but if dack is compiled with
imlib2 support then other file types can be loaded as well (e.g. .png, .jpg).

Optionally the wallpaper can be blended with the underlying image, which can be useful if you have
a custom overlay.

Example:

**Wallpaper**

```rb
{ effect = "wallpaper", params = ( "~/Graphics/wallpapers/" ) },
```

Tip: if you have monitors of different sizes then you can organise wallpapers in directories
based on size and make dack load wallpapers specific for the monitor, e.g.

```rb
{ effect = "wallpaper", params = ( "~/Graphics/wallpapers/2560x1080/", "~/Graphics/wallpapers/1080x1920/" ) },
```

Also see:
   - [image](image)
   - [mask](mask)

Back to [[Filters]].
