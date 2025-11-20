| Posterize parameters         | Argument            | Default value | Notes                       |
|------------------------------|---------------------|---------------|-----------------------------|
| how many bits to retain      | int, 1 to 16        | 1             | lower numbers have more effect |
| affect the red channel (?)   | boolean, 0 or 1     | 0             |                             |
| affect the green channel (?) | boolean, 0 or 1     | 0             |                             |
| affect the blue channel (?)  | boolean, 0 or 1     | 0             |                             |

This filter reduces the bit depth of an image.

The first argument is a number between 1 and 16 indicating how many bits to retain. The remaining
three arguments are booleans indicating whether the red, green and blue channels are affected.

If no individual RGB channel is specified then all channels will be affected.

Example:

**Before**

![posterize_bit_depth_before.jpg](filters/posterize_bit_depth/posterize_bit_depth_before.jpg)

**Posterize bit depth**

```rb
{ effect = "posterize_bit_depth", params = ( 2, 0, 0, 0 ) },
```
![posterize_bit_depth_after.jpg](filters/posterize_bit_depth/posterize_bit_depth_after.jpg)

Also see:
   - [posterize](posterize)

Back to [[Filters]].
