## `BaseStream<T, S>` — Introduction

`BaseStream` is the **parent interface for all Java Stream types**. It was introduced in **Java 8** as part of the `java.util.stream` package.

The main stream interfaces are:

* `Stream<T>` — stream of objects
* `IntStream` — stream of `int`
* `LongStream` — stream of `long`
* `DoubleStream` — stream of `double`

All of them are built on top of `BaseStream`.

```java
public interface BaseStream<T, S extends BaseStream<T, S>>
        extends AutoCloseable
```

A simple way to visualize it:

```text
                 BaseStream<T, S>
                       |
        +--------------+--------------+--------------+
        |              |              |              |
    Stream<T>      IntStream      LongStream    DoubleStream
```

> The primitive streams (`IntStream`, `LongStream`, `DoubleStream`) specialize the concept so Java can process primitive values without boxing them into wrapper objects.

## Understanding the generic parameters

The declaration can initially look complicated:

```java
BaseStream<T, S extends BaseStream<T, S>>
```

There are two type parameters.

### `T`

`T` represents the **type of elements in the stream**.

For example:

```java
Stream<String>
```

has:

```text
T = String
```

And:

```java
Stream<Employee>
```

has:

```text
T = Employee
```

### `S`

`S` represents the **actual stream type**.

This is used so methods such as:

```java
parallel()
sequential()
unordered()
onClose()
```

can return the appropriate stream type rather than simply returning `BaseStream`.

For example:

```java
Stream<String> stream = ...;

Stream<String> result = stream.parallel();
```

The `parallel()` method returns `S`, which for `Stream<String>` is effectively `Stream<String>`.

This pattern is called a **self-referential generic type** (or CRTP-style generic pattern).

## `iterator()`

```java
Iterator<T> iterator();
```

Returns an `Iterator` that can traverse the elements of the stream.

Example:

```java
Stream<String> stream = Stream.of("A", "B", "C");

Iterator<String> iterator = stream.iterator();

while (iterator.hasNext()) {
    System.out.println(iterator.next());
}
```

Output:

```text
A
B
C
```

### Important point

`iterator()` is a **terminal operation**.

Once you obtain and consume the iterator, the stream is considered consumed.

You cannot do this:

```java
Stream<String> stream = Stream.of("A", "B", "C");

Iterator<String> iterator = stream.iterator();

stream.count(); // ❌ IllegalStateException
```

### Why does a Stream have `iterator()`?

Normally, streams provide higher-level operations:

```java
stream
    .filter(...)
    .map(...)
    .forEach(...);
```

But sometimes you need manual control over traversal.

That's why the JDK documentation calls `iterator()` an **"escape hatch"**.

## `spliterator()`

```java
Spliterator<T> spliterator();
```

Returns a `Spliterator` for traversing the stream.

Example:

```java
Stream<String> stream = Stream.of("A", "B", "C");

Spliterator<String> spliterator = stream.spliterator();

spliterator.forEachRemaining(System.out::println);
```

Output:

```text
A
B
C
```

## What is a `Spliterator`?

The name comes from:

```text
SPLIT + ITERATOR
```

Unlike a normal `Iterator`, a `Spliterator` can **split the data into pieces**.

For example:

```text
Original data

A B C D E F G H
```

can potentially be divided into:

```text
Part 1             Part 2

A B C D             E F G H
```

Those parts can then be processed independently.

This is particularly important for **parallel streams**.

```java
Stream.of(1, 2, 3, 4, 5, 6, 7, 8)
      .parallel()
      .forEach(System.out::println);
```

Internally, stream processing can use `Spliterator` to divide the source into portions.

### `iterator()` vs `spliterator()`

| `iterator()`           | `spliterator()`                  |
| ---------------------- | -------------------------------- |
| Sequential traversal   | Traversal + splitting            |
| One element at a time  | Can partition data               |
| Older Java abstraction | Designed for streams/parallelism |
| `Iterator<T>`          | `Spliterator<T>`                 |

Like `iterator()`, `spliterator()` is a **terminal operation**.

## `isParallel()`

```java
boolean isParallel();
```

Tells you whether the stream is configured to execute in parallel.

Example:

```java
Stream<Integer> stream = Stream.of(1, 2, 3);

System.out.println(stream.isParallel());
```

Output:

```text
false
```

Now:

```java
Stream<Integer> stream =
        Stream.of(1, 2, 3).parallel();

System.out.println(stream.isParallel());
```

Output:

```text
true
```

You can also switch it:

```java
Stream<Integer> stream = Stream.of(1, 2, 3);

System.out.println(stream.isParallel()); // false

stream = stream.parallel();

System.out.println(stream.isParallel()); // true
```

### Important

`isParallel()` doesn't execute the stream.

It simply tells you the **execution mode that would be used for a terminal operation**.

## `sequential()`

```java
S sequential();
```

Returns a stream configured for **sequential execution**.

Example:

```java
Stream<Integer> stream =
        Stream.of(1, 2, 3, 4)
              .parallel();

System.out.println(stream.isParallel()); // true

stream = stream.sequential();

System.out.println(stream.isParallel()); // false
```

So:

```text
parallel stream
      |
      | sequential()
      ↓
sequential stream
```

### Example

```java
Stream.of(1, 2, 3, 4)
      .parallel()
      .sequential()
      .forEach(System.out::println);
```

The terminal operation will execute sequentially.

### Is a new stream always created?

No.

The documentation says it **may return itself**.

For example, if the stream is already sequential, there is no need to create another object.

## `parallel()`

```java
S parallel();
```

Returns a stream configured for **parallel execution**.

Example:

```java
Stream<Integer> stream =
        Stream.of(1, 2, 3, 4);

stream = stream.parallel();

System.out.println(stream.isParallel());
```

Output:

```text
true
```

Then:

```java
stream.forEach(System.out::println);
```

may process elements using multiple threads.

Conceptually:

```text
             Stream
                |
          parallel()
                |
       +--------+--------+
       |        |        |
      Task     Task     Task
       |        |        |
       +--------+--------+
                |
             result
```

### Important misconception

Parallel stream does **not** mean:

> "Every element gets a separate thread."

Instead, Java's stream implementation partitions work and uses a **ForkJoinPool/common pool** to process tasks in parallel.

Also, parallelism does not automatically make code faster. For small datasets or expensive synchronization, it can actually be slower.

## `unordered()`

```java
S unordered();
```

Returns an equivalent stream that is **unordered**.

This method is slightly subtle.

It does **not necessarily shuffle the elements**.

Instead, it tells the stream pipeline:

> "I don't require encounter order."

For example, suppose:

```java
Stream.of("A", "B", "C", "D")
```

has an encounter order:

```text
A → B → C → D
```

If you call:

```java
stream.unordered()
```

you're saying that subsequent operations don't need to preserve that order.

This can allow the implementation to optimize certain operations, particularly with parallel streams.

### Example

```java
Stream.of(1, 2, 3, 4, 5)
      .unordered()
      .parallel()
      .forEach(System.out::println);
```

The output order should not be relied upon.

You might see:

```text
3
1
5
2
4
```

or another order.

### Important distinction

```java
unordered()
```

does **not mean**:

```text
Randomize the elements
```

It means:

```text
Order is no longer required by the pipeline.
```

## `onClose()`

```java
S onClose(Runnable closeHandler);
```

Registers an action that should execute when the stream is closed.

Example:

```java
Stream<String> stream =
        Stream.of("A", "B", "C")
              .onClose(() -> System.out.println("Stream closed"));

stream.forEach(System.out::println);

stream.close();
```

Output:

```text
A
B
C
Stream closed
```

This is particularly useful when a stream is associated with a resource.

For example:

```java
Stream<String> stream = Files.lines(path)
        .onClose(() -> System.out.println("File stream closed"));
```

Then:

```java
stream.close();
```

runs the registered close handler.

### Multiple `onClose()` handlers

You can register more than one:

```java
Stream<String> stream =
        Stream.of("A")
              .onClose(() -> System.out.println("First"))
              .onClose(() -> System.out.println("Second"));
```

Then:

```java
stream.close();
```

produces:

```text
First
Second
```

They execute in the order in which they were added.

The interface also specifies that **all close handlers are attempted even if one throws an exception**. If handlers throw multiple exceptions, the first is propagated and later ones can be attached as suppressed exceptions.

## `close()`

```java
void close();
```

Closes the stream and causes registered close handlers to execute.

Example:

```java
Stream<String> stream =
        Stream.of("A", "B", "C")
              .onClose(() -> System.out.println("Closing..."));

stream.close();
```

Output:

```text
Closing...
```

Because `BaseStream` extends:

```java
AutoCloseable
```

you can also use **try-with-resources**:

```java
try (Stream<String> stream = Files.lines(path)) {
    stream.forEach(System.out::println);
}
```

When the `try` block finishes, Java automatically calls:

```java
stream.close();
```

This is one of the most important practical uses of `close()`.

## One important thing: Streams are single-use

A stream should generally be thought of as a **pipeline that can be consumed only once**.

For example:

```java
Stream<Integer> stream =
        Stream.of(1, 2, 3, 4);

long count = stream.count();

long sum = stream.reduce(0, Integer::sum); // ❌
```

The second operation fails because the stream has already been consumed.

If you need another traversal, create another stream:

```java
Stream<Integer> stream1 = Stream.of(1, 2, 3, 4);
long count = stream1.count();

Stream<Integer> stream2 = Stream.of(1, 2, 3, 4);
long sum = stream2.reduce(0, Integer::sum);
```

## The big picture

You can remember `BaseStream` as providing **five fundamental capabilities**:

| Method          | Purpose                     | Category                          |
| --------------- | --------------------------- | --------------------------------- |
| `iterator()`    | Manually traverse elements  | Terminal                          |
| `spliterator()` | Traverse/split elements     | Terminal                          |
| `isParallel()`  | Check parallel mode         | Query                             |
| `sequential()`  | Switch to sequential mode   | Intermediate                      |
| `parallel()`    | Switch to parallel mode     | Intermediate                      |
| `unordered()`   | Remove ordering requirement | Intermediate                      |
| `onClose()`     | Register cleanup action     | Intermediate                      |
| `close()`       | Close stream/run handlers   | Terminal-like lifecycle operation |

### In one sentence

**`BaseStream` defines the common infrastructure for Java streams—how they are traversed, whether they execute sequentially or in parallel, whether encounter order matters, and how they are closed.**

The actual data-processing operations such as `filter()`, `map()`, `reduce()`, `collect()`, `forEach()`, etc. are primarily defined by the specialized interfaces such as `Stream<T>`.
