Absolutely. This file is the JDK source for **`java.util.stream.IntStream`**. It is the primitive-specialized version of `Stream<Integer>`, designed to work directly with primitive `int` values and avoid unnecessary boxing. 

# 1. What is `IntStream`?

The key declaration is:

```java
public interface IntStream extends BaseStream<Integer, IntStream>
```

So:

```text
BaseStream<Integer, IntStream>
             ↑
         IntStream
```

`IntStream` represents a sequence of primitive `int` values supporting sequential and parallel operations. The JDK describes it as the **`int` primitive specialization of `Stream`**. 

For example:

```java
IntStream.of(10, 20, 30, 40)
```

Conceptually:

```text
10 → 20 → 30 → 40
```

rather than:

```text
Integer(10) → Integer(20) → Integer(30) → Integer(40)
```

This distinction matters because primitive streams can avoid boxing/unboxing overhead.

---

# 2. `Stream<Integer>` vs `IntStream`

This is one of the most important things to understand.

### Normal Stream

```java
Stream<Integer> stream = Stream.of(10, 20, 30);
```

Elements are `Integer` objects.

### IntStream

```java
IntStream stream = IntStream.of(10, 20, 30);
```

Elements are primitive `int` values.

Think:

```text
Stream<T>       → objects
IntStream       → int
LongStream      → long
DoubleStream    → double
```

This is why `IntStream` has specialized functional interfaces such as:

```java
IntPredicate
IntConsumer
IntFunction
IntUnaryOperator
IntBinaryOperator
IntSupplier
```

instead of their generic/object counterparts.

---

# 3. Basic IntStream pipeline

Just like `Stream`, you normally build a pipeline:

```java
IntStream.of(1, 2, 3, 4, 5)
         .filter(x -> x % 2 == 0)
         .map(x -> x * 10)
         .sum();
```

Pipeline:

```text
Source
  ↓
of(1,2,3,4,5)
  ↓
filter()
  ↓
map()
  ↓
sum()
  ↓
Result
```

Result:

```text
60
```

because:

```text
2, 4
 ↓
20, 40
 ↓
60
```

The operations fall into the same broad categories as `Stream`:

### Intermediate operations

Return another stream:

```text
filter
map
mapToObj
mapToLong
mapToDouble
flatMap
mapMulti
distinct
sorted
peek
limit
skip
takeWhile
dropWhile
asLongStream
asDoubleStream
boxed
```

### Terminal operations

Consume the stream and produce a result or side effect:

```text
forEach
forEachOrdered
toArray
reduce
collect
sum
min
max
count
average
summaryStatistics
anyMatch
allMatch
noneMatch
findFirst
findAny
```

---

# 4. `filter(IntPredicate)`

```java
IntStream filter(IntPredicate predicate);
```

It keeps only elements that satisfy the predicate. It is an **intermediate operation**. 

Example:

```java
IntStream.of(1, 2, 3, 4, 5)
         .filter(x -> x > 3)
         .forEach(System.out::println);
```

Output:

```text
4
5
```

Conceptually:

```text
1 → false → ✗
2 → false → ✗
3 → false → ✗
4 → true  → ✓
5 → true  → ✓
```

### Why `IntPredicate`?

Because the stream contains primitive `int`:

```java
IntPredicate p = x -> x > 10;
```

instead of:

```java
Predicate<Integer>
```

---

# 5. `map(IntUnaryOperator)`

```java
IntStream map(IntUnaryOperator mapper);
```

Transforms each `int` into another `int`. It is an intermediate operation. 

Example:

```java
IntStream.of(1, 2, 3, 4)
         .map(x -> x * 2)
         .forEach(System.out::println);
```

Result:

```text
2
4
6
8
```

Think:

```text
1 → 2
2 → 4
3 → 6
4 → 8
```

`IntUnaryOperator` essentially means:

```text
int → int
```

---

# 6. `mapToObj(IntFunction<? extends U>)`

```java
<U> Stream<U> mapToObj(IntFunction<? extends U> mapper);
```

This converts primitive `int` values into **objects**. 

Example:

```java
Stream<String> result =
    IntStream.of(1, 2, 3)
             .mapToObj(x -> "Number: " + x);
```

Result:

```text
"Number: 1"
"Number: 2"
"Number: 3"
```

Notice the type changes:

```text
IntStream
   ↓
mapToObj()
   ↓
Stream<String>
```

This is the opposite direction from some operations on `Stream<T>` such as `mapToInt()`.

---

# 7. `mapToLong()`

```java
LongStream mapToLong(IntToLongFunction mapper);
```

Converts each `int` into a `long`. 

Example:

```java
IntStream.of(10, 20, 30)
         .mapToLong(x -> x * 100L)
         .forEach(System.out::println);
```

Conceptually:

```text
IntStream
   ↓
int → long
   ↓
LongStream
```

---

# 8. `mapToDouble()`

```java
DoubleStream mapToDouble(IntToDoubleFunction mapper);
```

Converts each `int` into a `double`. 

Example:

```java
IntStream.of(1, 2, 3)
         .mapToDouble(x -> x / 2.0)
         .forEach(System.out::println);
```

Result:

```text
0.5
1.0
1.5
```

Type transition:

```text
IntStream
    ↓
DoubleStream
```

---

# 9. `flatMap(IntFunction<? extends IntStream>)`

```java
IntStream flatMap(IntFunction<? extends IntStream> mapper);
```

This is used when **one input element can produce multiple output elements**.

The JDK describes it as replacing each element with the contents of a mapped `IntStream`. A `null` mapped stream is treated as empty. 

Example:

```java
IntStream.of(1, 2, 3)
         .flatMap(x -> IntStream.of(x, x * 10))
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

Without `flatMap`:

```text
1 → [1,10]
2 → [2,20]
3 → [3,30]
```

`flatMap` flattens it:

```text
[1,10] [2,20] [3,30]
          ↓
1 10 2 20 3 30
```

### `map` vs `flatMap`

Very important:

```java
map(x -> x * 2)
```

means:

```text
one → one
```

while:

```java
flatMap(x -> IntStream.of(x, x * 2))
```

means:

```text
one → zero/many
```

---

# 10. `mapMulti(IntMapMultiConsumer)`

```java
default IntStream mapMulti(IntMapMultiConsumer mapper)
```

This was introduced in Java 16. It allows one input `int` to produce **zero or more output ints** by calling an `IntConsumer`. 

Example:

```java
IntStream.of(1, 2, 3)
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

The important difference from `map` is that the mapper controls how many values it emits:

```java
consumer.accept(...);
consumer.accept(...);
consumer.accept(...);
```

It could emit:

```text
0 values
1 value
2 values
100 values
```

depending on the logic.

### `flatMap` vs `mapMulti`

You can think of:

```java
flatMap(x -> someIntStream)
```

as:

> "Give me another stream."

While:

```java
mapMulti((x, consumer) -> ...)
```

means:

> "I'll directly push zero or more results to you."

The source shows that the default `mapMulti` implementation internally uses `flatMap` and a buffer. 

---

# 11. `distinct()`

```java
IntStream distinct();
```

Removes duplicate values.

It is a **stateful intermediate operation**. 

Example:

```java
IntStream.of(1, 2, 2, 3, 3, 3)
         .distinct()
         .forEach(System.out::println);
```

Result:

```text
1
2
3
```

Why stateful?

Because the operation needs to remember values it has already encountered:

```text
1 → new → keep
2 → new → keep
2 → seen → remove
3 → new → keep
3 → seen → remove
```

---

# 12. `sorted()`

```java
IntStream sorted();
```

Returns the elements in sorted order.

It is a **stateful intermediate operation**. 

Example:

```java
IntStream.of(5, 2, 8, 1, 3)
         .sorted()
         .forEach(System.out::println);
```

Result:

```text
1
2
3
5
8
```

Because it needs to organize the elements, it is stateful.

---

# 13. `peek(IntConsumer)`

```java
IntStream peek(IntConsumer action);
```

Performs an action as elements pass through the pipeline.

It is mainly intended for **debugging**. 

Example:

```java
IntStream.of(1, 2, 3, 4)
         .filter(x -> x > 2)
         .peek(x -> System.out.println("After filter: " + x))
         .map(x -> x * 10)
         .peek(x -> System.out.println("After map: " + x))
         .sum();
```

Possible output:

```text
After filter: 3
After map: 30
After filter: 4
After map: 40
```

### Important

`peek()` does **not** guarantee that its action will execute for every source element.

For example, the JDK explicitly notes that optimizations can avoid producing some elements, such as with `count()`. 

So don't use:

```java
peek(x -> database.update(x))
```

as your primary business operation.

Use it primarily for inspection/debugging.

---

# 14. `limit(long maxSize)`

```java
IntStream limit(long maxSize);
```

Keeps at most the first `maxSize` elements.

It is a **short-circuiting, stateful intermediate operation**. 

Example:

```java
IntStream.range(1, 100)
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

This is particularly useful with infinite streams:

```java
IntStream.iterate(1, x -> x + 1)
         .limit(5)
         .forEach(System.out::println);
```

Without `limit()`, that stream never ends.

---

# 15. `skip(long n)`

```java
IntStream skip(long n);
```

Discards the first `n` elements. 

Example:

```java
IntStream.of(10, 20, 30, 40, 50)
         .skip(2)
         .forEach(System.out::println);
```

Result:

```text
30
40
50
```

Think:

```text
10 ✗
20 ✗
30 ✓
40 ✓
50 ✓
```

---

# 16. `takeWhile(IntPredicate)`

```java
default IntStream takeWhile(IntPredicate predicate)
```

Introduced in Java 9.

For an **ordered stream**, it takes the longest prefix where the predicate is true. 

Example:

```java
IntStream.of(2, 4, 6, 7, 8, 10)
         .takeWhile(x -> x % 2 == 0)
         .forEach(System.out::println);
```

Result:

```text
2
4
6
```

Why not `2,4,6,8,10`?

Because `7` is the first element that fails.

```text
2 ✓
4 ✓
6 ✓
7 ✗  ← stop
8
10
```

### Difference from `filter`

`filter`:

```text
2 4 6 7 8 10
↓
2 4 6 8 10
```

`takeWhile`:

```text
2 4 6 7 8 10
↓
2 4 6
```

---

# 17. `dropWhile(IntPredicate)`

```java
default IntStream dropWhile(IntPredicate predicate)
```

The opposite idea.

It drops the longest matching prefix and returns the rest. 

Example:

```java
IntStream.of(2, 4, 6, 7, 8, 10)
         .dropWhile(x -> x % 2 == 0)
         .forEach(System.out::println);
```

Result:

```text
7
8
10
```

Conceptually:

```text
2 ✓ → drop
4 ✓ → drop
6 ✓ → drop
7 ✗ → stop dropping
8
10
```

---

# 18. `forEach(IntConsumer)`

```java
void forEach(IntConsumer action);
```

Performs an action for every element.

This is a **terminal operation**. 

Example:

```java
IntStream.of(1, 2, 3)
         .forEach(System.out::println);
```

### Parallel-stream warning

With parallel streams, `forEach()` does **not** guarantee encounter order. 

For example:

```java
IntStream.range(1, 10)
         .parallel()
         .forEach(System.out::println);
```

may print values in an unexpected order.

---

# 19. `forEachOrdered(IntConsumer)`

```java
void forEachOrdered(IntConsumer action);
```

Processes elements in encounter order when the stream has a defined encounter order. 

Example:

```java
IntStream.range(1, 5)
         .parallel()
         .forEachOrdered(System.out::println);
```

Output:

```text
1
2
3
4
```

So:

```text
forEach()
        → order not guaranteed in parallel

forEachOrdered()
        → encounter order guaranteed
```

---

# 20. `toArray()`

```java
int[] toArray();
```

Converts the stream into a primitive `int[]`.

It is a terminal operation. 

Example:

```java
int[] numbers =
    IntStream.of(10, 20, 30)
             .toArray();
```

Result:

```java
[10, 20, 30]
```

Notice that the result is:

```java
int[]
```

not:

```java
Integer[]
```

---

# 21. `reduce(int identity, IntBinaryOperator op)`

```java
int reduce(int identity, IntBinaryOperator op);
```

This combines all elements into a single `int`. 

Example:

```java
int result =
    IntStream.of(1, 2, 3, 4)
             .reduce(0, Integer::sum);
```

Result:

```text
10
```

Conceptually:

```text
identity = 0

0 + 1 = 1
1 + 2 = 3
3 + 3 = 6
6 + 4 = 10
```

The identity must actually be an identity for the operation.

For addition:

```text
0 + x = x
```

So:

```java
reduce(0, Integer::sum)
```

is valid.

For multiplication:

```java
reduce(1, (a, b) -> a * b)
```

because:

```text
1 * x = x
```

---

# 22. `reduce(IntBinaryOperator)`

```java
OptionalInt reduce(IntBinaryOperator op);
```

This is reduction **without an explicit identity**. 

Example:

```java
OptionalInt result =
    IntStream.of(10, 20, 30)
             .reduce(Integer::sum);
```

Result:

```text
60
```

Why `OptionalInt`?

Because the stream could be empty:

```java
OptionalInt result =
    IntStream.empty()
             .reduce(Integer::sum);
```

There is no result, so:

```java
OptionalInt.empty()
```

This is why primitive streams have:

```text
OptionalInt
OptionalLong
OptionalDouble
```

rather than using `Optional<Integer>` for their specialized results.

---

# 23. `collect(...)`

```java
<R> R collect(
    Supplier<R> supplier,
    ObjIntConsumer<R> accumulator,
    BiConsumer<R, R> combiner
);
```

This performs a **mutable reduction**. 

The three parts are:

```text
supplier
    ↓
creates result container

accumulator
    ↓
adds an int into that container

combiner
    ↓
merges two containers
```

For example, collecting into a `StringBuilder`:

```java
StringBuilder result =
    IntStream.of(1, 2, 3, 4)
             .collect(
                 StringBuilder::new,
                 (sb, x) -> sb.append(x),
                 StringBuilder::append
             );
```

Conceptually:

```text
supplier
   ↓
StringBuilder

1 → append
2 → append
3 → append
4 → append

result
   ↓
"1234"
```

The `combiner` is especially important for parallel execution because different portions of the stream may produce separate containers that must eventually be merged. 

---

# 24. `sum()`

```java
int sum();
```

Returns the sum of all elements. 

Example:

```java
int sum = IntStream.of(10, 20, 30).sum();
```

Result:

```text
60
```

The JDK specifies this as equivalent to:

```java
reduce(0, Integer::sum)
```

So:

```java
sum()
```

is essentially a convenient specialized reduction.

---

# 25. `min()`

```java
OptionalInt min();
```

Returns the smallest value. 

Example:

```java
OptionalInt min =
    IntStream.of(50, 20, 80, 10)
             .min();
```

Result:

```text
10
```

For an empty stream:

```java
IntStream.empty().min()
```

returns:

```java
OptionalInt.empty()
```

---

# 26. `max()`

```java
OptionalInt max();
```

Returns the largest element. 

Example:

```java
int max =
    IntStream.of(50, 20, 80, 10)
             .max()
             .orElse(0);
```

Result:

```text
80
```

---

# 27. `count()`

```java
long count();
```

Returns the number of elements. 

Example:

```java
long count =
    IntStream.of(10, 20, 30, 40)
             .count();
```

Result:

```text
4
```

Notice the result is:

```java
long
```

not `int`.

### Interesting JDK detail

The implementation is allowed to determine the count directly from the source without traversing the pipeline if it can do so safely.

For example:

```java
IntStream.of(1, 2, 3, 4)
         .peek(System.out::println)
         .count();
```

The count can be known to be `4`, so `peek()` may never execute. 

This is an excellent example of why **stream operations should not rely on side effects**.

---

# 28. `average()`

```java
OptionalDouble average();
```

Returns the arithmetic mean. 

Example:

```java
OptionalDouble average =
    IntStream.of(10, 20, 30)
             .average();
```

Result:

```text
20.0
```

For an empty stream:

```java
OptionalDouble.empty()
```

---

# 29. `summaryStatistics()`

```java
IntSummaryStatistics summaryStatistics();
```

Returns multiple pieces of statistical information about the stream. 

Example:

```java
IntSummaryStatistics stats =
    IntStream.of(10, 20, 30, 40)
             .summaryStatistics();
```

You can then ask:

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

This is convenient when you need several statistics from the same stream traversal.

---

# 30. `anyMatch()`

```java
boolean anyMatch(IntPredicate predicate);
```

Returns `true` if **at least one** element matches.

It is a **short-circuiting terminal operation**. 

Example:

```java
boolean result =
    IntStream.of(1, 3, 5, 8, 9)
             .anyMatch(x -> x % 2 == 0);
```

Result:

```text
true
```

Because `8` is even.

It may stop as soon as it finds a match:

```text
1 → no
3 → no
5 → no
8 → YES → stop
```

---

# 31. `allMatch()`

```java
boolean allMatch(IntPredicate predicate);
```

Returns `true` if **every element** matches. 

Example:

```java
boolean result =
    IntStream.of(2, 4, 6, 8)
             .allMatch(x -> x % 2 == 0);
```

Result:

```text
true
```

But:

```java
IntStream.of(2, 4, 7, 8)
         .allMatch(x -> x % 2 == 0);
```

returns:

```text
false
```

It can stop at `7`.

### Empty stream

Interestingly:

```java
IntStream.empty().allMatch(...)
```

returns:

```text
true
```

The JDK calls this a **vacuously satisfied** condition. 

---

# 32. `noneMatch()`

```java
boolean noneMatch(IntPredicate predicate);
```

Returns `true` if **no element** matches. 

Example:

```java
boolean result =
    IntStream.of(1, 3, 5, 7)
             .noneMatch(x -> x % 2 == 0);
```

Result:

```text
true
```

But:

```java
IntStream.of(1, 3, 4, 7)
         .noneMatch(x -> x % 2 == 0);
```

returns:

```text
false
```

because `4` matches.

---

# 33. The three Match operations

A useful mental model:

```text
anyMatch  → "Does at least one satisfy this?"
allMatch  → "Do all satisfy this?"
noneMatch → "Does zero satisfy this?"
```

Example:

```java
IntStream.of(2, 4, 6)
```

```text
anyMatch(even)  → true
allMatch(even)  → true
noneMatch(even) → false
```

All three are short-circuiting.

---

# 34. `findFirst()`

```java
OptionalInt findFirst();
```

Returns the first element, if an encounter order exists. 

Example:

```java
OptionalInt first =
    IntStream.of(10, 20, 30)
             .findFirst();
```

Result:

```text
10
```

It is short-circuiting, so it doesn't need to process the entire stream.

---

# 35. `findAny()`

```java
OptionalInt findAny();
```

Returns **some** element.

It is deliberately nondeterministic, particularly useful for parallel processing. 

Example:

```java
OptionalInt result =
    IntStream.of(10, 20, 30, 40)
             .parallel()
             .findAny();
```

It could return:

```text
10
```

or:

```text
20
```

or another element.

### Difference

```text
findFirst()
    ↓
stable first element

findAny()
    ↓
any available element
```

If you don't care which matching element you get, `findAny()` can provide more freedom for parallel execution.

---

# 36. `asLongStream()`

```java
LongStream asLongStream();
```

Converts the `int` values to `long`. 

Example:

```java
LongStream stream =
    IntStream.of(1, 2, 3)
             .asLongStream();
```

Conceptually:

```text
IntStream
1 2 3
 ↓
LongStream
1L 2L 3L
```

---

# 37. `asDoubleStream()`

```java
DoubleStream asDoubleStream();
```

Converts the `int` values to `double`. 

Example:

```java
DoubleStream stream =
    IntStream.of(1, 2, 3)
             .asDoubleStream();
```

Result conceptually:

```text
1.0
2.0
3.0
```

---

# 38. `boxed()`

```java
Stream<Integer> boxed();
```

This converts primitive `int` values into `Integer` objects. 

Example:

```java
Stream<Integer> stream =
    IntStream.of(1, 2, 3)
             .boxed();
```

Type transformation:

```text
IntStream
   ↓ boxed()
Stream<Integer>
```

This is useful when you need APIs that specifically require objects.

For example:

```java
List<Integer> numbers =
    IntStream.of(1, 2, 3)
             .boxed()
             .toList();
```

---

# 39. `sequential()` and `parallel()`

`IntStream` overrides these methods from `BaseStream`:

```java
IntStream sequential();
IntStream parallel();
```



Example:

```java
IntStream.of(1, 2, 3)
         .parallel()
         .sum();
```

or:

```java
IntStream.of(1, 2, 3)
         .parallel()
         .sequential()
         .sum();
```

The important idea:

```text
sequential()
    → process sequentially

parallel()
    → allow parallel processing
```

---

# 40. `iterator()`

```java
PrimitiveIterator.OfInt iterator();
```

Returns an iterator specialized for primitive `int`. 

Example:

```java
PrimitiveIterator.OfInt iterator =
    IntStream.of(10, 20, 30).iterator();

while (iterator.hasNext()) {
    int value = iterator.nextInt();
    System.out.println(value);
}
```

Notice:

```java
nextInt()
```

instead of:

```java
next()
```

This helps avoid boxing.

---

# 41. `spliterator()`

```java
Spliterator.OfInt spliterator();
```

Returns a primitive-specialized `Spliterator`. 

This is useful when working with lower-level stream infrastructure or custom traversal/parallel processing.

Most application code won't need it.

---

# 42. Static factory: `builder()`

```java
public static Builder builder()
```

Creates an `IntStream.Builder`. 

Example:

```java
IntStream.Builder builder = IntStream.builder();

builder.add(10);
builder.add(20);
builder.add(30);

IntStream stream = builder.build();
```

---

# 43. `empty()`

```java
public static IntStream empty();
```

Creates an empty sequential stream. 

Example:

```java
IntStream stream = IntStream.empty();
```

It contains:

```text
nothing
```

Useful when a method needs to return an `IntStream` but there are no values.

---

# 44. `of(int t)`

```java
public static IntStream of(int t);
```

Creates a stream containing exactly one `int`. 

Example:

```java
IntStream stream = IntStream.of(100);
```

Conceptually:

```text
100
```

---

# 45. `of(int... values)`

```java
public static IntStream of(int... values);
```

Creates a sequential ordered stream from the supplied values. 

Example:

```java
IntStream stream =
    IntStream.of(10, 20, 30, 40);
```

This is one of the most common ways to create an `IntStream`.

---

# 46. `iterate(seed, f)`

```java
public static IntStream iterate(
    int seed,
    IntUnaryOperator f
)
```

Creates an **infinite sequential ordered stream** by repeatedly applying a function. 

Example:

```java
IntStream.iterate(1, x -> x + 1)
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

The sequence is:

```text
seed = 1

1
f(1) = 2
f(2) = 3
f(3) = 4
f(4) = 5
...
```

Without `limit()`, it continues forever.

Another example:

```java
IntStream.iterate(2, x -> x * 2)
         .limit(6)
         .forEach(System.out::println);
```

Result:

```text
2
4
8
16
32
64
```

---

# 47. `iterate(seed, hasNext, next)`

```java
public static IntStream iterate(
    int seed,
    IntPredicate hasNext,
    IntUnaryOperator next
)
```

This is a bounded form of `iterate`, introduced in Java 9. 

It corresponds closely to a `for` loop:

```java
for (
    int index = seed;
    hasNext.test(index);
    index = next.applyAsInt(index)
) {
    ...
}
```

For example:

```java
IntStream.iterate(
        1,
        x -> x <= 5,
        x -> x + 1
    )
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

This is often easier than:

```java
iterate(...).limit(...)
```

when you have a natural termination condition.

---

# 48. `generate(IntSupplier)`

```java
public static IntStream generate(IntSupplier s);
```

Creates an **infinite sequential unordered stream**. 

Example:

```java
IntStream.generate(() -> 10)
         .limit(5)
         .forEach(System.out::println);
```

Result:

```text
10
10
10
10
10
```

Random numbers:

```java
IntStream.generate(() -> (int)(Math.random() * 100))
         .limit(5)
         .forEach(System.out::println);
```

Conceptually:

```text
Supplier
   ↓
value
   ↓
value
   ↓
value
   ↓
...
```

Again, it is infinite, so normally you need something like:

```java
limit()
```

or another terminating operation.

---

# 49. `range(startInclusive, endExclusive)`

```java
public static IntStream range(
    int startInclusive,
    int endExclusive
)
```

Creates a sequential ordered stream from the start value **inclusive** to the end value **exclusive**. 

Example:

```java
IntStream.range(1, 5)
         .forEach(System.out::println);
```

Result:

```text
1
2
3
4
```

Not `5`.

Think:

```text
[startInclusive, endExclusive)
```

So:

```java
range(1, 5)
```

means:

```text
1 ≤ x < 5
```

---

# 50. `rangeClosed(startInclusive, endInclusive)`

```java
public static IntStream rangeClosed(
    int startInclusive,
    int endInclusive
)
```

Unlike `range()`, the end value is included. 

Example:

```java
IntStream.rangeClosed(1, 5)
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

Remember:

```text
range()
       → end exclusive

rangeClosed()
       → end inclusive
```

---

# 51. `concat(IntStream a, IntStream b)`

```java
public static IntStream concat(
    IntStream a,
    IntStream b
)
```

Combines two streams:

```text
first stream + second stream
```

The resulting stream contains all elements of `a`, followed by all elements of `b`. 

Example:

```java
IntStream first = IntStream.of(1, 2, 3);
IntStream second = IntStream.of(4, 5, 6);

IntStream.concat(first, second)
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

If either input is parallel, the resulting stream is parallel. If both are ordered, the result is ordered. 

---

# 52. `IntStream.Builder`

The nested interface is:

```java
public interface Builder extends IntConsumer
```

It lets you incrementally build an `IntStream`. 

It has three important methods.

### `accept(int)`

```java
void accept(int t);
```

Adds an element. 

Example:

```java
IntStream.Builder builder = IntStream.builder();

builder.accept(10);
builder.accept(20);
builder.accept(30);
```

### `add(int)`

```java
Builder add(int t);
```

Adds an element and returns the same builder. 

This allows chaining:

```java
IntStream stream =
    IntStream.builder()
             .add(10)
             .add(20)
             .add(30)
             .build();
```

### `build()`

```java
IntStream build();
```

Finishes the builder and produces the stream. 

After `build()`:

```java
builder.add(40);
```

causes:

```text
IllegalStateException
```

because the builder has transitioned from:

```text
BUILDING
   ↓ build()
BUILT
```

---

# 53. `IntMapMultiConsumer`

The source also defines:

```java
@FunctionalInterface
interface IntMapMultiConsumer
```

Its functional method is:

```java
void accept(int value, IntConsumer ic);
```

It is specifically used by `mapMulti()`. 

The interesting part is that it receives **two things**:

```text
value
  ↓
input int

ic
  ↓
consumer used to emit output ints
```

Example:

```java
(value, consumer) -> {
    consumer.accept(value);
    consumer.accept(value * 2);
}
```

For:

```text
value = 5
```

it emits:

```text
5
10
```

---

# 54. The most important type conversions

This is worth memorizing.

Starting with:

```text
IntStream
```

### Stay as `IntStream`

```java
map()
filter()
flatMap()
distinct()
sorted()
limit()
skip()
takeWhile()
dropWhile()
peek()
```

### Convert to object stream

```java
mapToObj()
boxed()
```

Result:

```text
Stream<T>
```

### Convert to `LongStream`

```java
mapToLong()
asLongStream()
```

### Convert to `DoubleStream`

```java
mapToDouble()
asDoubleStream()
```

---

# 55. `map()` vs `mapToObj()` vs `boxed()`

This is another important distinction.

### `map()`

```java
IntStream.of(1, 2, 3)
         .map(x -> x * 10);
```

Type:

```text
IntStream → IntStream
```

because:

```text
int → int
```

---

### `mapToObj()`

```java
IntStream.of(1, 2, 3)
         .mapToObj(x -> "N" + x);
```

Type:

```text
IntStream → Stream<String>
```

because:

```text
int → String
```

---

### `boxed()`

```java
IntStream.of(1, 2, 3)
         .boxed();
```

Type:

```text
IntStream → Stream<Integer>
```

because:

```text
int → Integer
```

So:

```text
map()
    int → int

mapToObj()
    int → Object

boxed()
    int → Integer
```

---

# 56. A complete practical example

Suppose we have numbers:

```java
IntStream.rangeClosed(1, 100)
```

We want:

> Find the sum of the squares of even numbers from 1 to 100.

We can write:

```java
int result =
    IntStream.rangeClosed(1, 100)
             .filter(x -> x % 2 == 0)
             .map(x -> x * x)
             .sum();
```

Pipeline:

```text
rangeClosed(1,100)
        ↓
1 2 3 4 5 ... 100
        ↓
filter(even)
        ↓
2 4 6 8 ... 100
        ↓
map(square)
        ↓
4 16 36 64 ... 10000
        ↓
sum()
        ↓
result
```

This is exactly the kind of numeric processing `IntStream` is designed for.

The JDK's own documentation gives a similar example where an object `Stream` is filtered and then converted with `mapToInt()` so an `IntStream` can perform a numeric `sum()`. 

---

# 57. Why `IntStream` is useful

Suppose you have:

```java
List<Integer> numbers;
```

You could write:

```java
numbers.stream()
       .mapToInt(Integer::intValue)
       .sum();
```

Here:

```text
Stream<Integer>
       ↓
mapToInt()
       ↓
IntStream
       ↓
sum()
```

The reason is that `IntStream` provides specialized numeric operations:

```java
sum()
average()
min()
max()
summaryStatistics()
```

and works with primitive `int` values.

---

# 58. IntStream method classification

| Method                | Type                        | Main purpose         |
| --------------------- | --------------------------- | -------------------- |
| `filter()`            | Intermediate                | Keep matching ints   |
| `map()`               | Intermediate                | Transform int → int  |
| `mapToObj()`          | Intermediate                | int → object         |
| `mapToLong()`         | Intermediate                | int → long           |
| `mapToDouble()`       | Intermediate                | int → double         |
| `flatMap()`           | Intermediate                | int → zero/many ints |
| `mapMulti()`          | Intermediate                | Emit zero/many ints  |
| `distinct()`          | Stateful intermediate       | Remove duplicates    |
| `sorted()`            | Stateful intermediate       | Sort                 |
| `peek()`              | Intermediate                | Debug/observe        |
| `limit()`             | Stateful + short-circuiting | Keep first N         |
| `skip()`              | Stateful                    | Skip first N         |
| `takeWhile()`         | Stateful + short-circuiting | Take matching prefix |
| `dropWhile()`         | Stateful                    | Drop matching prefix |
| `forEach()`           | Terminal                    | Process each         |
| `forEachOrdered()`    | Terminal                    | Process in order     |
| `toArray()`           | Terminal                    | Create `int[]`       |
| `reduce()`            | Terminal                    | Combine values       |
| `collect()`           | Terminal                    | Mutable reduction    |
| `sum()`               | Terminal                    | Sum                  |
| `min()`               | Terminal                    | Minimum              |
| `max()`               | Terminal                    | Maximum              |
| `count()`             | Terminal                    | Number of elements   |
| `average()`           | Terminal                    | Arithmetic mean      |
| `summaryStatistics()` | Terminal                    | Multiple statistics  |
| `anyMatch()`          | Terminal + short-circuit    | At least one?        |
| `allMatch()`          | Terminal + short-circuit    | All?                 |
| `noneMatch()`         | Terminal + short-circuit    | None?                |
| `findFirst()`         | Terminal + short-circuit    | First                |
| `findAny()`           | Terminal + short-circuit    | Any                  |

---

# 59. Static factory methods

The static methods are different because they **create** an `IntStream` rather than operate on an existing one.

| Method                         | Purpose                     |
| ------------------------------ | --------------------------- |
| `builder()`                    | Build a stream manually     |
| `empty()`                      | Empty stream                |
| `of(int)`                      | One element                 |
| `of(int...)`                   | Several elements            |
| `iterate(seed, f)`             | Infinite generated sequence |
| `iterate(seed, hasNext, next)` | Bounded generated sequence  |
| `generate(supplier)`           | Infinite generated values   |
| `range(start, end)`            | Sequential integer range    |
| `rangeClosed(start, end)`      | Inclusive integer range     |
| `concat(a, b)`                 | Join two streams            |

---

# 60. The big picture

You can now think of the three primitive/object stream types like this:

```text
                 Stream<T>
                    │
          ┌─────────┼─────────┐
          ↓         ↓         ↓
      IntStream  LongStream  DoubleStream
         │           │           │
        int         long       double
```

For `IntStream` specifically:

```text
                  IntStream
                      │
        ┌─────────────┼─────────────┐
        ↓             ↓             ↓
     transform     filter        flatten
        │             │             │
      map()        filter()      flatMap()
        │
        ↓
    aggregate
        │
   ┌────┼─────┬────────┐
   ↓    ↓     ↓        ↓
 sum   min   max    average
```

And the most important mental model is:

```text
CREATE
  ↓
IntStream.of(...)
IntStream.range(...)
IntStream.iterate(...)
IntStream.generate(...)
  ↓
INTERMEDIATE OPERATIONS
  ↓
filter()
map()
flatMap()
distinct()
sorted()
limit()
skip()
...
  ↓
TERMINAL OPERATION
  ↓
sum()
reduce()
collect()
count()
min()
max()
average()
findFirst()
...
```

### If you remember only 10 things

1. **`IntStream` is the primitive `int` specialization of `Stream`.**
2. `IntStream` avoids the need to represent every value as an `Integer` object.
3. `filter()` selects values.
4. `map()` transforms `int → int`.
5. `flatMap()` transforms `int → multiple ints`.
6. `mapToObj()`, `mapToLong()`, and `mapToDouble()` change the stream type.
7. `boxed()` converts `IntStream → Stream<Integer>`.
8. `sum()`, `min()`, `max()`, `average()`, and `summaryStatistics()` are specialized numeric terminal operations.
9. `anyMatch()`, `allMatch()`, `noneMatch()`, `findFirst()`, and `findAny()` are short-circuiting operations.
10. `range()` is **end-exclusive**, while `rangeClosed()` is **end-inclusive**.

The most useful next step is to study **`LongStream` and `DoubleStream` alongside `IntStream`**—they have almost the same structure, so once you understand `IntStream`, the other two become much easier.
