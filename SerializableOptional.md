This feature mitigates the problems caused by the fact that Java 8's [`Optional` is not serializable](http://blog.codefx.org/jdk/dev/why-isnt-optional-serializable/).

After describing the [concept](#concept) some [examples](#examples) are given. More can be found in the [self-contained demo](https://github.com/CodeFX-org/LibFX/blob/master/src/demo/java/org/codefx/libfx/serialization/SerializableOptionalDemo.java). The [comment on `SerializableOptional`](http://libfx.codefx.org/javadoc/org/codefx/libfx/serialization/SerializableOptional.html) gives a detailed explanation of how it can be used.

## Concept

This feature only consists of the class `SerializableOptional`, which simply wraps an `Optional` but is serializable.

There are several ways to use this class:
* as a return or argument type for methods which need all instances going in and coming out to be serializable
* as a field type in a serializable class
* as a replacement for `Optional` when writing to the output stream

## Examples

Switching between `Optional` and `SerializableOptional` is easy:

```Java
Optional<String> someOptional;
SerializableOptional<String> serializableOptional =
		SerializableOptional.fromOptional(someOptional);
Optional<String> optional = serializableOptional.asOptional();
```

It is not necessary to first create an `Optional`. `SerializableOptional` provides equivalents of `Optional`s static factory methods:

```Java
SerializableOptional<String> empty = SerializableOptional.empty();
SerializableOptional<String> full = SerializableOptional.of("value");
SerializableOptional<String> maybe = SerializableOptional.ofNullable(string);
```

Calls to methods using this class as an argument or return type look like this:

```Java
// 'search' return a 'SerializableOptional'; unwrap it using 'asOptional'
Optional<String> searchResult = search(id).asOptional();
// 'log's second argument is of type 'SerializableOptional';
// wrap the optional using 'fromOptional'
log(id, SerializableOptional.fromOptional(searchResult));

```