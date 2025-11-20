| Tint parameters          | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
| red channel              | int, 0 to 255       | 0             |                                 |
| green channel            | int, 0 to 255       | 0             |                                 |
| blue channel             | int, 0 to 255       | 0             |                                 |
| blend strength           | float, 0.0 to 1.0   | 0.0           |                                 |

Filter that blend each pixel with a given tint color.

This can be used to make the image more green for example. The colour here is indicated with
values 0 to 255 for each of the RGB channels, rather than a hex string. The reason for this is
that when tint is applied often a single channel is used to make the image more red for example.

Example:

**Before**

![tint_before.jpg](filters/tint/tint_before.jpg)

**Green tint**

```rb
{ effect = "tint", params = ( 0, 40, 0, 0.4 ) },
```
![tint_after.jpg](filters/tint/tint_after.jpg)

**Red tint**

```rb
{ effect = "tint", params = ( 80, 20, 0, 0.4 ) },
```
![tint_after2.jpg](filters/tint/tint_after2.jpg)

Back to [[Filters]].
