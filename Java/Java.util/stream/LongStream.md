Absolutely. This file is the JDK source for **`java.util.stream.LongStream`**. I’ll explain it in the same style as `Stream` and `IntStream`, focusing on **what each method does, why it exists, and when to use it**.

The source itself describes `LongStream` as the primitive `long` specialization of `Stream`, supporting sequential and parallel aggregate operations. 

# 1. What is `LongStream`?

```java
public interface LongStream extends BaseStream<Long, LongStream>
```

`LongStream` is a stream specifically designed for primitive `long` values.

Compare:

```java
Stream<Long>
```

with:

```java
LongStream
```

The first contains **objects** of type `Long`:

```text
Long → Long → Long → Long
```

The second contains primitive `long` values:

```text
long → long → long → long
```

This distinction matters because `LongStream` avoids unnecessary **boxing/unboxing**.

For example:

```java
Stream<Long> stream = Stream.of(10L, 20L, 30L);

LongStream longStream = LongStream.of(10L, 20L, 30L);
```

With `LongStream`, operations such as:

```java
sum()
average()
min()
max()
summaryStatistics()
```

are directly available for primitive `long` values.

The source example demonstrates exactly this pattern: an object stream is converted using `mapToLong()` and then aggregated using `sum()`. 

---

# 2. The LongStream pipeline

Think of a `LongStream` as:

```text
Source
  ↓
Intermediate operations
  ↓
Intermediate operations
  ↓
Terminal operation
```

For example:

```java
long result =
    LongStream.rangeClosed(1, 100)
              .filter(x -> x % 2 == 0)
              .map(x -> x * x)
              .sum();
```

Conceptually:

```text
1 2 3 4 5 ... 100
        ↓
filter even
        ↓
2 4 6 8 ... 100
        ↓
square
        ↓
4 16 36 64 ... 10000
        ↓
sum
        ↓
171700
```

The important concept is **lazy evaluation**.

Calling:

```java
.filter(...)
.map(...)
```

doesn't immediately process all the elements.

Processing generally happens when a terminal operation such as:

```java
sum()
count()
forEach()
```

is invoked.

---

# 3. `filter()`

```java
LongStream filter(LongPredicate predicate);
```

Returns only elements satisfying a condition.

Example:

```java
LongStream.of(10, 15, 20, 25)
          .filter(x -> x > 15)
          .forEach(System.out::println);
```

Output:

```text
20
25
```

Think:

```text
10 → false → remove
15 → false → remove
20 → true  → keep
25 → true  → keep
```

### Type of operation

**Intermediate**

It creates another `LongStream`.

The JDK source specifies the predicate as non-interfering and stateless. 

---

# 4. `map()`

```java
LongStream map(LongUnaryOperator mapper);
```

Transforms each `long` into another `long`.

Example:

```java
LongStream.of(1, 2, 3, 4)
          .map(x -> x * 10)
          .forEach(System.out::println);
```

Result:

```text
10
20
30
40
```

Conceptually:

```text
1 → 10
2 → 20
3 → 30
4 → 40
```

### Important

`map()` is:

```text
long → long
```

It is **one-to-one**.

The source identifies this as an intermediate operation. 

---

# 5. `mapToObj()`

```java
<U> Stream<U> mapToObj(LongFunction<? extends U> mapper);
```

Converts each primitive `long` into an object.

Example:

```java
LongStream.of(10, 20, 30)
          .mapToObj(x -> "Value = " + x)
          .forEach(System.out::println);
```

Output:

```text
Value = 10
Value = 20
Value = 30
```

So:

```text
LongStream
    ↓
mapToObj()
    ↓
Stream<U>
```

For example:

```java
LongStream → Stream<String>
```

This is the opposite direction from the primitive-specialized stream back to an object stream. 

---

# 6. `mapToInt()`

```java
IntStream mapToInt(LongToIntFunction mapper);
```

Converts:

```text
long → int
```

Example:

```java
LongStream.of(100L, 200L, 300L)
          .mapToInt(x -> (int) (x / 10))
          .forEach(System.out::println);
```

Result:

```text
10
20
30
```

Return type:

```java
IntStream
```

The source explicitly defines this as an intermediate operation. 

---

# 7. `mapToDouble()`

```java
DoubleStream mapToDouble(LongToDoubleFunction mapper);
```

Converts:

```text
long → double
```

Example:

```java
LongStream.of(10, 20, 30)
          .mapToDouble(x -> x / 2.0)
          .forEach(System.out::println);
```

Output:

```text
5.0
10.0
15.0
```

Return type:

```java
DoubleStream
```



---

# 8. `flatMap()`

```java
LongStream flatMap(
    LongFunction<? extends LongStream> mapper
);
```

This is one of the most important methods to understand.

`map()`:

```text
one long → one long
```

`flatMap()`:

```text
one long → zero or more longs
```

For example:

```java
LongStream.of(1, 2, 3)
          .flatMap(x -> LongStream.of(x, x * 10))
          .forEach(System.out::println);
```

Result:

```text
1
10
2
20
3
30
```

Without flattening, conceptually we'd have:

```text
[1, 10]
[2, 20]
[3, 30]
```

`flatMap()` flattens them:

```text
1, 10, 2, 20, 3, 30
```

The JDK also states that each mapped stream is closed after its contents have been incorporated, and a `null` mapped stream is treated as an empty stream. 

---

# 9. `mapMulti()`

```java
LongStream mapMulti(LongMapMultiConsumer mapper);
```

Introduced in **Java 16**.

It allows one input `long` to produce **zero or more output values**.

Example:

```java
LongStream.of(1, 2, 3)
          .mapMulti((x, consumer) -> {
              consumer.accept(x);
              consumer.accept(x * 10);
          })
          .forEach(System.out::println);
```

Result:

```text
1
10
2
20
3
30
```

Think:

```text
input
  ↓
mapper
  ↓
consumer.accept(...)
consumer.accept(...)
consumer.accept(...)
```

Unlike `map()`, which returns one value, `mapMulti()` can push multiple values into the downstream stream.

The source says its default implementation effectively uses `flatMap()` with an internal buffer. 

### `mapMulti()` vs `flatMap()`

Use `flatMap()` when you naturally have a `LongStream` to return:

```java
.flatMap(x -> LongStream.of(x, x * 10))
```

Use `mapMulti()` when you want to directly emit values:

```java
.mapMulti((x, consumer) -> {
    consumer.accept(x);
    consumer.accept(x * 10);
})
```

---

# 10. `distinct()`

```java
LongStream distinct();
```

Removes duplicate values.

Example:

```java
LongStream.of(10, 20, 10, 30, 20)
          .distinct()
          .forEach(System.out::println);
```

Result:

```text
10
20
30
```

This is a:

**stateful intermediate operation**

because the stream needs to remember previously encountered values. 

---

# 11. `sorted()`

```java
LongStream sorted();
```

Sorts the stream in ascending numerical order.

Example:

```java
LongStream.of(50, 10, 40, 20, 30)
          .sorted()
          .forEach(System.out::println);
```

Result:

```text
10
20
30
40
50
```

It is also a **stateful intermediate operation**, because sorting generally requires collecting enough elements before producing the final sorted sequence. 

---

# 12. `peek()`

```java
LongStream peek(LongConsumer action);
```

Allows you to perform an action as elements pass through the stream.

Most commonly:

**debugging.**

Example:

```java
LongStream.of(1, 2, 3, 4)
          .filter(x -> x > 2)
          .peek(x -> System.out.println("After filter: " + x))
          .map(x -> x * 10)
          .peek(x -> System.out.println("After map: " + x))
          .sum();
```

You can visualize the pipeline:

```text
1
2
3 → filter → peek → map → peek
4 → filter → peek → map → peek
```

The JDK specifically describes `peek()` as mainly supporting debugging. 

### Important warning

Don't use `peek()` as your primary way of performing business logic.

For example, avoid:

```java
stream.peek(x -> database.save(x));
```

`peek()` is an intermediate operation and may not execute if the pipeline is optimized or short-circuited.

The source specifically notes that `peek()` may not be invoked for elements that the implementation does not need to produce. 

---

# 13. `limit()`

```java
LongStream limit(long maxSize);
```

Keeps at most the first `maxSize` elements.

Example:

```java
LongStream.range(1, 100)
          .limit(5)
          .forEach(System.out::println);
```

Result:

```text
1
2
3
4
5
```

It is:

* intermediate
* stateful
* short-circuiting

Negative values cause:

```text
IllegalArgumentException
```

The JDK also notes that `limit()` can be expensive for **ordered parallel streams**, because it must find the first `n` elements in encounter order. 

---

# 14. `skip()`

```java
LongStream skip(long n);
```

Skips the first `n` elements.

Example:

```java
LongStream.range(1, 10)
          .skip(3)
          .forEach(System.out::println);
```

Result:

```text
4
5
6
7
8
9
```

Think:

```text
1 2 3 | 4 5 6 7 8 9
      ↑
    skipped
```

Negative `n` throws `IllegalArgumentException`.

Like `limit()`, `skip()` can be expensive for ordered parallel streams because it has to identify the first `n` elements. 

---

# 15. `takeWhile()`

```java
LongStream takeWhile(LongPredicate predicate);
```

Introduced in Java 9.

This is different from `filter()`.

Consider:

```java
LongStream.of(2, 4, 6, 7, 8, 10)
          .takeWhile(x -> x % 2 == 0)
          .forEach(System.out::println);
```

Result:

```text
2
4
6
```

Why not `8` and `10`?

Because `7` failed the predicate.

Think:

```text
2 ✓
4 ✓
6 ✓
7 ✗  ← STOP
8
10
```

### `filter()` would behave differently

```java
.filter(x -> x % 2 == 0)
```

would return:

```text
2
4
6
8
10
```

So:

```text
filter()
    → check every element

takeWhile()
    → take the matching prefix, then stop
```

The source specifies this prefix behavior for ordered streams. 

---

# 16. `dropWhile()`

```java
LongStream dropWhile(LongPredicate predicate);
```

The opposite idea of `takeWhile()`.

Example:

```java
LongStream.of(2, 4, 6, 7, 8, 10)
          .dropWhile(x -> x % 2 == 0)
          .forEach(System.out::println);
```

Result:

```text
7
8
10
```

It drops the matching prefix:

```text
2 ✓ → drop
4 ✓ → drop
6 ✓ → drop
7 ✗ → stop dropping
8   → keep
10  → keep
```

Important:

`dropWhile()` does **not** mean:

> remove all even numbers.

It means:

> keep dropping while the predicate remains true at the beginning.

The source describes this as a stateful intermediate operation introduced in Java 9. 

---

# 17. `forEach()`

```java
void forEach(LongConsumer action);
```

Performs an action for every element.

Example:

```java
LongStream.of(10, 20, 30)
          .forEach(System.out::println);
```

Output:

```text
10
20
30
```

It is a:

**terminal operation**

### Important with parallel streams

With:

```java
.parallel()
.forEach(...)
```

you cannot rely on encounter order.

The source explicitly says that parallel `forEach()` does not guarantee encounter order. 

---

# 18. `forEachOrdered()`

```java
void forEachOrdered(LongConsumer action);
```

Processes elements in encounter order when the stream has a defined encounter order.

Example:

```java
LongStream.of(1, 2, 3, 4)
          .parallel()
          .forEachOrdered(System.out::println);
```

The output respects:

```text
1
2
3
4
```

### Difference

```java
forEach()
```

→ ordering not guaranteed for parallel streams.

```java
forEachOrdered()
```

→ preserves encounter order when defined.

The source explicitly makes this distinction. 

---

# 19. `toArray()`

```java
long[] toArray();
```

Collects the stream elements into a primitive `long[]`.

Example:

```java
long[] values =
    LongStream.of(10, 20, 30)
              .toArray();
```

Result:

```java
long[] {10, 20, 30}
```

Notice the difference from:

```java
Stream<Long>.toArray()
```

`LongStream.toArray()` returns:

```java
long[]
```

not:

```java
Long[]
```

It is a terminal operation. 

---

# 20. `reduce(identity, op)`

```java
long reduce(long identity, LongBinaryOperator op);
```

Performs a reduction.

For example:

```java
long sum =
    LongStream.of(10, 20, 30)
              .reduce(0, Long::sum);
```

Result:

```text
60
```

Conceptually:

```java
long result = 0;

result = result + 10;
result = result + 20;
result = result + 30;
```

Final:

```text
60
```

The JDK describes this as equivalent to a running accumulation, while allowing parallel execution. 

### Why is `identity` important?

For addition:

```java
0
```

is the identity:

```text
0 + x = x
```

For multiplication:

```java
1
```

is the identity:

```text
1 * x = x
```

Example:

```java
long result =
    LongStream.of(2, 3, 4)
              .reduce(1, (a, b) -> a * b);
```

Result:

```text
24
```

---

# 21. `reduce(op)`

```java
OptionalLong reduce(LongBinaryOperator op);
```

This version has **no identity value**.

Example:

```java
OptionalLong result =
    LongStream.of(10, 20, 30)
              .reduce(Long::sum);
```

Result:

```text
OptionalLong[60]
```

Why `OptionalLong`?

Because the stream could be empty.

```java
OptionalLong result =
    LongStream.empty()
              .reduce(Long::sum);
```

Result:

```text
OptionalLong.empty()
```

This avoids pretending that an empty stream has a valid numeric result.

The source explicitly specifies `OptionalLong` for this reason. 

---

# 22. `collect()`

```java
<R> R collect(
    Supplier<R> supplier,
    ObjLongConsumer<R> accumulator,
    BiConsumer<R, R> combiner
);
```

Used for **mutable reduction**.

This is useful when your result is some mutable container.

Conceptually:

```text
Supplier
   ↓
create result container

Accumulator
   ↓
add each long to container

Combiner
   ↓
merge partial containers
```

For example, collecting longs into a `List<Long>`:

```java
List<Long> result =
    LongStream.of(10, 20, 30)
              .boxed()
              .collect(Collectors.toList());
```

For primitive-specialized `collect()`, the accumulator receives a primitive `long`.

The source emphasizes that the supplier may be invoked multiple times in parallel execution, so it must produce a fresh container each time. 

---

# 23. `sum()`

```java
long sum();
```

Returns the sum of all elements.

Example:

```java
long sum =
    LongStream.of(10, 20, 30)
              .sum();
```

Result:

```text
60
```

The JDK describes it as equivalent to:

```java
reduce(0, Long::sum)
```



This is generally much cleaner than writing:

```java
.reduce(0, (a, b) -> a + b)
```

---

# 24. `min()`

```java
OptionalLong min();
```

Finds the smallest element.

```java
OptionalLong result =
    LongStream.of(50, 10, 30)
              .min();
```

Result:

```text
OptionalLong[10]
```

Empty stream:

```java
LongStream.empty().min()
```

returns:

```text
OptionalLong.empty()
```

The source describes `min()` as a special case of reduction. 

---

# 25. `max()`

```java
OptionalLong max();
```

Finds the largest element.

```java
OptionalLong result =
    LongStream.of(50, 10, 30)
              .max();
```

Result:

```text
OptionalLong[50]
```

Empty stream:

```text
OptionalLong.empty()
```



---

# 26. `count()`

```java
long count();
```

Counts the number of elements.

```java
long count =
    LongStream.of(10, 20, 30, 40)
              .count();
```

Result:

```text
4
```

It is a terminal operation.

### Interesting JDK detail

The implementation may sometimes determine the count directly from the source without traversing the stream.

For example:

```java
LongStream.of(1, 2, 3, 4)
          .peek(System.out::println)
          .count();
```

The implementation can know there are four elements without executing `peek()`.

So you should **not depend on `peek()` side effects**. 

---

# 27. `average()`

```java
OptionalDouble average();
```

Calculates the arithmetic mean.

Example:

```java
OptionalDouble avg =
    LongStream.of(10, 20, 30)
              .average();
```

Result:

```text
OptionalDouble[20.0]
```

Why `OptionalDouble`?

Because an empty stream has no average.

```java
LongStream.empty().average()
```

→

```text
OptionalDouble.empty()
```



Notice that the result is **double**, not `long`.

---

# 28. `summaryStatistics()`

```java
LongSummaryStatistics summaryStatistics();
```

Provides multiple statistics at once.

Example:

```java
LongSummaryStatistics stats =
    LongStream.of(10, 20, 30, 40)
              .summaryStatistics();
```

You can then obtain:

```java
stats.getCount();
stats.getSum();
stats.getMin();
stats.getMax();
stats.getAverage();
```

Conceptually:

```text
count   = 4
sum     = 100
min     = 10
max     = 40
average = 25.0
```

This is very useful when you need several statistics from the same stream.

The source identifies it as a terminal reduction operation. 

---

# 29. `anyMatch()`

```java
boolean anyMatch(LongPredicate predicate);
```

Answers:

> Does **at least one** element satisfy the condition?

Example:

```java
boolean result =
    LongStream.of(10, 20, 30)
              .anyMatch(x -> x > 25);
```

Result:

```text
true
```

Because:

```text
10 → false
20 → false
30 → true
```

Once `true` is found, processing can stop.

Therefore this is a:

**short-circuiting terminal operation**

The source describes this using existential logic:

```text
∃ x : P(x)
```



---

# 30. `allMatch()`

```java
boolean allMatch(LongPredicate predicate);
```

Answers:

> Do **all** elements satisfy the condition?

Example:

```java
boolean result =
    LongStream.of(10, 20, 30)
              .allMatch(x -> x % 10 == 0);
```

Result:

```text
true
```

But:

```java
LongStream.of(10, 20, 31)
```

returns:

```text
false
```

because `31` fails.

It can stop as soon as one element fails.

### Empty stream

Interesting:

```java
LongStream.empty().allMatch(...)
```

returns:

```text
true
```

The JDK calls this **vacuous truth**. 

---

# 31. `noneMatch()`

```java
boolean noneMatch(LongPredicate predicate);
```

Answers:

> Does **no** element satisfy the condition?

Example:

```java
boolean result =
    LongStream.of(10, 20, 30)
              .noneMatch(x -> x > 100);
```

Result:

```text
true
```

Because no element is greater than 100.

Again, empty stream returns:

```text
true
```

The logical idea is:

```text
∀ x : NOT P(x)
```



---

# 32. `findFirst()`

```java
OptionalLong findFirst();
```

Returns the first element.

Example:

```java
OptionalLong result =
    LongStream.of(10, 20, 30)
              .findFirst();
```

Result:

```text
OptionalLong[10]
```

Empty stream:

```text
OptionalLong.empty()
```

It is short-circuiting.

The source notes that if there is no encounter order, any element may be returned. 

---

# 33. `findAny()`

```java
OptionalLong findAny();
```

Returns **some** element.

```java
OptionalLong result =
    LongStream.of(10, 20, 30)
              .findAny();
```

It might return:

```text
10
```

or potentially another element, particularly with parallel execution.

Why?

Because `findAny()` is designed to allow greater optimization in parallel pipelines.

The JDK explicitly describes its result as nondeterministic. 

### Difference

```java
findFirst()
```

→ first element

```java
findAny()
```

→ any available element

If you don't care which element you get, `findAny()` can be preferable, particularly in parallel pipelines.

---

# 34. `asDoubleStream()`

```java
DoubleStream asDoubleStream();
```

Converts:

```text
LongStream
    ↓
DoubleStream
```

Example:

```java
LongStream.of(10L, 20L, 30L)
          .asDoubleStream()
          .forEach(System.out::println);
```

Result:

```text
10.0
20.0
30.0
```

It is an intermediate operation. 

Notice there is **no `asIntStream()`** because converting arbitrary `long` values to `int` can lose information. Instead, you explicitly use:

```java
mapToInt(...)
```

when you choose how the conversion should happen.

---

# 35. `boxed()`

```java
Stream<Long> boxed();
```

Converts:

```text
long
```

into:

```text
Long
```

Example:

```java
Stream<Long> stream =
    LongStream.of(10, 20, 30)
              .boxed();
```

Conceptually:

```text
LongStream
   ↓
boxed()
   ↓
Stream<Long>
```

This is useful when you need APIs designed for object streams.

The source describes `boxed()` as an intermediate operation that boxes each primitive value into `Long`. 

---

# 36. `sequential()`

```java
LongStream sequential();
```

Makes the stream sequential.

Example:

```java
LongStream stream =
    LongStream.range(1, 100)
              .parallel()
              .sequential();
```

After this:

```java
stream.isParallel()
```

returns:

```text
false
```

This method comes from `BaseStream`, but `LongStream` overrides it with a covariant return type:

```java
LongStream sequential();
```

instead of:

```java
BaseStream<Long, LongStream> sequential();
```

---

# 37. `parallel()`

```java
LongStream parallel();
```

Makes the stream parallel.

Example:

```java
LongStream stream =
    LongStream.range(1, 100)
              .parallel();
```

Then:

```java
stream.isParallel()
```

returns:

```text
true
```

Again, this is inherited from `BaseStream` and specialized to return `LongStream`. 

---

# 38. `iterator()`

```java
PrimitiveIterator.OfLong iterator();
```

Provides an iterator over primitive `long` values.

Example:

```java
PrimitiveIterator.OfLong iterator =
    LongStream.of(10, 20, 30)
              .iterator();

while (iterator.hasNext()) {
    long value = iterator.nextLong();
    System.out.println(value);
}
```

Notice:

```java
nextLong()
```

rather than:

```java
next()
```

This is another place where Java avoids boxing.



---

# 39. `spliterator()`

```java
Spliterator.OfLong spliterator();
```

Returns a primitive-specialized `Spliterator`.

This is useful for lower-level stream processing and parallel traversal.

```text
LongStream
     ↓
Spliterator.OfLong
```

It comes from `BaseStream`, but `LongStream` specializes the return type. 

---

# 40. Static factory methods

Now we get to an important group.

These methods **create LongStreams** rather than transforming an existing stream.

---

## `builder()`

```java
static LongStream.Builder builder();
```

Creates a mutable builder.

Example:

```java
LongStream.Builder builder = LongStream.builder();

builder.add(10);
builder.add(20);
builder.add(30);

LongStream stream = builder.build();
```

Result:

```text
10, 20, 30
```

The builder preserves the order in which values were added. 

---

# 41. `empty()`

```java
static LongStream empty();
```

Creates an empty sequential stream.

```java
LongStream stream = LongStream.empty();
```

It contains:

```text
nothing
```

Useful when a method needs to return a `LongStream` but has no values.



---

# 42. `of(long)`

```java
static LongStream of(long t);
```

Creates a stream containing exactly one value.

```java
LongStream stream = LongStream.of(100L);
```

Conceptually:

```text
100
```



---

# 43. `of(long...)`

```java
static LongStream of(long... values);
```

Creates a stream from multiple primitive longs.

```java
LongStream stream =
    LongStream.of(10, 20, 30, 40);
```

Result:

```text
10 → 20 → 30 → 40
```

The source implementation delegates to `Arrays.stream(values)`. 

---

# 44. `iterate(seed, f)`

```java
static LongStream iterate(
    long seed,
    LongUnaryOperator f
);
```

Creates an **infinite** sequential stream.

Example:

```java
LongStream.iterate(
    1,
    x -> x * 2
)
.limit(5)
.forEach(System.out::println);
```

Output:

```text
1
2
4
8
16
```

Conceptually:

```text
seed = 1

1
 ↓ f
2
 ↓ f
4
 ↓ f
8
 ↓ f
16
...
```

The stream is infinite, so you generally need something like:

```java
limit()
```

to make it finite.

The source explicitly defines the sequence as:

```text
seed
f(seed)
f(f(seed))
...
```



---

# 45. `iterate(seed, hasNext, next)`

```java
static LongStream iterate(
    long seed,
    LongPredicate hasNext,
    LongUnaryOperator next
);
```

Introduced in Java 9.

This version can terminate naturally.

Example:

```java
LongStream.iterate(
    1,
    x -> x <= 10,
    x -> x + 1
)
.forEach(System.out::println);
```

Output:

```text
1
2
3
4
5
6
7
8
9
10
```

This corresponds conceptually to:

```java
for (
    long x = 1;
    x <= 10;
    x = x + 1
) {
    ...
}
```

The JDK source explicitly shows this for-loop equivalence. 

### Important difference

```java
iterate(seed, f)
```

→ potentially infinite

```java
iterate(seed, hasNext, next)
```

→ terminates when `hasNext` becomes false.

---

# 46. `generate()`

```java
static LongStream generate(LongSupplier s);
```

Creates an **infinite unordered stream**.

Example:

```java
LongStream.generate(() -> 100L)
          .limit(5)
          .forEach(System.out::println);
```

Output:

```text
100
100
100
100
100
```

You can also generate random values:

```java
LongStream.generate(() -> RandomGenerator.getDefault().nextLong())
          .limit(5)
          .forEach(System.out::println);
```

The source describes this as an infinite sequential unordered stream. 

Again, because it is infinite:

```java
limit()
```

is often necessary.

---

# 47. `range()`

```java
static LongStream range(
    long startInclusive,
    long endExclusive
);
```

Creates a sequence with:

* start included
* end excluded
* increment = 1

Example:

```java
LongStream.range(1, 5)
          .forEach(System.out::println);
```

Output:

```text
1
2
3
4
```

Not:

```text
5
```

Think:

```text
[start, end)
```

This is equivalent to:

```java
for (long i = 1; i < 5; i++) {
    ...
}
```

The source explicitly documents this equivalence. 

---

# 48. `rangeClosed()`

```java
static LongStream rangeClosed(
    long startInclusive,
    long endInclusive
);
```

Same idea, except the end is included.

```java
LongStream.rangeClosed(1, 5)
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

Equivalent to:

```java
for (long i = 1; i <= 5; i++) {
    ...
}
```

The source explicitly contrasts the inclusive end with `range()`. 

### Remember

```java
range(1, 5)
```

→

```text
1 2 3 4
```

```java
rangeClosed(1, 5)
```

→

```text
1 2 3 4 5
```

---

# 49. `concat()`

```java
static LongStream concat(
    LongStream a,
    LongStream b
);
```

Concatenates two streams.

Example:

```java
LongStream first = LongStream.of(1, 2, 3);
LongStream second = LongStream.of(4, 5, 6);

LongStream.concat(first, second)
          .forEach(System.out::println);
```

Result:

```text
1
2
3
4
5
6
```

Conceptually:

```text
Stream A
1 2 3
   +
Stream B
4 5 6
   ↓
1 2 3 4 5 6
```

The source says the resulting stream is ordered if both input streams are ordered, and parallel if either input stream is parallel. Closing the concatenated stream also closes both input streams. 

---

# 50. `LongStream.Builder`

Nested interface:

```java
public interface Builder extends LongConsumer
```

It has three important methods.

### `accept()`

```java
void accept(long t);
```

Adds a value:

```java
builder.accept(10);
```

### `add()`

```java
Builder add(long t);
```

Adds a value and returns the same builder.

This allows chaining:

```java
builder
    .add(10)
    .add(20)
    .add(30);
```

The default implementation is effectively:

```java
accept(t);
return this;
```



### `build()`

```java
LongStream build();
```

Converts the builder into a stream.

```java
LongStream stream =
    LongStream.builder()
              .add(10)
              .add(20)
              .add(30)
              .build();
```

After `build()` the builder enters the built state and cannot be used to add more values. 

---

# 51. `LongMapMultiConsumer`

Nested functional interface:

```java
@FunctionalInterface
interface LongMapMultiConsumer {
    void accept(long value, LongConsumer lc);
}
```

It is used by:

```java
mapMulti()
```

Example:

```java
LongStream.of(1, 2, 3)
    .mapMulti((value, consumer) -> {
        consumer.accept(value);
        consumer.accept(value * 10);
    });
```

Here:

```text
value
  ↓
LongConsumer
  ↓
zero or more output longs
```

The source describes it specifically as a functional interface for replacing one `long` with zero or more `long` values. 

---

# 52. Most important `LongStream` transformations

Here's the mental map I'd recommend memorizing:

| Method          | Input  | Output      | Purpose              |
| --------------- | ------ | ----------- | -------------------- |
| `filter()`      | `long` | `long`      | Keep/remove          |
| `map()`         | `long` | `long`      | Transform 1 → 1      |
| `mapToObj()`    | `long` | object      | long → object        |
| `mapToInt()`    | `long` | `int`       | long → int           |
| `mapToDouble()` | `long` | `double`    | long → double        |
| `flatMap()`     | `long` | many `long` | 1 → 0..many          |
| `mapMulti()`    | `long` | many `long` | emit 0..many         |
| `distinct()`    | `long` | `long`      | Remove duplicates    |
| `sorted()`      | `long` | `long`      | Sort                 |
| `peek()`        | `long` | `long`      | Debug/observe        |
| `limit()`       | `long` | `long`      | Take first N         |
| `skip()`        | `long` | `long`      | Skip first N         |
| `takeWhile()`   | `long` | `long`      | Take matching prefix |
| `dropWhile()`   | `long` | `long`      | Drop matching prefix |
| `boxed()`       | `long` | `Long`      | Primitive → object   |

---

# 53. Most important terminal operations

| Method                | Return type             | Meaning                    |
| --------------------- | ----------------------- | -------------------------- |
| `forEach()`           | `void`                  | Process every element      |
| `forEachOrdered()`    | `void`                  | Process in encounter order |
| `toArray()`           | `long[]`                | Collect into array         |
| `reduce()`            | `long` / `OptionalLong` | General reduction          |
| `collect()`           | `R`                     | Mutable reduction          |
| `sum()`               | `long`                  | Total                      |
| `min()`               | `OptionalLong`          | Minimum                    |
| `max()`               | `OptionalLong`          | Maximum                    |
| `count()`             | `long`                  | Number of elements         |
| `average()`           | `OptionalDouble`        | Arithmetic mean            |
| `summaryStatistics()` | `LongSummaryStatistics` | Count/sum/min/max/average  |
| `anyMatch()`          | `boolean`               | At least one?              |
| `allMatch()`          | `boolean`               | All?                       |
| `noneMatch()`         | `boolean`               | None?                      |
| `findFirst()`         | `OptionalLong`          | First element              |
| `findAny()`           | `OptionalLong`          | Any element                |

---

# 54. `LongStream` vs `Stream<Long>`

This is one of the most important things to understand.

### Object stream

```java
Stream<Long>
```

contains:

```text
Long
Long
Long
```

### Primitive stream

```java
LongStream
```

contains:

```text
long
long
long
```

Why does Java have both?

Because primitive values shouldn't need to be wrapped into objects for every stream operation.

For example:

```java
Stream<Long> stream = ...
```

may involve:

```text
long
 ↓ boxing
Long
 ↓
stream
 ↓ unboxing
long
```

Whereas:

```java
LongStream
```

works directly with:

```text
long
```

---

# 55. Moving between Stream types

This is worth memorizing:

```text
Stream<T>
   │
   ├── mapToInt() ─────→ IntStream
   │
   ├── mapToLong() ────→ LongStream
   │
   └── mapToDouble() ──→ DoubleStream
```

From `LongStream`:

```text
LongStream
   │
   ├── mapToObj() ─────→ Stream<T>
   │
   ├── mapToInt() ─────→ IntStream
   │
   ├── mapToDouble() ──→ DoubleStream
   │
   └── boxed() ────────→ Stream<Long>
```

And:

```java
LongStream
    .boxed()
```

is essentially the primitive-to-object bridge.

---

# 56. A realistic example

Suppose we have transaction amounts:

```java
long[] transactions = {
    100, 250, 50, 900, 1200, 300
};
```

We want:

> Find the total of transactions greater than 200, double them, and sum them.

We can write:

```java
long result =
    LongStream.of(transactions)
              .filter(amount -> amount > 200)
              .map(amount -> amount * 2)
              .sum();
```

Pipeline:

```text
100 ── filter ── X
250 ── filter ── 250 ── map ── 500
50  ── filter ── X
900 ── filter ── 900 ── map ── 1800
1200 ─ filter ── 1200 ─ map ── 2400
300 ── filter ── 300 ── map ── 600

                         ↓
                       sum()

                         ↓

                       5300
```

This is exactly where `LongStream` shines: **numeric pipelines without needing `Long` objects**.

---

# 57. A particularly useful example: `rangeClosed()`

Suppose you need the sum of 1 through 1,000,000:

```java
long sum =
    LongStream.rangeClosed(1, 1_000_000)
              .sum();
```

Or only even numbers:

```java
long sum =
    LongStream.rangeClosed(1, 1_000_000)
              .filter(x -> x % 2 == 0)
              .sum();
```

Or squares of even numbers:

```java
long sum =
    LongStream.rangeClosed(1, 100)
              .filter(x -> x % 2 == 0)
              .map(x -> x * x)
              .sum();
```

This is a very common `LongStream` pattern.

---

# 58. Short-circuiting operations

These methods can stop processing early:

```text
limit()
takeWhile()

anyMatch()
allMatch()
noneMatch()
findFirst()
findAny()
```

For example:

```java
boolean found =
    LongStream.range(1, 1_000_000_000)
              .anyMatch(x -> x == 100);
```

The stream doesn't need to examine all one billion values.

Once:

```text
100
```

is found:

```text
anyMatch() → true
```

and processing can terminate.

This is why understanding **short-circuiting** is important when learning Streams.

---

# 59. Stateful vs stateless operations

Another useful classification:

### Stateless

Each element can generally be processed independently:

```text
filter()
map()
mapToObj()
mapToInt()
mapToDouble()
flatMap()
mapMulti()
peek()
```

### Stateful

The operation needs information about other elements:

```text
distinct()
sorted()
limit()
skip()
takeWhile()
dropWhile()
```

For example:

```java
distinct()
```

must remember what it has already seen.

```java
sorted()
```

needs to know the elements in order to sort them.

---

# 60. The big picture

You can think of the entire `LongStream` API like this:

```text
                 LONGSTREAM
                     │
       ┌─────────────┴─────────────┐
       │                           │
   CREATE                       PROCESS
       │                           │
       │                    ┌──────┴──────┐
       │                    │             │
 range()                  transform     filter
 rangeClosed()            map           distinct
 of()                     flatMap       sorted
 iterate()                mapMulti      limit
 generate()                              skip
 empty()
 concat()
       │
       └──────────────┬────────────────┘
                      ↓
                  TERMINATE
                      │
       ┌──────────────┼───────────────┐
       ↓              ↓               ↓
     numeric       searching       collecting
       │              │               │
     sum()        anyMatch()       toArray()
     min()        allMatch()       collect()
     max()        noneMatch()
     average()    findFirst()
     count()      findAny()
     statistics()
```

## The most important things to remember

If you're learning `LongStream`, I'd prioritize these:

1. **`LongStream` is the primitive `long` specialization of `Stream`.**
2. `map()` means **one `long` → one `long`**.
3. `flatMap()` / `mapMulti()` mean **one `long` → zero or more `long`s**.
4. `filter()` removes values that don't satisfy a predicate.
5. `distinct()` removes duplicates.
6. `sorted()` sorts ascending.
7. `limit()` takes the first N.
8. `skip()` skips the first N.
9. `takeWhile()` takes the matching **prefix**.
10. `dropWhile()` drops the matching **prefix**.
11. `sum()`, `min()`, `max()`, `average()`, `summaryStatistics()` are specialized numeric operations.
12. `anyMatch()`, `allMatch()`, `noneMatch()`, `findFirst()`, `findAny()` are **short-circuiting**.
13. `range()` is **end-exclusive**.
14. `rangeClosed()` is **end-inclusive**.
15. `boxed()` converts `long` → `Long` and gives you `Stream<Long>`.
16. `mapToObj()` converts `long` → arbitrary objects.
17. `parallel()` and `sequential()` control execution mode.
18. Like all streams, a `LongStream` is normally intended to be consumed **once**.

So the key mental model is:

```java
LongStream
    .source()
    .filter(...)
    .map(...)
    .distinct()
    .sorted()
    .limit(...)
    .sum();
```

**Create → transform → filter → optionally sort/limit → aggregate.**

That pattern covers a very large portion of real-world `LongStream` usage.
