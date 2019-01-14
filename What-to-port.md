First attempt was to port all Go language features, starting from built-in, so that code ported to Java would look as close to Go as possible.
For example:
```go
a := make([]byte, c)
copy(a, d)
```
would become:
```java
byte[] a = makebytes(c);
copy(a, d);
```

However, this is syntactic sugar only. Except nice and compatible syntax, it doesn't add anything useful, what can't be done with a couple of lines in pure Java:
```java
byte[] a = new byte[c];
System.arraycopy(d, 0, a, 0, Math.min(d.length, a.length));
```

Considering amount of work required to port, test and maintain these features, and how little benefit they provide, they were cut out. Current version contains only non-trivial functions, that are not trivial to implement in pure Java and so have some usefulness.

Maybe the whole Go syntax will be still ported in the future, but there are no free hands for that for now. PRs for such features are welcome, if PR author is ready to maintain his port.