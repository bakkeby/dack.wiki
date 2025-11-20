| Screenshot parameters    | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
|                          |                     |               | takes no arguments              |

This filter takes a screenshot of the current desktop and uses that as the base image.

This is primarily intended for screen locking purposes where the lock screen contains for example
a blurred or pixelated view of the desktop.

Example:

```rb
{ effect = "screenshot", params = ( ) },
```

Back to [[Filters]].
