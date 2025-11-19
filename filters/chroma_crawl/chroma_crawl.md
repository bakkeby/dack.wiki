| Chroma crawl parameters  | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
| frequency of oscillation | float, e.g. 0.012   | 0             |                                 |
| strength of modulation   | float, e.g. 0.05    | 0             |                                 |

Chroma crawl aims to add garish artifacts from the analog-TV era, where the color subcarrier was
doing a jittery little dance across the luminance signal. The filter here attempts displacing or
modulating chroma (color) slightly over time or space so the image looks like it is shimmering,
creeping, or crawling across the screen.

There are two settings in this context: the oscillation frequency and the modulation amplitude.

Frequency is the rate at which the color shift wiggles, while the amplitude (strength) is how far
the chroma displacement goes.

Play around with both miniscule values, e.g. 0.0002, and excessively large values for various
effects. Negative values work as well.

Example:

**Before**

![chroma_crawl_before.jpg](filters/chroma_crawl/chroma_crawl_before.jpg)

**chroma_crawl**

```rb
{ effect = "chroma_crawl", params = ( 0.014, 0.15 ) },
```
![chroma_crawl_after.jpg](filters/chroma_crawl/chroma_crawl_after.jpg)

```rb
{ effect = "chroma_crawl", params = ( -0.114, 0.05 ) },
```
![chroma_crawl_after2.jpg](filters/chroma_crawl/chroma_crawl_after2.jpg)

Higher frequency values can also give a sort of scanline look.

```rb
{ effect = "chroma_crawl", params = ( 5.0, 0.25 ) },
```
![chroma_crawl_after3.jpg](filters/chroma_crawl/chroma_crawl_after3.jpg)

Back to [[Filters]].

