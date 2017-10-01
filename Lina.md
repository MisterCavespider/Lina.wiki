`Lina` is the central interface used in this library.

## Usage
It is assumed that classes which use Lina extend `Mesh`.

Implementing `Lina` is quite simple:
 - `setAllBuffers()` is supposed to call `setIndexBuffer()`, `setVertexBuffer()`, and `setColorBuffer()`. Optionally also some other update calls.
 - `setIndexBuffer()` must set the buffer for the indices of the `Mesh`.
 - `setVertexBuffer()` must set the buffer for the vertices.
 - `setColorBuffer()` must set the buffer for the colors.

### Examples

For examples, see the code for
[`LineArray`](https://github.com/MisterCavespider/Lina/blob/master/src/main/java/io/github/mistercavespider/lina/LineArray.java)
or
[`LineString`](https://github.com/MisterCavespider/Lina/blob/master/src/main/java/io/github/mistercavespider/lina/LineString.java).