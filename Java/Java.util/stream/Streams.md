The **Java Streams API** (`java.util.stream`) lets you process collections and other data sources in a declarative way—filtering, transforming, sorting, grouping, reducing, and collecting data.

Below is a comprehensive guide to the **Stream API methods**, organized by category.

# Java Streams API

## What is a Stream?

A Stream is a sequence of elements that supports operations such as:

```java
List<Integer> numbers = List.of(1, 2, 3, 4, 5);

numbers.stream()
       .filter(n -> n % 2 == 0)
       .forEach(System.out::println);
```

Output:

```text
2
4
```

A stream **does not store data**. It processes data from a source such as:

* `List`
* `Set`
* Arrays
* Maps (indirectly)
* Files
* Generated values
* Other streams

## Stream Pipeline

Most Stream operations follow:

```text
Source → Intermediate Operations → Terminal Operation
```

Example:

```java
List<String> names = List.of("John", "Alice", "Bob", "Andrew");

names.stream()              // Source
     .filter(n -> n.length() > 3)  // Intermediate
     .map(String::toUpperCase)     // Intermediate
     .forEach(System.out::println); // Terminal
```

## Creating Streams

### `stream()`

Creates a sequential stream from a collection.

```java
List<String> names = List.of("A", "B", "C");

Stream<String> stream = names.stream();
```

### `parallelStream()`

Creates a parallel stream.

```java
names.parallelStream()
     .forEach(System.out::println);
```

Use parallel streams carefully; parallelism is not automatically faster.

### `Stream.of()`

```java
Stream<String> stream =
    Stream.of("A", "B", "C");
```

Multiple values:

```java
Stream.of(10, 20, 30, 40);
```

### `Stream.empty()`

Creates an empty stream.

```java
Stream<String> stream = Stream.empty();
```

### `Stream.ofNullable()`

Java 9+.

Creates a stream containing one element, or an empty stream if the value is `null`.

```java
Stream.ofNullable("Hello");
```

```java
Stream.ofNullable(null);
```

Useful for avoiding:

```java
if (value != null)
```

### `Arrays.stream()`

```java
int[] numbers = {1, 2, 3, 4};

Arrays.stream(numbers)
      .forEach(System.out::println);
```

For a portion of an array:

```java
Arrays.stream(numbers, 1, 3);
```

This processes indexes `1` through `2`.

### `Stream.builder()`

```java
Stream<String> stream = Stream.<String>builder()
        .add("A")
        .add("B")
        .add("C")
        .build();
```

### `Stream.iterate()`

Generate values based on previous values.

```java
Stream.iterate(1, n -> n + 1)
      .limit(5)
      .forEach(System.out::println);
```

Output:

```text
1
2
3
4
5
```

Java 9+ also supports a predicate:

```java
Stream.iterate(
    1,
    n -> n <= 10,
    n -> n + 1
);
```

### `Stream.generate()`

Generates values using a `Supplier`.

```java
Stream.generate(Math::random)
      .limit(5)
      .forEach(System.out::println);
```

Without `limit()`, it is potentially infinite.

## Intermediate Operations

Intermediate operations return another Stream.

They are **lazy**—they don't execute until a terminal operation is called.

The major intermediate methods are:

```text
filter()
map()
mapToInt()
mapToLong()
mapToDouble()
flatMap()
flatMapToInt()
flatMapToLong()
flatMapToDouble()
distinct()
sorted()
peek()
limit()
skip()
takeWhile()
dropWhile()
unordered()
parallel()
sequential()
```

### `filter()`

Keeps elements satisfying a condition.

```java
List<Integer> numbers =
    List.of(1, 2, 3, 4, 5);

numbers.stream()
       .filter(n -> n % 2 == 0)
       .forEach(System.out::println);
```

Output:

```text
2
4
```

Syntax:

```java
filter(Predicate<T>)
```

### `map()`

Transforms every element.

```java
List<String> names =
    List.of("john", "alice", "bob");

List<String> result =
    names.stream()
         .map(String::toUpperCase)
         .toList();
```

Result:

```text
[JOHN, ALICE, BOB]
```

Example:

```java
List<Integer> numbers = List.of(1, 2, 3);

List<Integer> squares =
    numbers.stream()
           .map(n -> n * n)
           .toList();
```

Result:

```text
[1, 4, 9]
```

### `mapToInt()`

Converts objects to an `IntStream`.

```java
List<String> names =
    List.of("John", "Alice", "Bob");

int totalLength =
    names.stream()
         .mapToInt(String::length)
         .sum();
```

Result:

```text
11
```

### `mapToLong()`

```java
long total =
    List.of(10, 20, 30)
        .stream()
        .mapToLong(Integer::longValue)
        .sum();
```

### `mapToDouble()`

```java
double total =
    List.of(10, 20, 30)
        .stream()
        .mapToDouble(Integer::doubleValue)
        .sum();
```

### `flatMap()`

One of the **most important Stream methods**.

`map()`:

```text
Object → Object
```

`flatMap()`:

```text
Object → Stream of Objects → flattened Stream
```

Example:

```java
List<List<Integer>> numbers =
    List.of(
        List.of(1, 2),
        List.of(3, 4),
        List.of(5, 6)
    );
```

Using `flatMap()`:

```java
List<Integer> result =
    numbers.stream()
           .flatMap(List::stream)
           .toList();
```

Result:

```text
[1, 2, 3, 4, 5, 6]
```

Without `flatMap()`:

```java
numbers.stream()
       .map(List::stream)
```

would produce:

```text
Stream<Stream<Integer>>
```

### `flatMapToInt()`

```java
Stream<String> words =
    Stream.of("abc", "de");

words.flatMapToInt(
        s -> s.chars()
)
.forEach(System.out::println);
```

### `flatMapToLong()`

Flattens into a `LongStream`.

```java
Stream<List<Long>> data = ...;

data.flatMapToLong(list ->
    list.stream().mapToLong(Long::longValue)
);
```

### `flatMapToDouble()`

Flattens into a `DoubleStream`.

```java
Stream<List<Double>> data = ...;

data.flatMapToDouble(list ->
    list.stream().mapToDouble(Double::doubleValue)
);
```

### `distinct()`

Removes duplicates.

```java
List<Integer> numbers =
    List.of(1, 2, 2, 3, 3, 3);

List<Integer> result =
    numbers.stream()
           .distinct()
           .toList();
```

Result:

```text
[1, 2, 3]
```

Uses `equals()`/`hashCode()` semantics.

### `sorted()`

Natural ordering.

```java
List<Integer> result =
    List.of(5, 2, 8, 1)
        .stream()
        .sorted()
        .toList();
```

Result:

```text
[1, 2, 5, 8]
```

### `sorted(Comparator)`

Custom ordering:

```java
List<String> result =
    List.of("John", "Alexander", "Bob")
        .stream()
        .sorted(Comparator.comparingInt(String::length))
        .toList();
```

Descending:

```java
.sorted(Comparator.reverseOrder())
```

### `peek()`

Allows you to inspect elements as they pass through the pipeline.

```java
List<Integer> result =
    List.of(1, 2, 3)
        .stream()
        .peek(n -> System.out.println("Before: " + n))
        .map(n -> n * 2)
        .peek(n -> System.out.println("After: " + n))
        .toList();
```

#### Important

`peek()` is primarily intended for **debugging/inspection**, not for implementing business logic or side effects.

### `limit()`

Takes at most `n` elements.

```java
List<Integer> result =
    Stream.of(1, 2, 3, 4, 5)
          .limit(3)
          .toList();
```

Result:

```text
[1, 2, 3]
```

Especially useful with infinite streams:

```java
Stream.iterate(1, n -> n + 1)
      .limit(10)
      .forEach(System.out::println);
```

### `skip()`

Skips the first `n` elements.

```java
List<Integer> result =
    Stream.of(1, 2, 3, 4, 5)
          .skip(2)
          .toList();
```

Result:

```text
[3, 4, 5]
```

### `takeWhile()`

Java 9+.

Takes elements **while the condition is true**.

```java
List<Integer> result =
    Stream.of(2, 4, 6, 7, 8, 10)
          .takeWhile(n -> n % 2 == 0)
          .toList();
```

Result:

```text
[2, 4, 6]
```

Notice that it stops at `7`.

It is **not equivalent to `filter()`**.

### `dropWhile()`

Java 9+.

Drops elements while the condition is true, then keeps the rest.

```java
List<Integer> result =
    Stream.of(2, 4, 6, 7, 8, 10)
          .dropWhile(n -> n % 2 == 0)
          .toList();
```

Result:

```text
[7, 8, 10]
```

### `unordered()`

Removes the stream's encounter-order constraint.

```java
stream.unordered();
```

Potentially useful with parallel processing where ordering isn't important.

### `parallel()`

Converts a stream into a parallel stream.

```java
numbers.stream()
       .parallel()
       .forEach(System.out::println);
```

### `sequential()`

Converts a stream to sequential processing.

```java
numbers.parallelStream()
       .sequential()
       .forEach(System.out::println);
```

## Terminal Operations

Terminal operations actually execute the stream pipeline.

Important terminal methods:

```text
forEach()
forEachOrdered()
toArray()
reduce()
collect()
toList()
min()
max()
count()
anyMatch()
allMatch()
noneMatch()
findFirst()
findAny()
```

### `forEach()`

Performs an action for every element.

```java
List<String> names =
    List.of("A", "B", "C");

names.stream()
     .forEach(System.out::println);
```

### `forEachOrdered()`

Preserves encounter order.

```java
names.parallelStream()
     .forEachOrdered(System.out::println);
```

Compare:

```java
parallelStream().forEach(...)
```

vs.

```java
parallelStream().forEachOrdered(...)
```

`forEach()` does **not guarantee order** in parallel execution.

### `toArray()`

Converts a stream into an array.

```java
Object[] array =
    Stream.of("A", "B", "C")
          .toArray();
```

Typed array:

```java
String[] array =
    Stream.of("A", "B", "C")
          .toArray(String[]::new);
```

### `toList()`

Java 16+.

```java
List<Integer> result =
    Stream.of(1, 2, 3)
          .toList();
```

Important distinction:

```java
stream.toList()
```

returns an **unmodifiable List**.

Whereas:

```java
stream.collect(Collectors.toList())
```

doesn't provide the same unmodifiable guarantee.

### `collect()`

One of the most powerful operations.

```java
List<String> result =
    names.stream()
         .collect(Collectors.toList());
```

It is commonly used with `Collectors`.

### `Collectors.toList()`

```java
List<Integer> result =
    numbers.stream()
           .collect(Collectors.toList());
```

### `Collectors.toSet()`

```java
Set<Integer> result =
    numbers.stream()
           .collect(Collectors.toSet());
```

### `Collectors.toMap()`

```java
Map<Integer, String> map =
    names.stream()
         .collect(Collectors.toMap(
             String::length,
             name -> name
         ));
```

#### Duplicate keys

This can fail:

```java
Collectors.toMap(
    String::length,
    name -> name
)
```

if multiple names have the same length.

Use a merge function:

```java
Collectors.toMap(
    String::length,
    name -> name,
    (a, b) -> a
)
```

### `groupingBy()`

Extremely common in interviews and real applications.

```java
Map<Integer, List<String>> result =
    names.stream()
         .collect(Collectors.groupingBy(
             String::length
         ));
```

Example:

```text
3 → [Bob, Tom]
5 → [Alice]
```

### `groupingBy()` with downstream collector

```java
Map<Integer, Long> result =
    names.stream()
         .collect(Collectors.groupingBy(
             String::length,
             Collectors.counting()
         ));
```

Result conceptually:

```text
3 → 2
5 → 1
```

### `partitioningBy()`

Splits data into two groups based on a predicate.

```java
Map<Boolean, List<Integer>> result =
    numbers.stream()
           .collect(Collectors.partitioningBy(
               n -> n % 2 == 0
           ));
```

Result:

```text
true  → [2, 4]
false → [1, 3, 5]
```

### `joining()`

Joins strings.

```java
String result =
    names.stream()
         .collect(Collectors.joining());
```

With delimiter:

```java
String result =
    names.stream()
         .collect(Collectors.joining(", "));
```

With prefix/suffix:

```java
String result =
    names.stream()
         .collect(Collectors.joining(
             ", ",
             "[",
             "]"
         ));
```

Result:

```text
[John, Alice, Bob]
```

### `count()`

Counts elements.

```java
long count =
    names.stream()
         .count();
```

With condition:

```java
long count =
    names.stream()
         .filter(n -> n.length() > 3)
         .count();
```

### `min()`

```java
Optional<Integer> min =
    numbers.stream()
           .min(Integer::compareTo);
```

Using comparator:

```java
Optional<String> shortest =
    names.stream()
         .min(Comparator.comparingInt(String::length));
```

### `max()`

```java
Optional<Integer> max =
    numbers.stream()
           .max(Integer::compareTo);
```

### `findFirst()`

Returns the first element.

```java
Optional<Integer> result =
    numbers.stream()
           .filter(n -> n > 3)
           .findFirst();
```

Use:

```java
result.orElse(0);
```

### `findAny()`

Returns any matching element.

```java
Optional<Integer> result =
    numbers.parallelStream()
           .filter(n -> n > 3)
           .findAny();
```

Especially useful with parallel streams when you don't care which matching element you receive.

### `anyMatch()`

Returns `true` if **at least one** element matches.

```java
boolean result =
    numbers.stream()
           .anyMatch(n -> n > 10);
```

### `allMatch()`

Returns `true` if **every** element matches.

```java
boolean result =
    numbers.stream()
           .allMatch(n -> n > 0);
```

### `noneMatch()`

Returns `true` if **no** element matches.

```java
boolean result =
    numbers.stream()
           .noneMatch(n -> n < 0);
```

These three methods can short-circuit.

### `reduce()`

Combines elements into a single result.

Example:

```java
int sum =
    Stream.of(1, 2, 3, 4)
          .reduce(0, (a, b) -> a + b);
```

Result:

```text
10
```

Equivalent:

```java
.reduce(0, Integer::sum);
```

### `reduce(BinaryOperator)`

Without an identity:

```java
Optional<Integer> result =
    Stream.of(1, 2, 3, 4)
          .reduce(Integer::sum);
```

Result:

```text
Optional[10]
```

Why `Optional`?

Because the stream might be empty.

### `reduce(identity, accumulator, combiner)`

Especially relevant for parallel processing:

```java
int result =
    Stream.of(1, 2, 3, 4)
          .parallel()
          .reduce(
              0,
              Integer::sum,
              Integer::sum
          );
```

Conceptually:

```text
identity
   ↓
accumulate partial results
   ↓
combine partial results
```

## Primitive Streams

Java provides:

```text
IntStream
LongStream
DoubleStream
```

These avoid unnecessary boxing in many numeric operations.

### `IntStream`

```java
IntStream.of(1, 2, 3, 4);
```

Or:

```java
IntStream.range(1, 5);
```

Produces:

```text
1 2 3 4
```

### `IntStream.rangeClosed()`

```java
IntStream.rangeClosed(1, 5);
```

Produces:

```text
1 2 3 4 5
```

Difference:

```java
range(1, 5)
```

means:

```text
1 ≤ x < 5
```

while:

```java
rangeClosed(1, 5)
```

means:

```text
1 ≤ x ≤ 5
```

### Numeric methods

`IntStream`, `LongStream`, and `DoubleStream` provide useful numeric operations.

#### `sum()`

```java
int sum =
    IntStream.of(1, 2, 3, 4)
             .sum();
```

#### `average()`

```java
OptionalDouble average =
    IntStream.of(1, 2, 3, 4)
             .average();
```

#### `min()`

```java
OptionalInt min =
    IntStream.of(4, 2, 8)
             .min();
```

#### `max()`

```java
OptionalInt max =
    IntStream.of(4, 2, 8)
             .max();
```

#### `count()`

```java
long count =
    IntStream.of(1, 2, 3)
             .count();
```

#### `summaryStatistics()`

```java
IntSummaryStatistics stats =
    IntStream.of(10, 20, 30)
             .summaryStatistics();
```

Then:

```java
stats.getCount();
stats.getSum();
stats.getMin();
stats.getMax();
stats.getAverage();
```

### `boxed()`

Converts a primitive stream into an object stream.

```java
List<Integer> numbers =
    IntStream.range(1, 5)
             .boxed()
             .toList();
```

Result:

```text
[1, 2, 3, 4]
```

### `mapToObj()`

Primitive → object.

```java
List<String> result =
    IntStream.range(1, 5)
             .mapToObj(n -> "Number: " + n)
             .toList();
```

### `map()` on IntStream

```java
IntStream.range(1, 5)
         .map(n -> n * 2)
         .forEach(System.out::println);
```

### `filter()` on IntStream

```java
IntStream.rangeClosed(1, 10)
         .filter(n -> n % 2 == 0)
         .forEach(System.out::println);
```

## `Collectors` — Important Methods

The `Collectors` class contains many commonly used collectors.

### Collection

```java
toList()
toSet()
toCollection()
```

### Map

```java
toMap()
toConcurrentMap()
```

### Grouping

```java
groupingBy()
groupingByConcurrent()
```

### Partitioning

```java
partitioningBy()
```

### Strings

```java
joining()
```

### Counting

```java
counting()
```

### Numeric

```java
summingInt()
summingLong()
summingDouble()

averagingInt()
averagingLong()
averagingDouble()
```

### Statistics

```java
summarizingInt()
summarizingLong()
summarizingDouble()
```

### Reduction

```java
reducing()
```

### Min/max

```java
minBy()
maxBy()
```

### Mapping

```java
mapping()
```

### Filtering

```java
filtering()
```

### Flat mapping

```java
flatMapping()
```

### Teeing

Java 12+:

```java
teeing()
```

## `Collectors.summingInt()`

```java
int total =
    employees.stream()
             .collect(Collectors.summingInt(
                 Employee::getSalary
             ));
```

## `Collectors.averagingInt()`

```java
double average =
    employees.stream()
             .collect(Collectors.averagingInt(
                 Employee::getSalary
             ));
```

## `Collectors.summarizingInt()`

```java
IntSummaryStatistics stats =
    employees.stream()
             .collect(Collectors.summarizingInt(
                 Employee::getSalary
             ));
```

## `Collectors.mapping()`

Useful as a downstream collector.

```java
Map<String, List<String>> result =
    employees.stream()
             .collect(Collectors.groupingBy(
                 Employee::getDepartment,
                 Collectors.mapping(
                     Employee::getName,
                     Collectors.toList()
                 )
             ));
```

## `Collectors.filtering()`

Java 9+.

```java
Map<String, List<Employee>> result =
    employees.stream()
             .collect(Collectors.groupingBy(
                 Employee::getDepartment,
                 Collectors.filtering(
                     e -> e.getSalary() > 50000,
                     Collectors.toList()
                 )
             ));
```

## `Collectors.flatMapping()`

Java 9+.

Useful when each element contains another collection.

```java
Map<String, Set<String>> result =
    employees.stream()
             .collect(Collectors.groupingBy(
                 Employee::getDepartment,
                 Collectors.flatMapping(
                     e -> e.getSkills().stream(),
                     Collectors.toSet()
                 )
             ));
```

## `Collectors.teeing()`

Java 12+.

Allows two collectors to operate on the same stream and combines their results.

For example, calculate min and max:

```java
var result =
    numbers.stream()
           .collect(Collectors.teeing(
               Collectors.minBy(Integer::compare),
               Collectors.maxBy(Integer::compare),
               (min, max) -> List.of(min, max)
           ));
```

## `Collectors.reducing()`

```java
int total =
    numbers.stream()
           .collect(Collectors.reducing(
               0,
               Integer::sum
           ));
```

Usually, direct `reduce()` is simpler when you don't need a collector.

## `Collectors.collectingAndThen()`

Performs another operation after collection.

```java
List<String> result =
    names.stream()
         .collect(Collectors.collectingAndThen(
             Collectors.toList(),
             list -> List.copyOf(list)
         ));
```

## `Stream.concat()`

Combines two streams.

```java
Stream<Integer> result =
    Stream.concat(
        Stream.of(1, 2, 3),
        Stream.of(4, 5, 6)
    );
```

Result:

```text
1 2 3 4 5 6
```

## `Stream.concat()` vs `flatMap()`

Two streams:

```java
Stream.concat(stream1, stream2);
```

Many streams:

```java
streams.flatMap(Function.identity());
```

## `Stream.ofNullable()`

Useful with potentially null objects:

```java
Stream.ofNullable(user)
      .map(User::getName)
      .forEach(System.out::println);
```

## `Stream.close()`

Streams can implement `AutoCloseable`.

For example, streams created from files/resources should be closed.

```java
try (Stream<String> lines =
         Files.lines(path)) {

    lines.forEach(System.out::println);
}
```

## `onClose()`

Registers a close handler.

```java
stream.onClose(() ->
    System.out.println("Stream closed")
);
```

## Stream methods at a glance

### Stream creation

| Method                | Purpose                      |
| --------------------- | ---------------------------- |
| `stream()`            | Collection → Stream          |
| `parallelStream()`    | Collection → parallel Stream |
| `Stream.of()`         | Create Stream                |
| `Stream.empty()`      | Empty Stream                 |
| `Stream.ofNullable()` | 0/1 element Stream           |
| `Stream.builder()`    | Build Stream                 |
| `Stream.iterate()`    | Generate sequence            |
| `Stream.generate()`   | Generate values              |
| `Arrays.stream()`     | Array → Stream               |
| `Stream.concat()`     | Combine streams              |

### Intermediate

| Method              | Purpose                    |
| ------------------- | -------------------------- |
| `filter()`          | Select elements            |
| `map()`             | Transform elements         |
| `mapToInt()`        | Object → IntStream         |
| `mapToLong()`       | Object → LongStream        |
| `mapToDouble()`     | Object → DoubleStream      |
| `flatMap()`         | Flatten streams            |
| `flatMapToInt()`    | Flatten → IntStream        |
| `flatMapToLong()`   | Flatten → LongStream       |
| `flatMapToDouble()` | Flatten → DoubleStream     |
| `distinct()`        | Remove duplicates          |
| `sorted()`          | Sort                       |
| `peek()`            | Inspect elements           |
| `limit()`           | Take first N               |
| `skip()`            | Skip first N               |
| `takeWhile()`       | Take while condition       |
| `dropWhile()`       | Drop while condition       |
| `unordered()`       | Remove ordering constraint |
| `parallel()`        | Parallel stream            |
| `sequential()`      | Sequential stream          |

### Terminal

| Method             | Purpose                    |
| ------------------ | -------------------------- |
| `forEach()`        | Process elements           |
| `forEachOrdered()` | Process in encounter order |
| `toArray()`        | Stream → array             |
| `toList()`         | Stream → List              |
| `collect()`        | Collect results            |
| `reduce()`         | Combine into one result    |
| `count()`          | Count                      |
| `min()`            | Minimum                    |
| `max()`            | Maximum                    |
| `findFirst()`      | First element              |
| `findAny()`        | Any element                |
| `anyMatch()`       | At least one matches       |
| `allMatch()`       | All match                  |
| `noneMatch()`      | None match                 |

### Primitive streams

| Method                | Purpose                   |
| --------------------- | ------------------------- |
| `sum()`               | Sum                       |
| `average()`           | Average                   |
| `min()`               | Minimum                   |
| `max()`               | Maximum                   |
| `count()`             | Count                     |
| `summaryStatistics()` | Complete statistics       |
| `boxed()`             | Primitive → object Stream |
| `mapToObj()`          | Primitive → objects       |
| `range()`             | Generate range            |
| `rangeClosed()`       | Generate inclusive range  |

## Very Important Interview Concepts

If you're preparing for **Java interviews**, don't just memorize the methods. Understand these concepts:

### `map()` vs `flatMap()`

```text
map:
[A, B] → [X, Y]

flatMap:
[[A, B], [C, D]] → [A, B, C, D]
```

### `filter()` vs `takeWhile()`

```java
filter(x -> condition)
```

checks **all elements**.

```java
takeWhile(x -> condition)
```

stops at the **first failure**.

### `findFirst()` vs `findAny()`

```text
findFirst → respects encounter order
findAny   → any matching element
```

`findAny()` can be advantageous with parallel streams.

### `reduce()` vs `collect()`

Use:

```java
reduce()
```

when you conceptually want **one combined value**.

Use:

```java
collect()
```

when you're accumulating into a **mutable result container**, such as a `List`, `Set`, or `Map`.

### `map()` vs `mapToInt()`

```java
.map(Employee::getSalary)
```

might produce:

```text
Stream<Integer>
```

while:

```java
.mapToInt(Employee::getSalary)
```

produces:

```text
IntStream
```

and gives convenient numeric operations such as:

```java
.sum()
.average()
.min()
.max()
```

## The Stream API mental model

A useful way to remember everything is:

```text
                 JAVA STREAM
                     │
       ┌─────────────┴─────────────┐
       │                           │
    CREATE                     PROCESS
       │                           │
 stream()                    INTERMEDIATE
 parallelStream()                  │
 Stream.of()                 ┌─────┴─────┐
 generate()                  │           │
 iterate()                filter       map
 Arrays.stream()          flatMap     sorted
                           distinct    limit
                           skip        peek
                               │
                               ▼
                           TERMINAL
                               │
                    ┌──────────┼──────────┐
                    │          │          │
                 collect    reduce     forEach
                    │
              ┌─────┼─────────────┐
              │     │             │
            toList  toSet       toMap
              │
          groupingBy
          partitioningBy
          joining
          counting
```

**One key rule:** a Stream is generally **single-use**.

```java
Stream<Integer> stream = numbers.stream();

stream.count();

// ❌ Cannot reuse the same stream
stream.forEach(System.out::println);
```

Create a new stream instead:

```java
numbers.stream().count();
numbers.stream().forEach(System.out::println);
```

If you want, I can next give you a **Java Streams API cheat sheet with 100+ examples**, including the most common **interview questions (map vs flatMap, groupingBy, reduce, collectors, parallel streams, and real-world Employee examples)**.
