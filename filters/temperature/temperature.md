| Temperature parameters   | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
| kelvin                   | int, 1000 to 40000  | 1000          |                                 |
| blend strength           | float, 0.0 to 1.0   | 0.0           |                                 |

This filter adjusts the color balance to make the image colder or warmer.

It takes one argument which is the temperature in Kelvin ranging from 1000K to 40000K, where 2000
is very warm (orange), 6500 is neutral white (daylight) and 10000 is cool (giving a blue tint).

Example:

**Before**

![temperature_before.jpg](filters/temperature/temperature_before.jpg)

**Warmer**

```rb
{ effect = "temperature", params = ( 3000, 1.0 ) },
```
![temperature_after.jpg](filters/temperature/temperature_warmer.jpg)

**Colder**

```rb
{ effect = "temperature", params = ( 40000, 1.0 ) },
```
![temperature_after.jpg](filters/temperature/temperature_colder.jpg)

Back to [[Filters]].
