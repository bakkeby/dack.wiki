dack uses runtime configuration via the libconfig library.

The default runtime configuration file `dack.cfg` is located in the project directory and should
be placed in either `~/.config/dack/` or `$XDG_CONFIG_HOME/dack/`. The file is intentionally not
copied during the installation.

Alternatively dack can be run with the `-c` command line argument specifying the full path to the
config file to use.

For syntax highlighting you may try Ruby, awk, cucumber, perl, puppet or R depending on your
preferences.

### colors

This section covers named colors and their associated resource strings.

```rb
colors = (
	{ name = "background", default = "#222222", resource = "background" },
	{ name = "foreground", default = "#FFFFFF", resource = "foreground" },
	{ name = "step_1.00", default = "#000000", resource = "dusk.marked.bg.color" },
	{ name = "step_0.75", default = "#000000", resource = "dusk.titlesel.bg.color" },
	{ name = "step_0.50", default = "#000000", resource = "dusk.titlesel.bg.color" },
	{ name = "step_0.25", default = "#000000", resource = "dusk.titlenorm.bg.color" },
	{ name = "step_0.00", default = "#000000", resource = "dusk.background" }
)
```

The color names are used as references passed to filters that support it.
The resource string, specified in full, defines what X resources values
are going to override said color. This can be used, for example, to load
specific colors from the resource strings of your favourite window manager.

### background filters

This section controls how wallpapers are loaded and manipulated.

```rb
background:
{
	filters = (
		{ effect = "wallpaper", params = ( "/path/to/wallpapers/" ) },
		{ effect = "film_grain", params = ( 20 ) },
		{ effect = "saturation", params = ( 0.0 ) },
		{ effect = "brightness", params = ( 8.0 ) },
		{ effect = "halftone", params = ( 8, 45, 1, 0.1, 0.0, 0) },
		{ effect = "posterize", params = ( 7, 1, 1, 1 ) },
		{ effect = "gradient_map", params = ( "0:step_0.00,0.25:step_0.25,0.5:step_0.50,0.75:step_0.75,1:step_1.00" ) }
	);
}
```

By default if no filters are used the background will be black. Use the
wallpaper filter to load either a specific file or a directory with wallpapers.

```rb
  { effect = "wallpaper", params = ( "/path/to/img1.ff", "/path/to/images/" ) },
```

Refer to the [Filters](Filters) page for a list of available filters and their expected parameters.

### logo

These settings are only used when the [logo](logo) filter is used.

As such the logo settings can generally be ignored and optionally be deleted from the configuration
file.

```rb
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
