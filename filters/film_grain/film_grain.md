| Film grain parameters    | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
| noise strength           | int, e.g. 20        | 0             | A value of 20 means ±20 levels (randomly selected) |

Adds film grain effect (additive noise).

Example:

**Before**

![film_grain_before.jpg](filters/film_grain/film_grain_before.jpg)

**Film grain**

```rb
{ effect = "film_grain", params = ( 20 ) },
```
![film_grain_after.jpg](filters/film_grain/film_grain_after.jpg)

Also see:
   - [noise](noise)
   - [soft_noise](soft_noise)

Back to [[Filters]].
