Java doesn't have built-in slices.
Since JDK 7u6 `String#substring` copies data.
If we port code literally and use `substring` as a replacement for Go's string slices, such implementation would be very inefficient comparing to Go.
Groovy has slices syntax, but under the hood it copies data too.

To emulate Go behavior efficiently, we would need slices that don't allocate new memory and don't copy sliced data.

Current version of this library doesn't contain slices.

This page covers some ideas how slices could be implemented:

1. Custom classes wrapping arrays
2. [CharBuffer](docs.oracle.com/javase/8/docs/api/java/nio/CharBuffer.html) and other [Buffers](https://docs.oracle.com/javase/8/docs/api/java/nio/Buffer.html)
3. [String implementation from JDK pre-7u6](http://hg.openjdk.java.net/jdk7u/jdk7u/jdk/file/617a55f2478b/src/share/classes/java/lang/String.java)
4. [Boon](https://github.com/boonproject/boon)

However, using slices is still not very efficient.

A lot of Go code use slices heavily, while iterating over arrays or strings.
Creating new `Slice` instance in each iteration to throw it away in the next is not very efficient.
That would be not just syntactic sugar that [we decided not to port](What-to-port), but a performance penalty.
Java is already more or less slower than Go.

Current implementation uses more procedural style with indexes instead of slices which is the most efficient approach.
