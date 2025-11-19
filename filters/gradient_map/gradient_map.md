| Gradient map parameters  | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
| gradient string          | string of steps     |               | E.g. "0:#000000,0.5:#FF0000,1:#FFFFFF" |
| blend strength           | float, 0.0 to 1.0   | 1.0           |                                 |

This applies a gradient color map based on the brightness of each pixel.

A gradient map is basically a colour-replacement scheme driven by brightness.
You may think of it as a translator of sorts: it looks at how bright each pixel is and swaps
its original colour for a new colour picked from a sliding scale.

The sliding scale in this context is the gradient string, which is a comma separated list of
gradient steps.

A gradient step consists of a threshold value (between 0.0 and 1.0) and the corresponding colour
to use at that threshold.

As an example let's say that we have the gradient string `"0:#000000,0.5:#FF0000,1:#FFFFFF"`.

In simple terms we have that pixels at 50% brightness should be bright red, and the rest should
gradually move towards black or white depending on their brightness level.

This example has three steps (0.0, 0.5 and 1.0), but you can have as many steps as you need. It
is assumed that the steps are ordered from 0.0 to 1.0.

Tip: there is a helper script
[gen_gradient_map_string.sh](https://gist.github.com/bakkeby/051220ec96880dbff0cbc2fdf6bece42)
that can generate these gradient strings using a colour picker (`xcolor`).

Now, it is also possible to use named colours from the `colors` configuration rather than inline
hex values. For example consider the gradient string `"0:step_0.00,0.5:step_0.50,1:step_1.00"`.

The `step_0.00`, `step_0.50` and `step_1.00` values here are references to the following names
in the colors array.

```rb
colors = (
	{ name = "step_1.00", default = "#000000", resource = "dusk.marked.bg.color" },
	{ name = "step_0.50", default = "#000000", resource = "dusk.titlesel.bg.color" },
	{ name = "step_0.00", default = "#000000", resource = "dusk.background" }
)
```

The general idea behind this is that the colours can be loaded at runtime from Xresources, thus
you could have dynamic gradients based on the major colours of the current theme.

Example:

**Before**

![gradient_map_before.jpg](filters/gradient_map/gradient_map_before.jpg)

**gradient_map**

```rb
{ effect = "gradient_map", params = ( "0:#000000,0.5:#FF0000,1:#FFFFFF" ) },
```
![gradient_map_after.jpg](filters/gradient_map/gradient_map_after.jpg)

```rb
{ effect = "gradient_map", params = ( "0:#121214,0.25:#492B2D,0.5:#82363A,0.75:#A8A45B,1:#D3D3D2" ) },
```
![gradient_map_after2.jpg](filters/gradient_map/gradient_map_after2.jpg)

```rb
{ effect = "gradient_map", params = ( "0:#002020,0.20:#8040A0,0.80:#000000,1:#FFFFFF" ) },
```
![gradient_map_after3.jpg](filters/gradient_map/gradient_map_after3.jpg)

Back to [[Filters]].
