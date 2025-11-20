dack supports a series of blending modes when it comes down to combining one image with another.

What are actually blending modes and how do they work? Conceptually it is easy to imagine one
image being placed on top of another, combined with 50% transparency, ending up with an image
where both can be seen at the same time.

But then there are blending modes like add, subtract, multiply, color burn and so on, and it may
not be immediately obvious what to expect.

An image consists of a series of pixels, and working with RGB we have that each pixel has three
channels; one for each of the red, green and blue colours. For 32-bit images we also have a fourth
which is the alpha channel that indicate the opacity of each pixel.

A blending mode is simply a formula that dictates how the R, G and B colours from one image should
mix with the R, G and B colours from another image.

Let's take the "min" blending mode as an example. All that happens when two images are blended
together is that the amount of e.g. red will be the minimum of the red channel for the pixels
compared.

Below are some visual examples of what the blending modes may look like.

**Before**

![blend_before.jpg](filters/blending_modes/blend_before.jpg) ![flower.png](filters/blending_modes/flower.png)

### normal

![blend_normal.jpg](filters/blending_modes/blend_normal.jpg)

### multiply

![blend_multiply.jpg](filters/blending_modes/blend_multiply.jpg)

### screen

![blend_screen.jpg](filters/blending_modes/blend_screen.jpg)

### overlay

![blend_overlay.jpg](filters/blending_modes/blend_overlay.jpg)

### darken

![blend_darken.jpg](filters/blending_modes/blend_darken.jpg)

### lighten

![blend_lighten.jpg](filters/blending_modes/blend_lighten.jpg)

### hard_mix

![blend_hard_mix.jpg](filters/blending_modes/blend_hard_mix.jpg)

### behind

![blend_behind.jpg](filters/blending_modes/blend_behind.jpg)

### merge

![blend_merge.jpg](filters/blending_modes/blend_merge.jpg)

### split

![blend_split.jpg](filters/blending_modes/blend_split.jpg)

### linear_burn

![blend_linear_burn.jpg](filters/blending_modes/blend_linear_burn.jpg)

### linear_dodge

![blend_linear_dodge.jpg](filters/blending_modes/blend_linear_dodge.jpg)

### color_burn

![blend_color_burn.jpg](filters/blending_modes/blend_color_burn.jpg)

### color_dodge

![blend_color_dodge.jpg](filters/blending_modes/blend_color_dodge.jpg)

### color_erase

![blend_color_erase.jpg](filters/blending_modes/blend_color_erase.jpg)

### add

![blend_add.jpg](filters/blending_modes/blend_add.jpg)

### subtract

![blend_subtract.jpg](filters/blending_modes/blend_subtract.jpg)

### divide

![blend_divide.jpg](filters/blending_modes/blend_divide.jpg)

### replace

![blend_replace.jpg](filters/blending_modes/blend_replace.jpg)

### min

![blend_min.jpg](filters/blending_modes/blend_min.jpg)

### max

![blend_max.jpg](filters/blending_modes/blend_max.jpg)

### soft_light

![blend_soft_light.jpg](filters/blending_modes/blend_soft_light.jpg)

### hard_light

![blend_hard_light.jpg](filters/blending_modes/blend_hard_light.jpg)

### linear_light

![blend_linear_light.jpg](filters/blending_modes/blend_linear_light.jpg)

### pin_light

![blend_pin_light.jpg](filters/blending_modes/blend_pin_light.jpg)

### vivid_light

![blend_vivid_light.jpg](filters/blending_modes/blend_vivid_light.jpg)

### difference

![blend_difference.jpg](filters/blending_modes/blend_difference.jpg)

### exclusion

![blend_exclusion.jpg](filters/blending_modes/blend_exclusion.jpg)

### dissolve

![blend_dissolve.jpg](filters/blending_modes/blend_dissolve.jpg)

### attrition

![blend_attrition.jpg](filters/blending_modes/blend_attrition.jpg)

### erase

![blend_erase.jpg](filters/blending_modes/blend_erase.jpg)

### hsv_hue

![blend_hsv_hue.jpg](filters/blending_modes/blend_hsv_hue.jpg)

### hsv_saturation

![blend_hsv_saturation.jpg](filters/blending_modes/blend_hsv_saturation.jpg)

### hsv_luminosity

![blend_hsv_luminosity.jpg](filters/blending_modes/blend_hsv_luminosity.jpg)

### hsv_color

![blend_hsv_color.jpg](filters/blending_modes/blend_hsv_color.jpg)

### lch_hue

![blend_lch_hue.jpg](filters/blending_modes/blend_lch_hue.jpg)

### lch_chroma

![blend_lch_chroma.jpg](filters/blending_modes/blend_lch_chroma.jpg)

### lch_color

![blend_lch_color.jpg](filters/blending_modes/blend_lch_color.jpg)

### lch_lightness

![blend_lch_lightness.jpg](filters/blending_modes/blend_lch_lightness.jpg)

### grain_extract

![blend_grain_extract.jpg](filters/blending_modes/blend_grain_extract.jpg)

### grain_merge

![blend_grain_merge.jpg](filters/blending_modes/blend_grain_merge.jpg)

## Filters

Here are a list of filters that support blending modes:

| Filter                                     | Description                                                        |
|--------------------------------------------|--------------------------------------------------------------------|
| [drop_shadow](drop_shadow)                 | Aims to create a drop shadow effect based on luminance |
| [image](image)                             | Loads an image to be blended on top of the wallpaper |
| [mask](mask)                               | Loads an image to be used as an overlay mask |
| [wallpaper](wallpaper)                     | Loads a wallpaper image from a file |

Back to [Filters](Filters).
