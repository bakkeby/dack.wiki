| Modulation glitch parameters | Argument            | Default value | Notes                       |
|------------------------------|---------------------|---------------|-----------------------------|
| max jitter distance (pixels) | int                 | 10            |                             |
| color modulation strength    | float, 0.0 to 1.0   | 0.2           |                             |
| noise probability per pixel  | float, 0.0 to 1.0   | 0.01          | chance of random noise per pixel |
| chroma separation (?)        | boolean, 0 or 1     | 0             | whether to use RGB channel separation or not |

This filter create glitch effects by applying jitter, colour modulation, noise and RGB separation.

Example:

**Before**

![modulation_glitch_before.jpg](filters/modulation_glitch/modulation_glitch_before.jpg)

**Modulation glitch without chroma separation**

```rb
{ effect = "modulation_glitch", params = ( 10, 0.2, 0.01, 0 ) },
```
![modulation_glitch_after.jpg](filters/modulation_glitch/modulation_glitch_after.jpg)

**Modulation glitch with chroma separation**

```rb
{ effect = "modulation_glitch", params = ( 10, 0.2, 0.01, 1 ) },
```
![modulation_glitch_after2.jpg](filters/modulation_glitch/modulation_glitch_after2.jpg)

Back to [[Filters]].
