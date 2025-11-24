This page highlights some filter combinations that I think work well together.

### Honeycomb mask with red/yellow gradient

```rb
{ effect = "film_grain", params = ( 20 ) },
{ effect = "saturation", params = ( 0.0 ) },
{ effect = "gradient_map", params = ( "0:#121214.00,0.25:#492b2d,0.5:#82363a,0.75:#A8A45B,1:#D3D3D2" ) },
{ effect = "mask", params = ( "~/Graphics/masks/honeycomb.png", 1.0 ) },
```

| [film_grain](film_grain) | [saturation](saturation) | [gradient_map](gradient_map) | [mask](mask) |

![red_yellow_honeycomb.jpg](filters/combinations/red_yellow_honeycomb.jpg)

---

### Brown halftone example

```rb
{ effect = "saturation", params = ( 0.0 ) },
{ effect = "contrast", params = ( 2.1 ) },
{ effect = "halftone", params = ( 8, 45, 1, 1.0, 0.0, 0) },
{ effect = "film_grain", params = ( 20 ) },
{ effect = "tint", params = ( 210, 100, 100, 0.3 ) },
```

| [saturation](saturation) | [contrast](contrast) | [halftone](halftone) | [film_grain](film_grain) | [tint](tint) |

![brown_halftone.jpg](filters/combinations/brown_halftone.jpg)

---

### Halftone with red/yellow gradient

```rb
{ effect = "film_grain", params = ( 20 ) },
{ effect = "brightness", params = ( 8.0 ) },
{ effect = "saturation", params = ( 0.0 ) },
{ effect = "halftone", params = ( 8, 45, 1, 0.1, 0.0, 0) },
{ effect = "posterize", params = ( 7, 1, 1, 1 ) },
{ effect = "gradient_map", params = ( "0:#121214.00,0.25:#492b2d,0.5:#82363a,0.75:#A8A45B,1:#D3D3D2" ) },
```
| [film_grain](film_grain) | [brightness](brightness) | [saturation](saturation) | [halftone](halftone) | [posterize](posterize) | [gradient_map](gradient_map) |

![red_yellow_halftone.jpg](filters/combinations/red_yellow_halftone.jpg)

---

### VHS like effects

```rb
{ effect = "film_grain", params = ( 20 ) },
{ effect = "chroma_crawl", params = ( -0.002,  -0.09 ) },
{ effect = "modulation_glitch", params = ( 5, 0.2, 0.01, 1 ) },
{ effect = "color_bleed", params = ( +5, 0.3 ) },
{ effect = "chroma_drift", params = ( +5,  -7, 0, 0 ) },
{ effect = "rain_shift_horz", params = ( 5.0 ) },
{ effect = "crt_effect", params = ( 0.5, 0.05, 1, 1, 0.55 ) },
{ effect = "vhs_warp_chroma", params = ( 20, 5.0, 39, 1 ) },
{ effect = "scanlines", params = ( 4, 0.5 ) },
```

| [film_grain](film_grain) | [chroma_crawl](chroma_crawl) | [modulation_glitch](modulation_glitch) | [color_bleed](color_bleed) | [chroma_drift](chroma_drift) | [rain_shift_horz](rain_shift_horz) | [crt_effect](crt_effect) | [vhs_warp_chroma](vhs_warp_chroma) | [scanlines](scanlines) |

![vhs.jpg](filters/combinations/vhs.jpg)

---

Back to [[Filters]].
