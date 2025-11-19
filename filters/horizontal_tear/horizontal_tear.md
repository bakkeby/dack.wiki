| Horizontal tear parameters    | Argument            | Default value | Notes                           |
|-------------------------------|---------------------|---------------|---------------------------------|
| max horizontal shift (pixels) | int                 | 30            |                                 |
| tear probability              | float, 0.0 to 1.0   | 0.02          | chance of tear per row          |
| tear height in rows           | int                 | 8             |                                 |

Filter that shifts pixels horizontally in a random manner to create glitch effects.

Example:

**Before**

![horizontal_tear_before.jpg](filters/horizontal_tear/horizontal_tear_before.jpg)

**Horizontal tear**

```rb
{ effect = "horizontal_tear", params = ( 30, 0.02, 8 ) },
```
![horizontal_tear_after.jpg](filters/horizontal_tear/horizontal_tear_after.jpg)

```rb
{ effect = "horizontal_tear", params = ( 100, 0.22, 2 ) },
```
![horizontal_tear_after2.jpg](filters/horizontal_tear/horizontal_tear_after2.jpg)

Back to [[Filters]].
