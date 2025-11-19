| Channels parameters      | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
| keep red channel (?)     | boolean, 0 or 1     | 0             |                                 |
| keep green channel (?)   | boolean, 0 or 1     | 0             |                                 |
| keep blue channel (?)    | boolean, 0 or 1     | 0             |                                 |

This filter can be used to keep e.g. only one channel. If no channels are kept then the output
will be black.

Example:

**Before**

![channels_before.jpg](filters/channels/channels_before.jpg)

**Keep red**

```rb
{ effect = "channels", params = ( 1, 0, 0 ) },
```
![channels_keep_red.jpg](filters/channels/channels_keep_red.jpg)

**Drop red** (keep blue and green channels)

```rb
{ effect = "channels", params = ( 0, 1, 1 ) },
```
![channels_drop_red.jpg](filters/channels/channels_drop_red.jpg)

Back to [[Filters]].
