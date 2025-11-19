| Emboss parameters        | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
| intensity                | float, 0.0 to 2.0   | 1.0           | scaling of relief               |
| direction X offset       | int, e.g. 1         | 1             |                                 |
| direction Y offset       | int, e.g. 1         | 1             |                                 |
| blend strength           | float, 0.0 to 1.0   | 1.0           | 1.0 means full replace          |

A relief filter (sometimes called emboss) simulates depth by detecting edges and shading them
as if lit from a particular angle.

Example:

**Before**

![emboss_before.jpg](filters/emboss/emboss_before.jpg)

**Emboss**

```rb
{ effect = "emboss", params = ( 1.0, 1, 1, 1.0 ) },
```
![emboss_after.jpg](filters/emboss/emboss_after.jpg)


```rb
{ effect = "emboss", params = ( 9.5, 2, 2, 1.0 ) },
```
![emboss_after2.jpg](filters/emboss/emboss_after2.jpg)


Back to [[Filters]].
