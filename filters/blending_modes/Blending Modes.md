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

| Blend Mode | How it works | Typical visual effect | Blend |
| --- | --- | --- | --- |
| normal<br>(basic) | Top layer simply covers bottom layer (opacity controls transparency) | Standard painting/stamping. No interaction with underlying pixels. Neutral. | ![blend_normal.jpg](filters/blending_modes/blend_normal.jpg) |
| replace<br>(basic) | Completely replaces underlying pixels | Hard overwrite. Total replacement. | ![blend_replace.jpg](filters/blending_modes/blend_replace.jpg) |
| merge<br>(basic) | Averaging / soft merge | Soft overwrite. Average replacement. | ![blend_merge.jpg](filters/blending_modes/blend_merge.jpg) |
| behind<br>(basic) | Paints only where destination is transparent (with approximation). | Like painting "behind" the content. Paint only in transparent areas. | ![blend_behind.jpg](filters/blending_modes/blend_behind.jpg) |
| dissolve<br>(basic) | Randomly replaces pixels with blend or base based on opacity | Dithered, noisy transparency (only visible at <100% opacity). Pixelated noise transparency. | ![blend_dissolve.jpg](filters/blending_modes/blend_dissolve.jpg) |
| screen<br>(lighten) | Inverts, multiplies, inverts | Brightens dramatically. Black = transparent. Perfect for glows, light leaks, fire. Additive light / bleach. | ![blend_screen.jpg](filters/blending_modes/blend_screen.jpg) |
| lighten / max<br>(lighten) | Takes the lighter value of each channel | Pure brightening (opposite of darken / min). Keeps lightest pixels. | ![blend_lighten.jpg](filters/blending_modes/blend_lighten.jpg)
| color_dodge<br>(lighten) | Inverts base, divides base by blend, brightens intensely | Glowy, high saturation brightening. Often creates halos. Electric brightening. | ![blend_color_dodge.jpg](filters/blending_modes/blend_color_dodge.jpg) |
| linear_dodge / add<br>(lighten) | Base + blend | Brighter than screen, can blow out to pure white. Pure additive brightening. | ![blend_linear_dodge.jpg](filters/blending_modes/blend_linear_dodge.jpg) |
| divide<br>(lighten) | Base ÷ blend | Brightens and reduces contrast. Useful for removing dark gradients or creating high-key looks. Inverse multiplication. | ![blend_divide.jpg](filters/blending_modes/blend_divide.jpg) |
| multiply<br>(darken) | Multiplies base and blend values (like ink or overlapping film) | Darkens, great for shadows, shading, tinting with colors. Natural darkening. | ![blend_multiply.jpg](filters/blending_modes/blend_multiply.jpg) |
| darken / min<br>(darken) | Takes the darker value of each channel | Pure darkening (one of the original Porter-Duff modes). Keeps darkest pixels. | ![blend_darken.jpg](filters/blending_modes/blend_darken.jpg) |
| color_burn<br>(darken) | Inverts base, divides by blend, darkens intensely | Deep, rich darkening with high saturation. Great for dramatic shadows. Fiery, high-contrast darkening. | ![blend_color_burn.jpg](filters/blending_modes/blend_color_burn.jpg) |
| linear_burn<br>(darken) | Base + blend – 255 | Darker than multiply, can go pure black faster. Aggressive darkening. | ![blend_linear_burn.jpg](filters/blending_modes/blend_linear_burn.jpg) |
| subtract<br>(darken) | Base – blend | Aggressive darkening, often goes black quickly. Used in special effects. Extreme subtraction. | ![blend_subtract.jpg](filters/blending_modes/blend_subtract.jpg) |
| overlay<br>(contrast) | Multiply on darks, screen on lights (50% gray = neutral) | Boosts contrast + saturation while preserving highlights/shadows. The classic "make it pop" mode. Balanced dramatic enhancement. | ![blend_overlay.jpg](filters/blending_modes/blend_overlay.jpg) |
| soft_light<br>(contrast) | Gentler version of overlay (diffused spotlight) | Subtle contrast & richness. Standard for beauty retouching, soft dodge/burn. Soft, diffused spotlight. | ![blend_soft_light.jpg](filters/blending_modes/blend_soft_light.jpg) |
| hard_light<br>(contrast) | Same math as overlay but driven by the top layer | Very strong contrast. Great for gritty textures, dramatic lighting. Harsh, intense spotlight. | ![blend_hard_light.jpg](filters/blending_modes/blend_hard_light.jpg) |
| vivid_light<br>(contrast) | Color burn on darks, color dodge on lights | Extremely aggressive contrast + saturation. Can create halos. Great for artistic effects. Nuclear contrast. | ![blend_vivid_light.jpg](filters/blending_modes/blend_vivid_light.jpg) |
| linear_light<br>(contrast) | Linear burn on darks, linear dodge on lights | Strong contrast with less color shift than vivid light. Cleaner look. Bright, linear contrast. | ![blend_linear_light.jpg](filters/blending_modes/blend_linear_light.jpg) |
| pin_light<br>(contrast) | If blend >50% then keep lighter pixel; if <50% then keep darker pixel | Speckled, high-contrast, stylized effect. Useful for extreme textures. Pinpoint extremes. | ![blend_pin_light.jpg](filters/blending_modes/blend_pin_light.jpg) |
| hard_mix<br>(contrast) | Vivid light result, posterized to 8 flat colors (0 or 255 per channel) | Comic-book / 8-bit posterization. Very graphic. Maximum posterization. | ![blend_hard_mix.jpg](filters/blending_modes/blend_hard_mix.jpg) |
| difference / split<br>(inversion) | Absolute difference between base and blend | Color inversion based on difference. Black = no change, white = full inversion. Great for alignment or surreal effects. | ![blend_difference.jpg](filters/blending_modes/blend_difference.jpg) |
| exclusion<br>(inversion) | Like difference but softer (50% gray = full inversion) | Gentler inversion. Produces more pastel results than difference. Soft color negation. | ![blend_exclusion.jpg](filters/blending_modes/blend_exclusion.jpg) |
| grain_extract<br>(special) | Base – blend + 128 (grayscale grain isolation) | Isolates grain/noise texture (result is mid-gray where no difference). Extract film grain. | ![blend_grain_extract.jpg](filters/blending_modes/blend_grain_extract.jpg) |
| grain_merge<br>(special) | Base + blend – 128 | Merges grain/noise realistically onto image. Add film grain. | ![blend_grain_merge.jpg](filters/blending_modes/blend_grain_merge.jpg) |
| color_erase<br>(special) | Reduce destination color toward gray where source is similar | Takes alpha into account. Selective erase. | ![blend_color_erase.jpg](filters/blending_modes/blend_color_erase.jpg) |
| erase<br>(special) | Deletes / blackens out the shape of the source in the destination | Takes alpha into account. Absolute erase. | ![blend_erase.jpg](filters/blending_modes/blend_erase.jpg) |
| attrition<br>(special) | Random erosion effect | Darkens randomly. | ![blend_attrition.jpg](filters/blending_modes/blend_attrition.jpg) |
| hsv_hue<br>(color mode) | Changes the hue only (color wheel position) | Change color while keeping lightness/saturation of base. | ![blend_hsv_hue.jpg](filters/blending_modes/blend_hsv_hue.jpg) |
| hsv_saturation<br>(color mode)  | Changes the saturation only | Desaturate or oversaturate base without changing hue/light. | ![blend_hsv_saturation.jpg](filters/blending_modes/blend_hsv_saturation.jpg) |
| hsv_color<br>(color mode)  | Hue + Saturation (keeps base luminosity) | Classic colorizing mode (e.g., tint B&W photos). | ![blend_hsv_color.jpg](filters/blending_modes/blend_hsv_color.jpg) |
| hsv_luminosity<br>(color mode)  | Only changes luminosity (keeps base hue/saturation) | Apply brightness from one layer without shifting colors. | ![blend_hsv_luminosity.jpg](filters/blending_modes/blend_hsv_luminosity.jpg) |
| lch_hue<br>(color mode)  | Hue in perceptually uniform LCH color space | More accurate hue shifts than HSV (fewer muddy results). | ![blend_lch_hue.jpg](filters/blending_modes/blend_lch_hue.jpg) |
| lch_chroma<br>(color mode)  | Changes chroma (color intensity) in LCH space | Cleaner saturation control than HSV. | ![blend_lch_chroma.jpg](filters/blending_modes/blend_lch_chroma.jpg) |
| lch_color<br>(color mode)  | LCH hue + chroma (keeps base lightness) | Superior colorizing mode (more natural than HSV Color). | ![blend_lch_color.jpg](filters/blending_modes/blend_lch_color.jpg) |
| lch_lightness<br>(color mode)  | Changes lightness in LCH space | Perceptually accurate brightness transfer. | ![blend_lch_lightness.jpg](filters/blending_modes/blend_lch_lightness.jpg) |

### HSV vs. LCH color models

| HSV (Hue, Saturation, Value) | LCH (Lightness, Chroma, Hue) |
| ---------------------------- | ---------------------------- |
| - **Hue**: The color itself (e.g., red, green, blue).<br>- **Saturation**: The intensity of the color.<br>- **Value**: The brightness of the color. | - **Lightness**: How light or dark the color is.<br>- **Chroma**: The purity or intensity of the color.<br>- **Hue**: The color itself (similar to HSV, but with a different starting point). |
| Less uniform. Changes in saturation can be perceived as changes in lightness, even if the "Value" component remains fixed. | More uniform. Designed to better match how humans perceive color differences. |

## Filters

Here are a list of filters that support blending modes:

| Filter                                     | Description                                                        |
|--------------------------------------------|--------------------------------------------------------------------|
| [drop_shadow](drop_shadow)                 | Aims to create a drop shadow effect based on luminance |
| [image](image)                             | Loads an image to be blended on top of the wallpaper |
| [mask](mask)                               | Loads an image to be used as an overlay mask |
| [wallpaper](wallpaper)                     | Loads a wallpaper image from a file |

Back to [Filters](Filters).
