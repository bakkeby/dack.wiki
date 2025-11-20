| Wave distortion parameters | Argument            | Default value | Notes                         |
|----------------------------|---------------------|---------------|-------------------------------|
| amplitude                  | float               | 0.0           | max horizontal shift          |
| frequency                  | float               | 0.0           | wave frequency                |
| phase                      | float               | 0.0           | phase offset                  |

Filter that generates wave distortions.

Example:

**Before**

![wave_distortion_before.jpg](filters/wave_distortion/wave_distortion_before.jpg)

**Wave distortion**

```rb
{ effect = "wave_distortion", params = ( 10, 0.144, 1.5 ) },
```
![wave_distortion_after.jpg](filters/wave_distortion/wave_distortion_after.jpg)

Back to [[Filters]].
