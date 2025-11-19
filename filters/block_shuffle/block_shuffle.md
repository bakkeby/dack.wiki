| Block shuffle parameters | Argument            | Default value | Notes                           |
|--------------------------|---------------------|---------------|---------------------------------|
| tile width               | int, e.g. 1 to 100  | 32            |                                 |
| tile height              | int, e.g. 1 to 100  | 32            |                                 |
| randomize (?)            | boolean, 0 or 1     | 1             | 0 = reverse order, 1 = random shuffle |
| scramble probability     | float, 0.0 to 1.0   | 1.0           | probability of tile being moved |

This filter divides the image into small squares (tiles) and then rearrange them in a deterministic
or semi-random pattern.

This is more intended for obfuscating / scrambling desktop screenshots in the context of screen
locking rather than as a visual effect applied to wallpapers.

Example:

**Before**

![block_shuffle_before.jpg](filters/block_shuffle/block_shuffle_before.jpg)

**Block Shuffle**

```rb
{ effect = "block_shuffle", params = ( 50, 50, 1, 1.0 ) },
```
![block_shuffle_after.jpg](filters/block_shuffle/block_shuffle_after.jpg)

Back to [[Filters]].
