| Chroma drift parameters    | Argument             | Default value | Notes                        |
|----------------------------|----------------------|---------------|------------------------------|
| red channel shift amount   | pixels, e.g. 1 to 15 | 0             |                              |
| green channel shift amount | pixels, e.g. 1 to 15 | 0             |                              |
| blue channel shift amount  | pixels, e.g. 1 to 15 | 0             |                              |
| shift direction (?)        | boolean, 0 or 1      | 0             | 0 = horizontal, 1 = vertical |

This filter adds horizontal or vertical chroma shift.

Positive numbers drift right / down, while negative numbers drift left / up.

Example:

**Before**

![chroma_drift_before.jpg](filters/chroma_drift/chroma_drift_before.jpg)

**Chroma drift**

```rb
{ effect = "chroma_drift", params = ( 10, 0, 0, 0 ) },
```
![chroma_drift_after.jpg](filters/chroma_drift/chroma_drift_after.jpg)

You can also do diagonal drift by applying the effect twice, once horizontal and once vertical.

```rb
{ effect = "chroma_drift", params = ( 10, 0, 0, 0 ) },
{ effect = "chroma_drift", params = ( -10, 0, 0, 1 ) },
```
![chroma_drift_after2.jpg](filters/chroma_drift/chroma_drift_after2.jpg)

Back to [[Filters]].
