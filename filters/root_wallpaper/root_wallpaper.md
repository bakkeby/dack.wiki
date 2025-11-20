| Root wallpaper parameters | Argument         | Default value | Notes                           |
|---------------------------|------------------|---------------|---------------------------------|
|                           |                  |               | takes no arguments              |

This filter attempts to use the existing wallpaper as the base image.

The main use case for this is in the context of letting slock use the current wallpaper as the
lock screen.

This has less practical value in the context of setting wallpapers with dack, unless you happen
to use a different wallpaper setter and just use dack to apply effects on top of that.

Example:

```rb
{ effect = "root_wallpaper", params = ( ) },
```

Back to [[Filters]].
