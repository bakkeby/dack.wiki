| Logo parameters          | Argument                               | Default value | Notes        |
|--------------------------|----------------------------------------|---------------|--------------|
| hex or named color       | string, e.g. "#00FF00" or "foreground" |               |              |

This is a rather specific feature that has been implemented as a filter option.

In practice it "draws" a logo by painting a series of rectangles defined in an array in the
configuration file.

```rb
# When the logo filter is used the below settings control
# the size, positioning and shape of the logo.
logo:
{
	# Size of each pixel of the logo
	size = 20;
	# This is a list of rectangles that will be drawn to make up the logo.
	# It is a grid pattern with scale 1:1 and the settings here make
	# up the logo "dusk".
	rectangles = (
		#  x   y   w   h #
		(  0,  3,  1,  3 ), # d
		(  1,  3,  2,  1 ), # d
		(  0,  5,  4,  1 ), # d
		(  3,  0,  1,  5 ), # d
		(  5,  5,  4,  1 ), # u
		(  5,  3,  1,  2 ), # u
		(  8,  3,  1,  2 ), # u
		( 10,  3,  4,  1 ), # s
		( 10,  5,  4,  1 ), # s
		( 15,  0,  1,  6 ), # k
		( 15,  0,  1,  6 ), # k
		( 16,  3,  2,  1 ), # k
		( 18,  2,  1,  1 ), # k
		( 18,  4,  1,  2 )  # k
	);
}
```

The size of the logo can be controlled by the `size` option which indicates the size of each
"pixel" in the 1:1 scale grid pattern of rectangle coordinates.

The idea comes fom the `dwmlogo` patch for slock.

Example:

**Before**

![logo_before.jpg](filters/logo/logo_before.jpg)

**Logo**

```rb
{ effect = "logo", params = ("#492b2d") },
```
![logo_after.jpg](filters/logo/logo_after.jpg)

If you have a graphical logo in the form of a transparent png file or otherwise then you can use
the [image](image) filter instead.

Back to [[Filters]].
