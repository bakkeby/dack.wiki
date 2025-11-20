| Pixelate parameters      | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
| block size (pixels)      | int                 | 0             |                                 |

Filter that pixelates the image based on the given block size.

Example:

**Before**

![pixelate_before.jpg](filters/pixelate/pixelate_before.jpg)

**Pixelate**

```rb
{ effect = "pixelate", params = ( 5 ) },
```
![pixelate_after.jpg](filters/pixelate/pixelate_after.jpg)

```rb
{ effect = "pixelate", params = ( 10 ) },
```
![pixelate_after2.jpg](filters/pixelate/pixelate_after2.jpg)

```rb
{ effect = "pixelate", params = ( 15 ) },
```
![pixelate_after3.jpg](filters/pixelate/pixelate_after3.jpg)

Back to [[Filters]].
