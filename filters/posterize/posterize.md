| Posterize parameters         | Argument            | Default value | Notes                       |
|------------------------------|---------------------|---------------|-----------------------------|
| color levels to retain       | int                 | 2             | how many levels of colors to retain (2 or more) |
| affect the red channel (?)   | boolean, 0 or 1     | 0             |                             |
| affect the green channel (?) | boolean, 0 or 1     | 0             |                             |
| affect the blue channel (?)  | boolean, 0 or 1     | 0             |                             |

This filter reduces the number of colors in the image by specifying the number of levels of colours
to keep.

If no individual RGB channel is specified then all channels will be affected.

Example:

**Before**

![posterize_before.jpg](filters/posterize/posterize_before.jpg)

**Posterize**

```rb
{ effect = "posterize", params = ( 3 ) },
```
![posterize_after.jpg](filters/posterize/posterize_after.jpg)

Posterize affecting the red channel only.

```rb
{ effect = "posterize", params = ( 3, 1, 0, 0 ) },
```
![posterize_after2.jpg](filters/posterize/posterize_after2.jpg)

Also see:
   - [posterize_bit_depth](posterize_bit_depth)

Back to [[Filters]].
