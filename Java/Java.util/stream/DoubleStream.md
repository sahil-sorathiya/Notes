# `DoubleStream` — Complete Explanation

The file you provided is the JDK source for **`java.util.stream.DoubleStream`**. It is the primitive specialization of `Stream` for `double` values. 

If you already understand `IntStream` and `LongStream`, `DoubleStream` follows almost exactly the same design.

---

# 1. What is `DoubleStream`?

```java
public interface DoubleStream
        extends BaseStream<Double, DoubleStream>
```

So:

```text
BaseStream<Double, DoubleStream>
          ↑
     DoubleStream
```

It represents a stream of primitive `double` values.

For example:

```java
DoubleStream.of(10.5, 20.5, 30.5)
```

Conceptually:

```text
10.5 → 20.5 → 30.5
```

### Why not just use `Stream<Double>`?

Because `Stream<Double>` works with wrapper objects:

```java
Stream<Double>
```

while `DoubleStream` works directly with primitive:

```java
double
```

This avoids unnecessary boxing/unboxing.

Compare:

```java
Stream<Double> stream = Stream.of(10.5, 20.5, 30.5);
```

with:

```java
DoubleStream stream = DoubleStream.of(10.5, 20.5, 30.5);
```

For numeric processing, the primitive stream is generally the natural choice.

The JDK documentation explicitly describes `DoubleStream` as the `double` primitive specialization of `Stream`. 

---

# 2. The mental model

Think of a `DoubleStream` pipeline as:

```text
SOURCE
   ↓
DoubleStream
   ↓
filter()
   ↓
map()
   ↓
sorted()
   ↓
limit()
   ↓
TERMINAL OPERATION
```

For example:

```java
double result =
    DoubleStream.of(10.5, 20.0, 5.5, 30.0)
        .filter(x -> x > 10)
        .map(x -> x * 2)
        .sum();
```

Conceptually:

```text
10.5 ──┐
20.0 ──┤ filter > 10 ──→ map ×2 ──→ sum
 5.5 ──┤
30.0 ──┘
```

The important rule is:

> **Intermediate operations build the pipeline. Terminal operations execute it.**

---

# 3. `filter()`

```java
DoubleStream filter(DoublePredicate predicate);
```

Keeps only elements satisfying a condition. 

Example:

```java
DoubleStream.of(10.5, 20.0, 5.5, 30.0)
    .filter(x -> x > 10)
    .forEach(System.out::println);
```

Output:

```text
10.5
20.0
30.0
```

Think:

```text
input
 ↓
[10.5, 20.0, 5.5, 30.0]
 ↓ filter(x > 10)
[10.5, 20.0, 30.0]
```

### Classification

```text
Intermediate
Stateless
```

---

# 4. `map()`

```java
DoubleStream map(DoubleUnaryOperator mapper);
```

Transforms every `double` into another `double`. 

Example:

```java
DoubleStream.of(1.5, 2.5, 3.5)
    .map(x -> x * 2)
    .forEach(System.out::println);
```

Result:

```text
3.0
5.0
7.0
```

Think:

```text
1.5 → 3.0
2.5 → 5.0
3.5 → 7.0
```

Notice that:

```java
map()
```

stays a `DoubleStream`.

---

# 5. `mapToObj()`

```java
<U> Stream<U> mapToObj(DoubleFunction<? extends U> mapper);
```

Converts primitive `double` values into objects. 

Example:

```java
Stream<String> result =
    DoubleStream.of(10.5, 20.5, 30.5)
        .mapToObj(x -> "Value = " + x);
```

Now:

```text
DoubleStream
     ↓
mapToObj()
     ↓
Stream<String>
```

This is useful when you want to leave the primitive-stream world and work with objects.

---

# 6. `mapToInt()`

```java
IntStream mapToInt(DoubleToIntFunction mapper);
```

Converts:

```text
double → int
```

Example:

```java
IntStream result =
    DoubleStream.of(10.5, 20.9, 30.1)
        .mapToInt(x -> (int) x);
```

Result:

```text
10
20
30
```

---

# 7. `mapToLong()`

```java
LongStream mapToLong(DoubleToLongFunction mapper);
```

Converts:

```text
double → long
```

Example:

```java
LongStream result =
    DoubleStream.of(10.5, 20.5, 30.5)
        .mapToLong(x -> (long) x);
```

---

# 8. `flatMap()`

```java
DoubleStream flatMap(
    DoubleFunction<? extends DoubleStream> mapper
);
```

This is different from `map()`.

### `map()`

One element → one element:

```text
2.0 → 4.0
```

### `flatMap()`

One element → zero or more elements:

```text
2.0 → [2.0, 2.5]
```

Example:

```java
DoubleStream.of(1.0, 2.0, 3.0)
    .flatMap(x -> DoubleStream.of(x, x + 0.5))
    .forEach(System.out::println);
```

Result:

```text
1.0
1.5
2.0
2.5
3.0
3.5
```

Think:

```text
1.0 → [1.0, 1.5]
2.0 → [2.0, 2.5]
3.0 → [3.0, 3.5]

             ↓ flatten

[1.0, 1.5, 2.0, 2.5, 3.0, 3.5]
```

The supplied source specifies that each mapped stream is closed after its contents are incorporated, and a `null` mapped stream is treated as empty. 

---

# 9. `mapMulti()`

```java
default DoubleStream mapMulti(DoubleMapMultiConsumer mapper)
```

Introduced in Java 16. 

It allows one input element to produce **zero, one, or many output elements**.

Example:

```java
DoubleStream.of(1, 2, 3)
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

Conceptually:

```text
x
│
├── consumer.accept(...)
├── consumer.accept(...)
└── ...
```

### `mapMulti()` vs `flatMap()`

`flatMap`:

```java
.flatMap(x -> DoubleStream.of(x, x * 10))
```

`mapMulti`:

```java
.mapMulti((x, consumer) -> {
    consumer.accept(x);
    consumer.accept(x * 10);
})
```

`mapMulti` is particularly useful when you want to emit multiple values directly without creating a separate stream for every input element.

The JDK's default implementation internally builds replacement values and uses `flatMap`, but you should think of the API as **"push zero or more results into the consumer."** 

---

# 10. `distinct()`

```java
DoubleStream distinct();
```

Removes duplicates. 

Example:

```java
DoubleStream.of(10.5, 20.5, 10.5, 30.5, 20.5)
    .distinct()
    .forEach(System.out::println);
```

Result:

```text
10.5
20.5
30.5
```

### Classification

```text
Intermediate
Stateful
```

Why stateful?

Because the stream needs to remember which values it has already encountered.

The source specifies equality using `Double.compare(double, double)`. 

---

# 11. `sorted()`

```java
DoubleStream sorted();
```

Sorts the elements. 

Example:

```java
DoubleStream.of(30.5, 10.5, 20.5)
    .sorted()
    .forEach(System.out::println);
```

Result:

```text
10.5
20.5
30.5
```

### Classification

```text
Intermediate
Stateful
```

It needs to consider the elements collectively to establish sorted order.

---

# 12. `peek()`

```java
DoubleStream peek(DoubleConsumer action);
```

Performs an action as elements pass through the pipeline. 

Example:

```java
double result =
    DoubleStream.of(10, 20, 30)
        .peek(x -> System.out.println("Before: " + x))
        .map(x -> x * 2)
        .peek(x -> System.out.println("After: " + x))
        .sum();
```

Useful for debugging:

```text
Before: 10
After: 20
Before: 20
After: 40
Before: 30
After: 60
```

### Important

`peek()` is primarily intended for debugging.

Don't normally write business logic like:

```java
.peek(x -> database.save(x))
```

The JDK specifically notes that `peek()` may not be invoked for elements that an implementation can optimize away, such as in some `count()` cases. 

---

# 13. `limit()`

```java
DoubleStream limit(long maxSize);
```

Keeps at most the first `maxSize` elements. 

Example:

```java
DoubleStream.of(10, 20, 30, 40, 50)
    .limit(3)
    .forEach(System.out::println);
```

Result:

```text
10
20
30
```

### Classification

```text
Intermediate
Stateful
Short-circuiting
```

If you have an infinite stream:

```java
DoubleStream.iterate(1, x -> x + 1)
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

Without `limit()`, that stream never ends.

---

# 14. `skip()`

```java
DoubleStream skip(long n);
```

Discards the first `n` elements. 

Example:

```java
DoubleStream.of(10, 20, 30, 40, 50)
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
[10, 20, 30, 40, 50]
  ↑   ↑
 skip 2

[30, 40, 50]
```

---

# 15. `takeWhile()`

```java
DoubleStream takeWhile(DoublePredicate predicate);
```

This is one of the most important operations to understand.

It takes elements **from the beginning while the condition remains true**. 

Example:

```java
DoubleStream.of(10, 20, 30, 5, 40, 50)
    .takeWhile(x -> x >= 10)
    .forEach(System.out::println);
```

Result:

```text
10
20
30
```

Why doesn't `40` appear?

Because:

```text
10 ✓
20 ✓
30 ✓
5  ✗  ← stop here
40
50
```

Once the first non-matching element is encountered, the prefix ends.

---

# 16. `dropWhile()`

```java
DoubleStream dropWhile(DoublePredicate predicate);
```

The opposite idea.

It drops elements from the beginning **while the condition is true**. 

Example:

```java
DoubleStream.of(10, 20, 30, 5, 40, 50)
    .dropWhile(x -> x >= 10)
    .forEach(System.out::println);
```

Result:

```text
5
40
50
```

Think:

```text
10 ✓ → drop
20 ✓ → drop
30 ✓ → drop
5  ✗ → stop dropping
40   → keep
50   → keep
```

### `filter()` vs `takeWhile()`

This distinction is extremely important.

```java
.filter(x -> x >= 10)
```

checks **every element**.

```java
.takeWhile(x -> x >= 10)
```

stops at the first failure.

For:

```text
10, 20, 30, 5, 40, 50
```

`filter`:

```text
10, 20, 30, 40, 50
```

`takeWhile`:

```text
10, 20, 30
```

---

# 17. `forEach()`

```java
void forEach(DoubleConsumer action);
```

Terminal operation that processes every element. 

Example:

```java
DoubleStream.of(10.5, 20.5, 30.5)
    .forEach(System.out::println);
```

### Parallel-stream warning

With a parallel stream, ordering isn't guaranteed:

```java
DoubleStream.of(1, 2, 3, 4, 5)
    .parallel()
    .forEach(System.out::println);
```

You might see:

```text
3
5
1
4
2
```

The source explicitly says `forEach()` does not guarantee encounter order in parallel execution. 

---

# 18. `forEachOrdered()`

```java
void forEachOrdered(DoubleConsumer action);
```

Processes elements while respecting encounter order for ordered streams. 

Example:

```java
DoubleStream.of(1, 2, 3, 4, 5)
    .parallel()
    .forEachOrdered(System.out::println);
```

Output:

```text
1
2
3
4
5
```

### Remember

```text
forEach()
       → ordering not guaranteed

forEachOrdered()
       → encounter order respected
```

---

# 19. `toArray()`

```java
double[] toArray();
```

Converts the stream into a primitive `double[]`. 

Example:

```java
double[] values =
    DoubleStream.of(10.5, 20.5, 30.5)
        .toArray();
```

Result:

```java
double[] {10.5, 20.5, 30.5}
```

Notice:

```text
DoubleStream → double[]
```

not:

```text
Double[]
```

---

# 20. `reduce(identity, op)`

```java
double reduce(
    double identity,
    DoubleBinaryOperator op
);
```

This combines elements into a single value. 

Example:

```java
double sum =
    DoubleStream.of(10, 20, 30)
        .reduce(0, (a, b) -> a + b);
```

Result:

```text
60
```

Equivalent conceptually to:

```java
double result = 0;

for (double element : stream) {
    result = result + element;
}
```

You can also write:

```java
double sum =
    DoubleStream.of(10, 20, 30)
        .reduce(0, Double::sum);
```

### What is `identity`?

It's the starting value:

```text
identity = 0

0 + 10 = 10
10 + 20 = 30
30 + 30 = 60
```

The identity must actually behave as an identity for the operation.

For addition:

```text
0 + x = x
```

Therefore:

```java
reduce(0, Double::sum)
```

is appropriate.

---

# 21. `reduce(op)`

```java
OptionalDouble reduce(DoubleBinaryOperator op);
```

Same general idea, but **without an identity value**. 

Example:

```java
OptionalDouble result =
    DoubleStream.of(10, 20, 30)
        .reduce(Double::sum);
```

Result:

```text
OptionalDouble[60.0]
```

Why `OptionalDouble`?

Because the stream might be empty.

```java
OptionalDouble result =
    DoubleStream.empty()
        .reduce(Double::sum);
```

There is no result, so:

```java
OptionalDouble.empty()
```

### Difference

```java
reduce(0, Double::sum)
```

always has a `double` result.

```java
reduce(Double::sum)
```

may have no result.

---

# 22. `collect()`

```java
<R> R collect(
    Supplier<R> supplier,
    ObjDoubleConsumer<R> accumulator,
    BiConsumer<R, R> combiner
);
```

This performs a **mutable reduction**. 

This is useful when you want to accumulate values into some mutable container.

For example:

```java
List<Double> list =
    DoubleStream.of(10.5, 20.5, 30.5)
        .collect(
            ArrayList::new,
            List::add,
            List::addAll
        );
```

Conceptually:

```text
supplier
   ↓
new ArrayList

10.5 → accumulator
20.5 → accumulator
30.5 → accumulator

result → List<Double>
```

The important three pieces are:

```text
supplier
   → creates container

accumulator
   → adds one double into container

combiner
   → merges containers
```

The `combiner` becomes especially important for parallel execution. 

---

# 23. `sum()`

```java
double sum();
```

Returns the sum of all elements. 

Example:

```java
double total =
    DoubleStream.of(10.5, 20.5, 30.5)
        .sum();
```

Result:

```text
61.5
```

You can conceptually think:

```java
.reduce(0, Double::sum)
```

but the source specifically warns that floating-point summation isn't exact and `sum()` is allowed to use techniques that improve speed or numerical accuracy. 

### Important floating-point fact

Because these are `double`s:

```java
0.1 + 0.2
```

is not represented exactly as mathematical `0.3`.

Therefore don't assume floating-point summation has exact decimal arithmetic.

---

# 24. `min()`

```java
OptionalDouble min();
```

Returns the minimum value. 

Example:

```java
OptionalDouble min =
    DoubleStream.of(30.5, 10.5, 20.5)
        .min();
```

Result:

```text
OptionalDouble[10.5]
```

Empty stream:

```java
DoubleStream.empty().min()
```

returns:

```text
OptionalDouble.empty()
```

The source also specifies special `NaN` and negative-zero behavior. 

---

# 25. `max()`

```java
OptionalDouble max();
```

Returns the maximum value. 

Example:

```java
OptionalDouble max =
    DoubleStream.of(30.5, 10.5, 20.5)
        .max();
```

Result:

```text
OptionalDouble[30.5]
```

---

# 26. `count()`

```java
long count();
```

Counts the elements. 

Example:

```java
long count =
    DoubleStream.of(10.5, 20.5, 30.5)
        .count();
```

Result:

```text
3
```

Notice the return type:

```java
long
```

not:

```java
int
```

The source contains an interesting optimization detail: an implementation may sometimes determine the count directly from the source without traversing/evaluating all intermediate operations. Therefore, you should **not depend on `peek()` for side effects**. 

---

# 27. `average()`

```java
OptionalDouble average();
```

Returns the arithmetic mean. 

Example:

```java
OptionalDouble avg =
    DoubleStream.of(10, 20, 30)
        .average();
```

Result:

```text
OptionalDouble[20.0]
```

Why `OptionalDouble`?

Because:

```java
DoubleStream.empty().average()
```

has no answer.

---

# 28. `summaryStatistics()`

```java
DoubleSummaryStatistics summaryStatistics();
```

Provides several statistics at once. 

Example:

```java
DoubleSummaryStatistics stats =
    DoubleStream.of(10, 20, 30, 40)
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
Count   = 4
Sum     = 100
Min     = 10
Max     = 40
Average = 25
```

Very useful when you need multiple statistics from the same stream traversal.

---

# 29. `anyMatch()`

```java
boolean anyMatch(DoublePredicate predicate);
```

Answers:

> "Does at least one element satisfy this condition?"



Example:

```java
boolean result =
    DoubleStream.of(10, 20, 30)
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

Once it finds a match, it can stop.

### Classification

```text
Terminal
Short-circuiting
```

---

# 30. `allMatch()`

```java
boolean allMatch(DoublePredicate predicate);
```

Answers:

> "Do all elements satisfy the condition?"



Example:

```java
boolean result =
    DoubleStream.of(10, 20, 30)
        .allMatch(x -> x > 0);
```

Result:

```text
true
```

But:

```java
DoubleStream.of(10, 20, -5, 30)
    .allMatch(x -> x > 0);
```

returns:

```text
false
```

As soon as it finds a failure, it can stop.

### Empty stream

Interestingly:

```java
DoubleStream.empty()
    .allMatch(x -> x > 0);
```

returns:

```text
true
```

The source calls this a **vacuously satisfied** universal condition. 

---

# 31. `noneMatch()`

```java
boolean noneMatch(DoublePredicate predicate);
```

Answers:

> "Does no element satisfy the condition?"



Example:

```java
boolean result =
    DoubleStream.of(10, 20, 30)
        .noneMatch(x -> x < 0);
```

Result:

```text
true
```

Because no element is negative.

---

# 32. The three matching methods

Remember them together:

```text
anyMatch()
    ↓
Does AT LEAST ONE match?

allMatch()
    ↓
Do ALL match?

noneMatch()
    ↓
Does NONE match?
```

Example:

```java
DoubleStream.of(10, 20, 30)
```

| Expression              |  Result |
| ----------------------- | ------: |
| `anyMatch(x -> x > 25)` |  `true` |
| `allMatch(x -> x > 5)`  |  `true` |
| `noneMatch(x -> x < 0)` |  `true` |
| `allMatch(x -> x > 25)` | `false` |

All three are:

```text
Terminal
Short-circuiting
```

---

# 33. `findFirst()`

```java
OptionalDouble findFirst();
```

Returns the first element. 

Example:

```java
OptionalDouble result =
    DoubleStream.of(10, 20, 30)
        .findFirst();
```

Result:

```text
OptionalDouble[10.0]
```

If there is no encounter order, any element may be returned.

### Classification

```text
Terminal
Short-circuiting
```

---

# 34. `findAny()`

```java
OptionalDouble findAny();
```

Returns some element. 

Example:

```java
OptionalDouble result =
    DoubleStream.of(10, 20, 30)
        .findAny();
```

Could return:

```text
10
```

or another element depending on execution characteristics.

This is especially useful with parallel streams because it doesn't require finding the first element.

### Difference

```text
findFirst()
    → first element

findAny()
    → any element
```

If you require a stable first result:

```java
findFirst()
```

If you only need any matching/available element:

```java
findAny()
```

---

# 35. `boxed()`

```java
Stream<Double> boxed();
```

Converts:

```text
DoubleStream
     ↓
Stream<Double>
```



Example:

```java
Stream<Double> result =
    DoubleStream.of(10.5, 20.5, 30.5)
        .boxed();
```

Now primitive values become `Double` objects.

This is useful when an API expects:

```java
Stream<Double>
```

rather than:

```java
DoubleStream
```

---

# 36. `sequential()`

```java
DoubleStream sequential();
```

Makes the stream sequential.

Example:

```java
DoubleStream stream =
    DoubleStream.of(1, 2, 3)
        .parallel()
        .sequential();
```

Now the pipeline executes sequentially.

This method is inherited conceptually from `BaseStream`, but `DoubleStream` overrides it to return `DoubleStream`. 

---

# 37. `parallel()`

```java
DoubleStream parallel();
```

Makes the stream parallel.

Example:

```java
DoubleStream stream =
    DoubleStream.of(1, 2, 3)
        .parallel();
```

Again:

```text
sequential()
     ↓
sequential execution

parallel()
     ↓
parallel execution
```

---

# 38. `iterator()`

```java
PrimitiveIterator.OfDouble iterator();
```

Returns an iterator specialized for primitive `double`. 

Example:

```java
PrimitiveIterator.OfDouble iterator =
    DoubleStream.of(10.5, 20.5, 30.5)
        .iterator();

while (iterator.hasNext()) {
    double value = iterator.nextDouble();
    System.out.println(value);
}
```

Notice:

```java
nextDouble()
```

instead of:

```java
next()
```

This avoids boxing.

---

# 39. `spliterator()`

```java
Spliterator.OfDouble spliterator();
```

Returns a primitive-specialized spliterator. 

This is a lower-level API used heavily by the Stream implementation, particularly for traversal and parallel processing.

Most everyday application code doesn't need to call it directly.

---

# 40. Static factory methods

Now we move from **instance operations** to methods used to **create** a `DoubleStream`.

---

## `DoubleStream.builder()`

```java
DoubleStream.Builder builder();
```

Creates a stream builder. 

Example:

```java
DoubleStream.Builder builder =
    DoubleStream.builder();

builder.add(10.5);
builder.add(20.5);
builder.add(30.5);

DoubleStream stream = builder.build();
```

---

# 41. `DoubleStream.empty()`

```java
DoubleStream.empty();
```

Creates an empty sequential stream. 

Example:

```java
DoubleStream stream = DoubleStream.empty();
```

Contains:

```text
nothing
```

Useful when you need to return a stream but have no elements.

---

# 42. `DoubleStream.of(double)`

```java
DoubleStream.of(10.5);
```

Creates a stream containing one value. 

Example:

```java
DoubleStream stream =
    DoubleStream.of(42.5);
```

Conceptually:

```text
[42.5]
```

---

# 43. `DoubleStream.of(double...)`

```java
DoubleStream.of(10.5, 20.5, 30.5);
```

Creates a stream from the supplied values. 

Example:

```java
DoubleStream stream =
    DoubleStream.of(10.5, 20.5, 30.5);
```

Equivalent conceptually to:

```text
[10.5, 20.5, 30.5]
```

---

# 44. `iterate(seed, function)`

```java
DoubleStream iterate(
    double seed,
    DoubleUnaryOperator f
);
```

Creates an **infinite sequential ordered stream**. 

Example:

```java
DoubleStream.iterate(
    1.0,
    x -> x + 1
)
.limit(5)
.forEach(System.out::println);
```

Result:

```text
1.0
2.0
3.0
4.0
5.0
```

Conceptually:

```text
seed
 ↓
1.0
 ↓ f
2.0
 ↓ f
3.0
 ↓ f
4.0
 ↓ f
...
```

Because it is infinite, you normally combine it with something like:

```java
limit()
```

---

# 45. `iterate(seed, hasNext, next)`

```java
DoubleStream iterate(
    double seed,
    DoublePredicate hasNext,
    DoubleUnaryOperator next
);
```

This is the bounded version of `iterate()`. 

Example:

```java
DoubleStream.iterate(
        1.0,
        x -> x <= 5.0,
        x -> x + 1.0
    )
    .forEach(System.out::println);
```

Result:

```text
1.0
2.0
3.0
4.0
5.0
```

This corresponds conceptually to:

```java
for (
    double x = 1.0;
    x <= 5.0;
    x = x + 1.0
) {
    System.out.println(x);
}
```

### Very useful distinction

Old form:

```java
iterate(seed, next)
```

→ potentially infinite.

New form:

```java
iterate(seed, hasNext, next)
```

→ terminates according to `hasNext`.

---

# 46. `generate()`

```java
DoubleStream generate(DoubleSupplier s);
```

Creates an infinite sequential unordered stream. 

Example:

```java
DoubleStream.generate(Math::random)
    .limit(5)
    .forEach(System.out::println);
```

Could produce:

```text
0.17
0.83
0.42
0.05
0.91
```

Again, it is infinite, so:

```java
.limit(5)
```

is essential if you want it to terminate.

### `iterate()` vs `generate()`

`iterate()` depends on the previous value:

```text
1 → 2 → 3 → 4 → 5
```

`generate()` independently asks the supplier for values:

```text
supplier → value
supplier → value
supplier → value
...
```

---

# 47. `concat()`

```java
DoubleStream concat(
    DoubleStream a,
    DoubleStream b
);
```

Concatenates two streams. 

Example:

```java
DoubleStream first =
    DoubleStream.of(1, 2, 3);

DoubleStream second =
    DoubleStream.of(4, 5, 6);

DoubleStream result =
    DoubleStream.concat(first, second);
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

Think:

```text
A = [1, 2, 3]
B = [4, 5, 6]

concat(A, B)

     ↓

[1, 2, 3, 4, 5, 6]
```

The resulting stream is ordered if both inputs are ordered and parallel if either input is parallel. 

---

# 48. `DoubleStream.Builder`

The nested interface:

```java
DoubleStream.Builder
```

is a mutable builder for constructing a `DoubleStream`. 

It has three important operations.

### `accept()`

```java
void accept(double t);
```

Adds an element:

```java
DoubleStream.Builder builder =
    DoubleStream.builder();

builder.accept(10.5);
builder.accept(20.5);
```

---

### `add()`

```java
Builder add(double t);
```

Adds an element and returns the builder itself. 

Therefore you can chain:

```java
DoubleStream stream =
    DoubleStream.builder()
        .add(10.5)
        .add(20.5)
        .add(30.5)
        .build();
```

---

### `build()`

```java
DoubleStream build();
```

Finishes construction and produces the stream. 

After `build()`:

```java
builder.add(40.5);
```

throws:

```text
IllegalStateException
```

because the builder has transitioned from the building state to the built state.

---

# 49. `DoubleMapMultiConsumer`

The final nested functional interface is:

```java
@FunctionalInterface
interface DoubleMapMultiConsumer
```

Its method is:

```java
void accept(
    double value,
    DoubleConsumer dc
);
```



It exists specifically for:

```java
mapMulti()
```

The idea is:

```text
input double
     ↓
mapper
     ↓
consumer.accept(result1)
consumer.accept(result2)
consumer.accept(result3)
```

For example:

```java
DoubleStream.of(1, 2, 3)
    .mapMulti((value, consumer) -> {
        if (value > 1) {
            consumer.accept(value);
            consumer.accept(value * 10);
        }
    })
    .forEach(System.out::println);
```

Result:

```text
2
20
3
30
```

For `1`, the mapper emits nothing.

That's why `mapMulti` supports:

```text
zero → one → many
```

outputs per input.

---

# 50. Complete method classification

Here's the big picture.

| Method                | Type         | Stateful? | Short-circuit? |
| --------------------- | ------------ | --------- | -------------- |
| `filter()`            | Intermediate | No        | No             |
| `map()`               | Intermediate | No        | No             |
| `mapToObj()`          | Intermediate | No        | No             |
| `mapToInt()`          | Intermediate | No        | No             |
| `mapToLong()`         | Intermediate | No        | No             |
| `flatMap()`           | Intermediate | No        | No             |
| `mapMulti()`          | Intermediate | No        | No             |
| `distinct()`          | Intermediate | Yes       | No             |
| `sorted()`            | Intermediate | Yes       | No             |
| `peek()`              | Intermediate | No        | No             |
| `limit()`             | Intermediate | Yes       | Yes            |
| `skip()`              | Intermediate | Yes       | No             |
| `takeWhile()`         | Intermediate | Yes       | Yes            |
| `dropWhile()`         | Intermediate | Yes       | No             |
| `boxed()`             | Intermediate | No        | No             |
| `forEach()`           | Terminal     | —         | No             |
| `forEachOrdered()`    | Terminal     | —         | No             |
| `toArray()`           | Terminal     | —         | No             |
| `reduce()`            | Terminal     | —         | No             |
| `collect()`           | Terminal     | —         | No             |
| `sum()`               | Terminal     | —         | No             |
| `min()`               | Terminal     | —         | No             |
| `max()`               | Terminal     | —         | No             |
| `count()`             | Terminal     | —         | No             |
| `average()`           | Terminal     | —         | No             |
| `summaryStatistics()` | Terminal     | —         | No             |
| `anyMatch()`          | Terminal     | —         | Yes            |
| `allMatch()`          | Terminal     | —         | Yes            |
| `noneMatch()`         | Terminal     | —         | Yes            |
| `findFirst()`         | Terminal     | —         | Yes            |
| `findAny()`           | Terminal     | —         | Yes            |

---

# 51. The most important type conversions

This is worth memorizing.

Starting with:

```java
DoubleStream
```

you can move to:

```text
                 ┌── mapToInt()  ──→ IntStream
                 │
DoubleStream ────┼── mapToLong() ──→ LongStream
                 │
                 ├── mapToObj()  ──→ Stream<U>
                 │
                 └── boxed()     ──→ Stream<Double>
```

And within `DoubleStream`:

```java
map()
```

means:

```text
double → double
```

while:

```java
mapToInt()
```

means:

```text
double → int
```

and:

```java
mapToLong()
```

means:

```text
double → long
```

and:

```java
mapToObj()
```

means:

```text
double → object
```

This pattern is exactly what you'll see across the primitive stream APIs.

---

# 52. `DoubleStream` vs `Stream<Double>`

This is one of the most important Java Stream concepts.

### `Stream<Double>`

```java
Stream<Double> s =
    Stream.of(10.5, 20.5, 30.5);
```

Elements are:

```text
Double objects
```

### `DoubleStream`

```java
DoubleStream s =
    DoubleStream.of(10.5, 20.5, 30.5);
```

Elements are:

```text
primitive double
```

So:

```java
DoubleStream
    ↓ boxed()
Stream<Double>
```

Example:

```java
Stream<Double> objects =
    DoubleStream.of(10.5, 20.5, 30.5)
        .boxed();
```

The reverse direction is usually done using:

```java
stream.mapToDouble(...)
```

For example:

```java
Stream<Product> products = ...;

DoubleStream prices =
    products.mapToDouble(Product::getPrice);
```

---

# 53. A realistic example

Suppose you have transaction amounts:

```java
DoubleStream transactions =
    DoubleStream.of(
        120.50,
        450.75,
        80.25,
        1000.00,
        450.75,
        25.50
    );
```

You want to:

1. remove duplicates
2. keep transactions above 100
3. sort them
4. calculate the average

You could write:

```java
OptionalDouble average =
    DoubleStream.of(
        120.50,
        450.75,
        80.25,
        1000.00,
        450.75,
        25.50
    )
    .distinct()
    .filter(x -> x > 100)
    .sorted()
    .average();
```

Pipeline:

```text
120.50 ─┐
450.75 ─┤
80.25  ─┤
1000   ─┤
450.75 ─┤
25.50  ─┘
   ↓
distinct()
   ↓
120.50, 450.75, 80.25, 1000, 25.50
   ↓
filter(x > 100)
   ↓
120.50, 450.75, 1000
   ↓
sorted()
   ↓
120.50, 450.75, 1000
   ↓
average()
   ↓
OptionalDouble
```

---

# 54. A very useful example with `mapToDouble()`

In real applications, you'll often start with an object stream and convert it into a `DoubleStream`.

For example:

```java
class Product {
    String name;
    double price;

    double getPrice() {
        return price;
    }
}
```

Suppose:

```java
List<Product> products = ...;
```

Then:

```java
double total =
    products.stream()
        .filter(p -> p.getPrice() > 100)
        .mapToDouble(Product::getPrice)
        .sum();
```

This is a very common pattern:

```text
Stream<Product>
      ↓
filter()
      ↓
mapToDouble()
      ↓
DoubleStream
      ↓
sum()
      ↓
double
```

The JDK's own documentation uses essentially this pattern when calculating the total weight of selected widgets. 

---

# 55. Short-circuiting: very important

These operations can stop before consuming the entire stream:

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
    DoubleStream.of(10, 20, 30, 40, 50)
        .anyMatch(x -> x > 25);
```

Once `30` is found:

```text
10 → false
20 → false
30 → true  ← STOP
40
50
```

The remaining elements don't need to be evaluated.

---

# 56. Stateful vs stateless

### Stateless

Each element can be processed independently:

```text
filter
map
mapToInt
mapToLong
mapToObj
flatMap
mapMulti
peek
```

For example:

```java
.map(x -> x * 2)
```

doesn't need to remember previous elements.

---

### Stateful

The operation needs information about multiple elements:

```text
distinct
sorted
limit
skip
takeWhile
dropWhile
```

For example:

```java
.sorted()
```

can't generally determine the final first element until it has considered the relevant input.

---

# 57. The `OptionalDouble` pattern

You'll see this frequently:

```java
min()
max()
average()
reduce()
findFirst()
findAny()
```

return:

```java
OptionalDouble
```

instead of:

```java
double
```

because the stream may be empty.

Example:

```java
OptionalDouble result =
    DoubleStream.empty().max();
```

Then:

```java
if (result.isPresent()) {
    System.out.println(result.getAsDouble());
}
```

Or:

```java
double value =
    DoubleStream.empty()
        .average()
        .orElse(0.0);
```

This is safer than pretending an empty stream has a meaningful numeric value.

---

# 58. One particularly important `double` issue

With integers, arithmetic is generally straightforward:

```java
IntStream.of(1, 2, 3).sum();
```

With `double`, floating-point arithmetic has special behavior.

The source specifically notes that:

* floating-point summation isn't exact,
* the order of additions can affect the result,
* `sum()` may use compensated summation or another technique,
* `NaN` produces `NaN`,
* infinities can produce infinity or `NaN`,
* even all-finite values can potentially overflow during intermediate calculations. 

So don't treat:

```java
DoubleStream.sum()
```

as exact decimal arithmetic.

For money, for example, `BigDecimal` is often more appropriate than `double`.

---

# 59. The complete `DoubleStream` map

You can memorize the API using this diagram:

```text
                    DoubleStream
                         │
       ┌─────────────────┼──────────────────┐
       │                 │                  │
   transform          filter            flatten
       │                 │                  │
   ┌───┼────┐            │              flatMap
   │   │    │            │              mapMulti
 map  ...    │            │
             │            │
      mapToObj             │
      mapToInt             │
      mapToLong            │
                         │
                    intermediate
                    operations
                         │
          ┌──────────────┼──────────────┐
          │              │              │
       distinct        sorted        limit/skip
          │
          │
       terminal
          │
 ┌────────┼───────────────────────────────┐
 │        │         │         │           │
sum      min       max      average     count
 │
 ├── reduce
 ├── collect
 ├── toArray
 ├── forEach
 ├── anyMatch
 ├── allMatch
 ├── noneMatch
 ├── findFirst
 └── findAny
```

---

# 60. What you should remember for interviews/exams

If someone asks you about `DoubleStream`, the key points are:

### 1. What is it?

```java
DoubleStream
```

is the primitive `double` specialization of `Stream`.

### 2. Why does it exist?

To process primitive `double` values without the normal `Double` boxing overhead.

### 3. Transformation

```java
map()
```

means:

```text
double → double
```

### 4. Convert to other primitive streams

```java
mapToInt()   → IntStream
mapToLong()  → LongStream
```

### 5. Convert to objects

```java
mapToObj()  → Stream<U>
boxed()     → Stream<Double>
```

### 6. One-to-many transformation

```java
flatMap()
mapMulti()
```

### 7. Remove duplicates / sort

```java
distinct()
sorted()
```

### 8. Control how many elements are processed

```java
limit()
skip()
takeWhile()
dropWhile()
```

### 9. Numeric aggregation

```java
sum()
min()
max()
average()
count()
summaryStatistics()
```

### 10. Reduction

```java
reduce()
collect()
```

### 11. Matching

```java
anyMatch()
allMatch()
noneMatch()
```

### 12. Finding

```java
findFirst()
findAny()
```

### 13. Convert back to object stream

```java
boxed()
```

### 14. Create streams

```java
DoubleStream.of(...)
DoubleStream.empty()
DoubleStream.iterate(...)
DoubleStream.generate(...)
DoubleStream.concat(...)
DoubleStream.builder()
```

---

## Final comparison: the three primitive streams

Now that you've gone through `IntStream`, `LongStream`, and `DoubleStream`, the pattern should be very clear:

| Operation         | `IntStream`       | `LongStream`                         | `DoubleStream`    |
| ----------------- | ----------------- | ------------------------------------ | ----------------- |
| Primitive type    | `int`             | `long`                               | `double`          |
| Object equivalent | `Stream<Integer>` | `Stream<Long>`                       | `Stream<Double>`  |
| `map()`           | `int → int`       | `long → long`                        | `double → double` |
| To object         | `mapToObj()`      | `mapToObj()`                         | `mapToObj()`      |
| To int            | `mapToObj`/etc.   | `mapToInt()`                         | `mapToInt()`      |
| To long           | `mapToLong()`     | —                                    | `mapToLong()`     |
| To double         | `mapToDouble()`   | `asDoubleStream()` / `mapToDouble()` | —                 |
| `sum()`           | `int`             | `long`                               | `double`          |
| `min()`           | `OptionalInt`     | `OptionalLong`                       | `OptionalDouble`  |
| `max()`           | `OptionalInt`     | `OptionalLong`                       | `OptionalDouble`  |
| `average()`       | `OptionalDouble`  | `OptionalDouble`                     | `OptionalDouble`  |
| Array             | `int[]`           | `long[]`                             | `double[]`        |
| Box               | `Stream<Integer>` | `Stream<Long>`                       | `Stream<Double>`  |

The **design pattern is almost identical**; the major difference is the primitive type and the numeric-specific conversion/aggregation methods.

And the biggest practical pattern to internalize is:

```java
objects.stream()
       .mapToDouble(Object::someDoubleValue)
       .filter(...)
       .map(...)
       .sorted()
       .sum();
```

That pattern appears constantly in real Java code.
