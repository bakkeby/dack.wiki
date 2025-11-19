| Flip parameters          | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
| flip horizontally (?)    | boolean, 0 or 1     | 0             |                                 |
| flip vertically (?)      | boolean, 0 or 1     | 0             |                                 |

Filter that flips the image either vertically or horizontally. If the image is flipped both
vertically and horizontally then it will be rotated 180 degrees.

Example:

**Before**

![flip_before.jpg](filters/flip/flip_before.jpg)

**Flip horizontal**

```rb
{ effect = "flip", params = ( 1, 0 ) },
```
![flip_horizontal.jpg](filters/flip/flip_horizontal.jpg)

**Flip vertical**

```rb
{ effect = "flip", params = ( 0, 1 ) },
```
![flip_vertical.jpg](filters/flip/flip_vertical.jpg)

**Rotate 180 degrees**
```rb
{ effect = "flip", params = ( 1, 1 ) },
```
![flip_180.jpg](filters/flip/flip_180.jpg)

Back to [[Filters]].
