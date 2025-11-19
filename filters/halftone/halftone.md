| Halftone parameters      | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
| period (cell size)       | int, e.g. 8 or 16   | 8             |                                 |
| angle (degrees)          | float, e.g. 45.0    | 0.0           |                                 |
| invert (?)               | boolean, 0 or 1     | 0             | 0 = black dots, 1 = white dots  |
| blend strength           | float, 0.0 to 1.0   | 0.0           |                                 |
| jitter amount            | float, 0.0 to 1.0   | 0.0           |                                 |
| pattern                  | int, 0, 1 or 2      | 0             | 0 = circle, 1 = line, 2 = diamond |

This filter adds multi-pattern halftone effects with blend and jitter.

Example:

**Before**

![halftone_before.jpg](filters/halftone/halftone_before.jpg)

**halftone**

```rb
{ effect = "halftone", params = ( 8, 45.0, 1, 0.2, 0.05, 2 ) },
```
![halftone_after.jpg](filters/halftone/halftone_after.jpg)

```rb
{ effect = "halftone", params = ( 8, 90.0, 1, 0.7, 0.19, 1 ) },
```
![halftone_after2.jpg](filters/halftone/halftone_after2.jpg)

```rb
{ effect = "halftone", params = ( 4, 90.0, 1, 0.5, 0.09, 0 ) },
```
![halftone_after3.jpg](filters/halftone/halftone_after3.jpg)

```rb
{ effect = "halftone", params = ( 8, 135.0, 1, 0.3, 0, 1 ) },
```
![halftone_after4.jpg](filters/halftone/halftone_after4.jpg)

Back to [[Filters]].
