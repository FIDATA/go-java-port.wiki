Go | Java | Notes
-- | ---- | -----
`bool`       | `boolean`   |
`byte`       | `byte`      | for anything except characters
`byte`       | `char`      | for characters
`complex128` | ?           |
`complex64`  | ?           |
`error`      | `Exception` | when `error` is returned in Go, `Exception` is throws in Java
`float32`    | `float`     |
`float64`    | `double`    |
`int`        | -           | Java doesn't have implementation-specific types and any need for them
`int16`      | `short`     |
`int32`      | `int`       |
`int64`      | `long`      |
`int8`       | `byte`      |
`rune`       | `int`       |
`string`     | `String`    |
`uint`       | -           | Java doesn't have implementation-specific types and any need for them
`uint16`     | [`UShort`](http://www.jooq.org/products/jOOU/javadoc/latest/org/joou/UShort.html) | except UTF-16 characters
`uint16`     | `char`      | for UTF-16 characters
`uint32`     | [`UInteger`](http://www.jooq.org/products/jOOU/javadoc/latest/org/joou/UInteger.html), [`UnsignedInteger`](https://google.github.io/guava/releases/27.0-jre/api/docs/com/google/common/primitives/UnsignedInteger.html) |
`uint64`     | [`ULong`](http://www.jooq.org/products/jOOU/javadoc/latest/org/joou/ULong.html), [`UnsignedLong`](https://google.github.io/guava/releases/27.0-jre/api/docs/com/google/common/primitives/UnsignedLong.html) |
`uint8`      | [`UByte`](http://www.jooq.org/products/jOOU/javadoc/latest/org/joou/UByte.html) |
`uintptr`    | -           | Java doesn't have implementation-specific types and any need for them

The reasons why several implementations of unsigned numbers are used are:
1. Implementation of this library uses other Guava features, so it makes sense to use implementation of unsigned numbers already available in classpath
2. Guava doesn't have `UnsignedShort` and `UnsignedByte` classes. See https://github.com/google/guava/pull/2100 for `UnsignedShort`, so we still need another dependency
