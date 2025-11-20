| Sobel parameters         | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
|                          |                     |               | takes no arguments              |

Simple filter that is used for edge detection. Identifies object boundaries by calculating the
gradient magnitude of pixel intensity changes.

It uses two 3x3 convolution kernels to approximate the horizontal and vertical derivatives
of an image, then combines these to highlight edges where intensity changes abruptly.

Example:

**Before**

![sobel_before.jpg](filters/sobel/sobel_before.jpg)

**Sobel**

```rb
{ effect = "sobel", params = ( ) },
```
![sobel_after.jpg](filters/sobel/sobel_after.jpg)


Back to [[Filters]].
