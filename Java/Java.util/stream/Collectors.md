Absolutely. This file is **`java.util.stream.Collectors`** — the utility class that gives you the **ready-made `Collector` implementations** you use with `Stream.collect()`.

You just learned `Collector<T, A, R>`. Now think of the relationship as:

```text
Collector
   ↓
"How should I accumulate?"

Collectors
   ↓
"Here are many ready-made ways to accumulate."
```

The source describes `Collectors` as implementations of `Collector` for common reduction tasks such as collecting into collections, grouping, partitioning, joining, summarizing, and mapping. 

---

# 1. What is `Collectors`?

Declaration:

```java
public final class Collectors
```

It is a **utility class**.

You normally don't create an object of it:

```java
new Collectors(); // ❌
```

Instead, you call static methods:

```java
Collectors.toList()
Collectors.toSet()
Collectors.joining()
Collectors.groupingBy(...)
Collectors.partitioningBy(...)
Collectors.toMap(...)
Collectors.summingInt(...)
```

The constructor is private:

```java
private Collectors() { }
```



So remember:

> **`Collectors` is a factory/toolbox for creating `Collector` objects.**

---

# 2. Where does `Collectors` fit?

You already learned this:

```java
Stream<T>
    |
    | collect(...)
    ↓
Collector<T, A, R>
    |
    ↓
R
```

Now:

```java
Stream<T>
    |
    | collect(...)
    ↓
Collectors.someMethod()
    |
    ↓
Collector<T, A, R>
    |
    ↓
R
```

Example:

```java
List<String> names =
    people.stream()
          .map(Person::getName)
          .collect(Collectors.toList());
```

Here:

```text
people
   ↓
Stream<Person>
   ↓
map(...)
   ↓
Stream<String>
   ↓
Collectors.toList()
   ↓
Collector<String, ?, List<String>>
   ↓
collect(...)
   ↓
List<String>
```

The source gives essentially this `toList()` usage as its first example. 

---

# 3. The most important `Collectors` methods

There are many methods in this class, so instead of memorizing them randomly, group them by purpose.

| Category            | Methods                                                                      |
| ------------------- | ---------------------------------------------------------------------------- |
| Collection          | `toCollection`, `toList`, `toUnmodifiableList`, `toSet`, `toUnmodifiableSet` |
| String              | `joining`                                                                    |
| Transformation      | `mapping`, `flatMapping`, `filtering`, `collectingAndThen`                   |
| Counting            | `counting`                                                                   |
| Min/max             | `minBy`, `maxBy`                                                             |
| Summation           | `summingInt`, `summingLong`, `summingDouble`                                 |
| Average             | `averagingInt`, `averagingLong`, `averagingDouble`                           |
| Reduction           | `reducing(...)`                                                              |
| Statistics          | `summarizingInt`, `summarizingLong`, `summarizingDouble`                     |
| Grouping            | `groupingBy(...)`                                                            |
| Concurrent grouping | `groupingByConcurrent(...)`                                                  |
| Partitioning        | `partitioningBy(...)`                                                        |
| Map                 | `toMap(...)`, `toUnmodifiableMap(...)`                                       |
| Concurrent Map      | `toConcurrentMap(...)`                                                       |
| Multiple results    | `teeing(...)`                                                                |

This organization is much easier to remember.

---

# 4. `toList()`

Signature:

```java
public static <T>
Collector<T, ?, List<T>> toList()
```



This is probably the Collector you'll use most often.

Example:

```java
List<String> names =
    Stream.of("Alice", "Bob", "Charlie")
          .collect(Collectors.toList());
```

Result:

```text
[Alice, Bob, Charlie]
```

It collects elements into a `List` in **encounter order**.

### Important caveat

The source specifically says there are **no guarantees about the returned List's**:

* implementation type
* mutability
* serializability
* thread-safety



So don't write code that assumes:

```java
ArrayList<String> list =
    stream.collect(Collectors.toList()); // ❌
```

Use:

```java
List<String> list =
    stream.collect(Collectors.toList()); // ✅
```

---

# 5. `toUnmodifiableList()`

Signature:

```java
public static <T>
Collector<T, ?, List<T>> toUnmodifiableList()
```



Example:

```java
List<String> names =
    Stream.of("Alice", "Bob", "Charlie")
          .collect(Collectors.toUnmodifiableList());
```

The resulting list cannot be modified.

```java
names.add("David"); // ❌ UnsupportedOperationException
```

It also **doesn't allow null values**; encountering a null causes `NullPointerException`. 

### Difference

```java
Collectors.toList()
```

vs

```java
Collectors.toUnmodifiableList()
```

|                      | `toList()`          | `toUnmodifiableList()` |
| -------------------- | ------------------- | ---------------------- |
| List                 | Yes                 | Yes                    |
| Encounter order      | Yes                 | Yes                    |
| Modifiable guarantee | No guarantee        | No                     |
| Nulls                | Generally permitted | ❌                      |
| Unmodifiable         | Not guaranteed      | ✅                      |

---

# 6. `toSet()`

Signature:

```java
public static <T>
Collector<T, ?, Set<T>> toSet()
```



Example:

```java
Set<String> names =
    Stream.of("Alice", "Bob", "Alice", "Charlie")
          .collect(Collectors.toSet());
```

Result conceptually:

```text
[Alice, Bob, Charlie]
```

Duplicates disappear.

The Collector is explicitly **UNORDERED**. 

So don't depend on:

```text
Alice → Bob → Charlie
```

being the iteration order.

---

# 7. `toUnmodifiableSet()`

```java
public static <T>
Collector<T, ?, Set<T>> toUnmodifiableSet()
```



Example:

```java
Set<String> names =
    Stream.of("Alice", "Bob", "Alice")
          .collect(Collectors.toUnmodifiableSet());
```

Result:

```text
[Alice, Bob]
```

Properties:

* removes duplicates
* unordered
* unmodifiable
* doesn't allow nulls

If duplicates exist, an arbitrary duplicate is preserved because the result is a Set. 

---

# 8. `toCollection()`

Signature:

```java
public static <T, C extends Collection<T>>
Collector<T, ?, C> toCollection(
    Supplier<C> collectionFactory)
```



This is useful when you want to **control the exact Collection implementation**.

For example:

```java
TreeSet<String> names =
    Stream.of("Charlie", "Alice", "Bob")
          .collect(
              Collectors.toCollection(TreeSet::new)
          );
```

Result:

```text
[Alice, Bob, Charlie]
```

because `TreeSet` sorts its elements.

Another:

```java
LinkedList<String> list =
    stream.collect(
        Collectors.toCollection(LinkedList::new)
    );
```

### Mental model

```text
toList()
    → give me a List

toSet()
    → give me a Set

toCollection(TreeSet::new)
    → give me THIS Collection implementation
```

---

# 9. `joining()`

There are three overloads.

## No arguments

```java
Collectors.joining()
```

Example:

```java
String result =
    Stream.of("Java", "Streams", "are", "powerful")
          .collect(Collectors.joining());
```

Result:

```text
JavaStreamsarepowerful
```

The source says it concatenates input elements in encounter order. 

---

# 10. `joining(delimiter)`

```java
Collectors.joining(", ")
```

Example:

```java
String result =
    Stream.of("Java", "Python", "Go")
          .collect(Collectors.joining(", "));
```

Result:

```text
Java, Python, Go
```

This is extremely common.

---

# 11. `joining(delimiter, prefix, suffix)`

Signature:

```java
Collectors.joining(
    delimiter,
    prefix,
    suffix
)
```

Example:

```java
String result =
    Stream.of("Java", "Python", "Go")
          .collect(
              Collectors.joining(", ", "[", "]")
          );
```

Result:

```text
[Java, Python, Go]
```

Conceptually:

```text
prefix
  ↓
[
Java
delimiter → ", "
Python
delimiter → ", "
Go
suffix
]
```

The source implements this using `StringJoiner`. 

---

# 12. `mapping()`

This is one of the **most important advanced Collectors methods**.

Signature:

```java
public static <T, U, A, R>
Collector<T, ?, R> mapping(
    Function<? super T, ? extends U> mapper,
    Collector<? super U, A, R> downstream)
```



Think:

```text
T
 ↓
mapper
 ↓
U
 ↓
downstream Collector
 ↓
R
```

Example:

```java
Map<String, Set<String>> lastNamesByCity =
    people.stream()
          .collect(
              Collectors.groupingBy(
                  Person::getCity,
                  Collectors.mapping(
                      Person::getLastName,
                      Collectors.toSet()
                  )
              )
          );
```

Suppose:

```text
Alice → Hyderabad → Sharma
Bob   → Hyderabad → Kumar
John  → Chennai    → Rao
```

Result:

```text
Hyderabad → [Sharma, Kumar]
Chennai   → [Rao]
```

The important concept is:

> **`mapping()` transforms each element before sending it to another Collector.**

---

# 13. `flatMapping()`

Signature:

```java
Collector<T, ?, R> flatMapping(
    Function<? super T, ? extends Stream<? extends U>> mapper,
    Collector<? super U, A, R> downstream)
```



Think:

```text
T
 ↓
one element
 ↓
Stream<U>
 ↓
flatten
 ↓
downstream Collector
```

Example:

```java
Map<String, Set<LineItem>> itemsByCustomer =
    orders.stream()
          .collect(
              Collectors.groupingBy(
                  Order::getCustomerName,
                  Collectors.flatMapping(
                      order -> order.getLineItems().stream(),
                      Collectors.toSet()
                  )
              )
          );
```

The source specifically gives this style of `Order → line items → Set` example. 

### Difference

```text
mapping()
    T → U

flatMapping()
    T → Stream<U> → U, U, U...
```

---

# 14. `filtering()`

Signature:

```java
Collector<T, ?, R> filtering(
    Predicate<? super T> predicate,
    Collector<? super T, A, R> downstream)
```



This filters elements **inside a downstream Collector**.

Example:

```java
Map<String, Set<Employee>> result =
    employees.stream()
             .collect(
                 Collectors.groupingBy(
                     Employee::getDepartment,
                     Collectors.filtering(
                         e -> e.getSalary() > 2000,
                         Collectors.toSet()
                     )
                 )
             );
```

---

# 15. `filter()` vs `Collectors.filtering()`

This is a very important distinction.

Suppose:

```text
Engineering → low-paid employees only
HR → no high-paid employees
```

Using:

```java
employees.stream()
         .filter(e -> e.getSalary() > 2000)
         .collect(
             Collectors.groupingBy(Employee::getDepartment)
         );
```

If HR has no qualifying employees:

```text
HR
```

may not appear in the map at all.

But:

```java
employees.stream()
         .collect(
             Collectors.groupingBy(
                 Employee::getDepartment,
                 Collectors.filtering(
                     e -> e.getSalary() > 2000,
                     Collectors.toSet()
                 )
             )
         );
```

can produce:

```text
Engineering → [employees]
HR          → []
```

The source explicitly calls out this distinction. 

### Remember

```text
stream.filter()
    → removes elements BEFORE grouping

Collectors.filtering()
    → filters WITHIN the downstream collection
```

---

# 16. `collectingAndThen()`

Signature:

```java
public static<T,A,R,RR>
Collector<T,A,RR> collectingAndThen(
    Collector<T,A,R> downstream,
    Function<R,RR> finisher)
```



Mental model:

```text
Stream
  ↓
downstream Collector
  ↓
R
  ↓
extra finisher
  ↓
RR
```

Example:

```java
List<String> result =
    people.stream()
          .collect(
              Collectors.collectingAndThen(
                  Collectors.toList(),
                  Collections::unmodifiableList
              )
          );
```

Conceptually:

```text
Stream<String>
     ↓
toList()
     ↓
List<String>
     ↓
unmodifiableList()
     ↓
unmodifiable List
```

The source gives essentially this example. 

### Difference from `toUnmodifiableList()`

If you simply need an unmodifiable list:

```java
Collectors.toUnmodifiableList()
```

is clearer.

`collectingAndThen()` is useful when you need **your own final transformation**.

---

# 17. `counting()`

```java
Collectors.counting()
```

Returns:

```java
Collector<T, ?, Long>
```



Example:

```java
long count =
    Stream.of("A", "B", "C")
          .collect(Collectors.counting());
```

Result:

```text
3
```

Usually, if you're just counting the whole stream:

```java
stream.count()
```

is simpler.

But `counting()` becomes very useful as a **downstream Collector**.

Example:

```java
Map<String, Long> countByDepartment =
    employees.stream()
             .collect(
                 Collectors.groupingBy(
                     Employee::getDepartment,
                     Collectors.counting()
                 )
             );
```

Result:

```text
Engineering → 10
HR          → 4
Sales       → 7
```

---

# 18. `minBy()`

```java
Collectors.minBy(comparator)
```

Signature:

```java
Collector<T, ?, Optional<T>>
```



Example:

```java
Optional<Employee> youngest =
    employees.stream()
             .collect(
                 Collectors.minBy(
                     Comparator.comparing(Employee::getAge)
                 )
             );
```

It returns:

```java
Optional<Employee>
```

because there may be no elements.

---

# 19. `maxBy()`

```java
Collectors.maxBy(comparator)
```



Example:

```java
Optional<Employee> highestPaid =
    employees.stream()
             .collect(
                 Collectors.maxBy(
                     Comparator.comparing(Employee::getSalary)
                 )
             );
```

Again:

```text
Optional<Employee>
```

because the input could be empty.

---

# 20. `summingInt()`

Signature:

```java
Collector<T, ?, Integer>
summingInt(ToIntFunction<? super T> mapper)
```



Example:

```java
int totalSalary =
    employees.stream()
             .collect(
                 Collectors.summingInt(Employee::getSalary)
             );
```

Conceptually:

```text
Employee
   ↓
getSalary()
   ↓
int
   ↓
sum
```

This is especially useful inside `groupingBy`.

```java
Map<String, Integer> salaryByDepartment =
    employees.stream()
             .collect(
                 Collectors.groupingBy(
                     Employee::getDepartment,
                     Collectors.summingInt(Employee::getSalary)
                 )
             );
```

The source itself gives this pattern. 

---

# 21. `summingLong()`

```java
Collectors.summingLong(ToLongFunction<T>)
```

returns:

```java
Collector<T, ?, Long>
```



Example:

```java
long totalRevenue =
    transactions.stream()
                .collect(
                    Collectors.summingLong(
                        Transaction::getAmount
                    )
                );
```

Use this when the property being summed is `long`.

---

# 22. `summingDouble()`

```java
Collectors.summingDouble(ToDoubleFunction<T>)
```

returns:

```java
Collector<T, ?, Double>
```



Example:

```java
double totalWeight =
    products.stream()
            .collect(
                Collectors.summingDouble(
                    Product::getWeight
                )
            );
```

### Floating-point warning

Double addition can accumulate rounding errors, and the result can depend on accumulation order. The source explicitly documents this. 

---

# 23. `averagingInt()`

```java
Collectors.averagingInt(...)
```

returns:

```java
Collector<T, ?, Double>
```



Example:

```java
double averageAge =
    employees.stream()
             .collect(
                 Collectors.averagingInt(Employee::getAge)
             );
```

Notice:

```text
input property → int
result → Double
```

---

# 24. `averagingLong()`

```java
Collectors.averagingLong(...)
```

returns:

```java
Double
```



Example:

```java
double averageSalary =
    employees.stream()
             .collect(
                 Collectors.averagingLong(
                     Employee::getSalary
                 )
             );
```

---

# 25. `averagingDouble()`

```java
Collectors.averagingDouble(...)
```

returns:

```java
Double
```



Example:

```java
double averageWeight =
    products.stream()
            .collect(
                Collectors.averagingDouble(
                    Product::getWeight
                )
            );
```

The source notes the same floating-point considerations as `summingDouble()`. 

---

# 26. Summing vs averaging

Easy table:

| Method              | Input mapper | Result    |
| ------------------- | ------------ | --------- |
| `summingInt()`      | `int`        | `Integer` |
| `summingLong()`     | `long`       | `Long`    |
| `summingDouble()`   | `double`     | `Double`  |
| `averagingInt()`    | `int`        | `Double`  |
| `averagingLong()`   | `long`       | `Double`  |
| `averagingDouble()` | `double`     | `Double`  |

---

# 27. `reducing()`

There are **three overloads**.

This is an advanced area, but very important.

---

## `reducing(identity, op)`

```java
Collectors.reducing(
    identity,
    BinaryOperator<T>
)
```

Signature:

```java
Collector<T, ?, T>
```



Example:

```java
int total =
    Stream.of(10, 20, 30)
          .collect(
              Collectors.reducing(
                  0,
                  Integer::sum
              )
          );
```

Result:

```text
60
```

Conceptually:

```text
identity = 0

0 + 10 = 10
10 + 20 = 30
30 + 30 = 60
```

The source notes that for a simple stream reduction, `Stream.reduce()` is generally preferable; Collector `reducing()` is particularly useful as a downstream Collector. 

---

# 28. `reducing(BinaryOperator)`

```java
Collectors.reducing(BinaryOperator<T>)
```

returns:

```java
Collector<T, ?, Optional<T>>
```



Example:

```java
Optional<Integer> max =
    numbers.stream()
           .collect(
               Collectors.reducing(
                   Integer::max
               )
           );
```

Why `Optional`?

Because:

```text
empty stream
    ↓
no value
```

---

# 29. `reducing(identity, mapper, op)`

This is the map-reduce version.

Signature:

```java
Collectors.reducing(
    identity,
    mapper,
    op
)
```



Example:

```java
int totalSalary =
    employees.stream()
             .collect(
                 Collectors.reducing(
                     0,
                     Employee::getSalary,
                     Integer::sum
                 )
             );
```

Conceptually:

```text
Employee
   ↓
getSalary()
   ↓
salary
   ↓
sum
```

Again, the source recommends ordinary `Stream.map()` + `reduce()` for simple stream-wide map-reduce, while this Collector form is particularly useful downstream of grouping/partitioning. 

---

# 30. `groupingBy()` — one of the most important methods

This is probably the **most important advanced Collector**.

Basic signature:

```java
groupingBy(
    Function<? super T, ? extends K> classifier
)
```

returns:

```java
Collector<T, ?, Map<K, List<T>>>
```



Example:

```java
Map<String, List<Employee>> byDepartment =
    employees.stream()
             .collect(
                 Collectors.groupingBy(
                     Employee::getDepartment
                 )
             );
```

Suppose:

```text
Alice → Engineering
Bob   → HR
John  → Engineering
Mary  → Sales
```

Result conceptually:

```text
Engineering → [Alice, John]
HR          → [Bob]
Sales       → [Mary]
```

### Mental model

```text
Employee
   ↓
classifier
   ↓
department
   ↓
group
```

So:

```text
groupingBy(Employee::getDepartment)
```

means:

> "Create one group for every department."

---

# 31. `groupingBy(classifier, downstream)`

This is where Collectors become really powerful.

Signature:

```java
groupingBy(
    classifier,
    downstream
)
```

returns:

```java
Map<K, D>
```



Example:

```java
Map<String, Integer> salaryByDepartment =
    employees.stream()
             .collect(
                 Collectors.groupingBy(
                     Employee::getDepartment,
                     Collectors.summingInt(
                         Employee::getSalary
                     )
                 )
             );
```

Now:

```text
Employees
    ↓
group by department
    ↓
each department gets its own group
    ↓
summingInt()
    ↓
department → total salary
```

Result:

```text
Engineering → 250000
HR          → 90000
Sales       → 180000
```

---

# 32. `groupingBy()` with `mapping()`

Another very common combination:

```java
Map<String, Set<String>> lastNamesByCity =
    people.stream()
          .collect(
              Collectors.groupingBy(
                  Person::getCity,
                  Collectors.mapping(
                      Person::getLastName,
                      Collectors.toSet()
                  )
              )
          );
```

The source gives essentially this exact pattern. 

Read it from inside out:

```text
toSet()
```

means:

> collect values into a Set.

Then:

```text
mapping(Person::getLastName, toSet())
```

means:

> take last names and put them into the Set.

Then:

```text
groupingBy(Person::getCity, ...)
```

means:

> do that separately for each city.

This nesting pattern is fundamental to advanced Stream programming.

---

# 33. `groupingBy(classifier, mapFactory, downstream)`

Third overload:

```java
groupingBy(
    classifier,
    mapFactory,
    downstream
)
```



Why do we need `mapFactory`?

To control the type of Map.

Example:

```java
Map<String, Set<String>> result =
    people.stream()
          .collect(
              Collectors.groupingBy(
                  Person::getCity,
                  TreeMap::new,
                  Collectors.mapping(
                      Person::getLastName,
                      Collectors.toSet()
                  )
              )
          );
```

Now the resulting map is created using:

```java
TreeMap::new
```

so keys can be ordered according to `TreeMap`.

---

# 34. `groupingBy()` vs `groupingByConcurrent()`

This distinction matters when using parallel streams.

### `groupingBy()`

```java
Map<K, ...>
```

Not concurrent.

The source notes that merging partial maps can be expensive in parallel pipelines. 

### `groupingByConcurrent()`

```java
ConcurrentMap<K, ...>
```

Designed for concurrent collection.

Example:

```java
ConcurrentMap<String, List<Employee>> result =
    employees.parallelStream()
             .collect(
                 Collectors.groupingByConcurrent(
                     Employee::getDepartment
                 )
             );
```

The source identifies these Collectors as **CONCURRENT** and **UNORDERED**. 

---

# 35. `groupingByConcurrent()`

Basic form:

```java
groupingByConcurrent(classifier)
```

returns:

```java
ConcurrentMap<K, List<T>>
```



There are also versions with downstream Collector:

```java
groupingByConcurrent(
    classifier,
    downstream
)
```

and:

```java
groupingByConcurrent(
    classifier,
    mapFactory,
    downstream
)
```



Conceptually:

```text
groupingBy
    → Map

groupingByConcurrent
    → ConcurrentMap
```

---

# 36. `partitioningBy()`

Partitioning is different from grouping.

Signature:

```java
partitioningBy(Predicate<T>)
```

returns:

```java
Map<Boolean, List<T>>
```



Example:

```java
Map<Boolean, List<Employee>> result =
    employees.stream()
             .collect(
                 Collectors.partitioningBy(
                     e -> e.getSalary() >= 50000
                 )
             );
```

Result:

```text
true  → employees earning >= 50000
false → employees earning < 50000
```

---

# 37. Why `partitioningBy()` is special

With grouping:

```text
many possible keys
```

For example:

```text
Engineering
HR
Sales
Marketing
...
```

With partitioning:

```text
exactly two categories
```

```text
true
false
```

The source explicitly says the resulting Map always contains mappings for **both `false` and `true`**. 

Even if one partition is empty:

```text
true  → [A, B, C]
false → []
```

---

# 38. `partitioningBy(predicate, downstream)`

You can provide a downstream Collector.

Example:

```java
Map<Boolean, Long> result =
    employees.stream()
             .collect(
                 Collectors.partitioningBy(
                     e -> e.getSalary() >= 50000,
                     Collectors.counting()
                 )
             );
```

Result:

```text
true  → 25
false → 10
```

The source provides the general form:

```java
partitioningBy(predicate, downstream)
```

returning `Map<Boolean, D>`. 

---

# 39. `toMap(keyMapper, valueMapper)`

Very important.

Signature:

```java
toMap(
    keyMapper,
    valueMapper
)
```

returns:

```java
Map<K, U>
```



Example:

```java
Map<String, Integer> salaryByName =
    employees.stream()
             .collect(
                 Collectors.toMap(
                     Employee::getName,
                     Employee::getSalary
                 )
             );
```

Conceptually:

```text
Employee
   ├── getName()   → key
   └── getSalary() → value
```

Result:

```text
Alice → 80000
Bob   → 70000
John  → 90000
```

---

# 40. Very important: duplicate keys

Suppose:

```text
Alice → 80000
Alice → 90000
```

Then:

```java
Collectors.toMap(
    Employee::getName,
    Employee::getSalary
)
```

throws:

```text
IllegalStateException
```

The source explicitly states that duplicate mapped keys cause `IllegalStateException`. 

This is a very common interview question.

---

# 41. `toMap(keyMapper, valueMapper, mergeFunction)`

If duplicate keys are possible, provide a merge function.

```java
Map<String, Integer> salaryByName =
    employees.stream()
             .collect(
                 Collectors.toMap(
                     Employee::getName,
                     Employee::getSalary,
                     Integer::max
                 )
             );
```

Now:

```text
Alice → 80000
Alice → 90000
```

becomes:

```text
Alice → 90000
```

The source explains that the merge function resolves collisions between values associated with the same key. 

---

# 42. Custom merge logic

You aren't limited to `Integer::max`.

Example:

```java
Map<String, String> phoneBook =
    people.stream()
          .collect(
              Collectors.toMap(
                  Person::getName,
                  Person::getAddress,
                  (a, b) -> a + ", " + b
              )
          );
```

If:

```text
Alice → Hyderabad
Alice → Chennai
```

then:

```text
Alice → Hyderabad, Chennai
```

The source gives this kind of duplicate-name phone-book example. 

---

# 43. `toMap(..., mapFactory)`

There is also:

```java
toMap(
    keyMapper,
    valueMapper,
    mergeFunction,
    mapFactory
)
```



This allows you to control the Map implementation.

Example:

```java
TreeMap<String, Integer> result =
    employees.stream()
             .collect(
                 Collectors.toMap(
                     Employee::getName,
                     Employee::getSalary,
                     Integer::max,
                     TreeMap::new
                 )
             );
```

So:

```text
toMap(...)
    → default Map implementation

toMap(..., TreeMap::new)
    → TreeMap
```

---

# 44. `toUnmodifiableMap()`

There are two forms:

```java
toUnmodifiableMap(keyMapper, valueMapper)
```

and:

```java
toUnmodifiableMap(
    keyMapper,
    valueMapper,
    mergeFunction
)
```

 

Example:

```java
Map<String, Integer> result =
    employees.stream()
             .collect(
                 Collectors.toUnmodifiableMap(
                     Employee::getName,
                     Employee::getSalary
                 )
             );
```

Properties:

* unmodifiable
* duplicate keys require handling
* null keys/values aren't allowed

The source explicitly documents the null restriction. 

---

# 45. `toConcurrentMap()`

This is the concurrent equivalent of `toMap()`.

Basic:

```java
toConcurrentMap(keyMapper, valueMapper)
```

returns:

```java
ConcurrentMap<K,U>
```



Example:

```java
ConcurrentMap<String, Integer> result =
    employees.parallelStream()
             .collect(
                 Collectors.toConcurrentMap(
                     Employee::getName,
                     Employee::getSalary
                 )
             );
```

The Collector is:

```text
CONCURRENT
UNORDERED
```

according to the source. 

There are also merge-function and map-factory overloads. 

---

# 46. `summarizingInt()`

This is extremely useful when you need **multiple statistics at once**.

```java
Collectors.summarizingInt(mapper)
```

returns:

```java
IntSummaryStatistics
```



Example:

```java
IntSummaryStatistics stats =
    employees.stream()
             .collect(
                 Collectors.summarizingInt(
                     Employee::getAge
                 )
             );
```

Now you can ask:

```java
stats.getCount();
stats.getSum();
stats.getMin();
stats.getMax();
stats.getAverage();
```

Instead of separately calculating:

```text
count
sum
min
max
average
```

you get them together.

---

# 47. `summarizingLong()`

```java
Collectors.summarizingLong(...)
```

returns:

```java
LongSummaryStatistics
```



Example:

```java
LongSummaryStatistics stats =
    transactions.stream()
                .collect(
                    Collectors.summarizingLong(
                        Transaction::getAmount
                    )
                );
```

---

# 48. `summarizingDouble()`

```java
Collectors.summarizingDouble(...)
```

returns:

```java
DoubleSummaryStatistics
```



Example:

```java
DoubleSummaryStatistics stats =
    products.stream()
            .collect(
                Collectors.summarizingDouble(
                    Product::getPrice
                )
            );
```

---

# 49. Summary statistics

This is the easiest way to remember:

```text
summarizingInt()
       ↓
IntSummaryStatistics

summarizingLong()
       ↓
LongSummaryStatistics

summarizingDouble()
       ↓
DoubleSummaryStatistics
```

And each gives you approximately:

```text
count
sum
min
max
average
```

---

# 50. `teeing()` — very powerful

This is one of the newer and more advanced Collectors.

Signature:

```java
public static <T, R1, R2, R>
Collector<T, ?, R> teeing(
    Collector<? super T, ?, R1> downstream1,
    Collector<? super T, ?, R2> downstream2,
    BiFunction<? super R1, ? super R2, R> merger
)
```



Mental model:

```text
                 Stream<T>
                    │
              ┌─────┴─────┐
              ▼           ▼
        Collector 1   Collector 2
              │           │
              ▼           ▼
             R1          R2
              \           /
               \         /
                 merger
                    │
                    ▼
                    R
```

So:

> **Process the same stream with two Collectors, then combine their results.**

---

# 51. `teeing()` example

Suppose we want both:

```text
minimum salary
maximum salary
```

We could do:

```java
record SalaryRange(
    int min,
    int max
) {}
```

Then:

```java
SalaryRange result =
    employees.stream()
             .collect(
                 Collectors.teeing(
                     Collectors.summingInt(Employee::getSalary),
                     Collectors.counting(),
                     (sum, count) ->
                         new SalaryRange(
                             (int)(sum / count),
                             0
                         )
                 )
             );
```

That's just an illustration of the mechanism.

A more natural use is calculating two independent values:

```java
record Stats(
    Optional<Employee> youngest,
    Optional<Employee> oldest
) {}
```

Then:

```java
Stats stats =
    employees.stream()
             .collect(
                 Collectors.teeing(
                     Collectors.minBy(
                         Comparator.comparing(Employee::getAge)
                     ),
                     Collectors.maxBy(
                         Comparator.comparing(Employee::getAge)
                     ),
                     Stats::new
                 )
             );
```

Now the same stream is processed by both collectors:

```text
                employees
                    │
             ┌──────┴──────┐
             ▼             ▼
          minBy()        maxBy()
             │             │
             ▼             ▼
        youngest        oldest
             \             /
              \           /
               Stats::new
                   │
                   ▼
                 Stats
```

The source says each element is processed by both downstream Collectors and their results are then merged. 

---

# 52. `mapping`, `filtering`, `flatMapping` — compare them

These three are often confusing.

| Method          | What it does       |
| --------------- | ------------------ |
| `mapping()`     | `T → U`            |
| `filtering()`   | `T → T` or nothing |
| `flatMapping()` | `T → Stream<U>`    |

Example:

```text
mapping:
Employee → name

filtering:
Employee → employee if salary > X

flatMapping:
Order → Stream<LineItem>
```

They become especially powerful as **downstream Collectors**:

```java
groupingBy(
    classifier,
    mapping(...)
)
```

or:

```java
groupingBy(
    classifier,
    filtering(...)
)
```

or:

```java
groupingBy(
    classifier,
    flatMapping(...)
)
```

---

# 53. `groupingBy` is really a nested Collector

This is probably the most important advanced mental model.

Consider:

```java
employees.stream()
         .collect(
             Collectors.groupingBy(
                 Employee::getDepartment,
                 Collectors.summingInt(
                     Employee::getSalary
                 )
             )
         );
```

Read it as:

```text
GROUP BY
    department

AND FOR EACH GROUP:
    SUM salary
```

So:

```text
groupingBy(
    classifier,
    downstream
)
```

means:

```text
             classify
                ↓
          ┌─────┴─────┐
          ↓           ↓
       Group A      Group B
          ↓           ↓
     downstream   downstream
       collector    collector
          ↓           ↓
       result A     result B
```

Once this clicks, many advanced Stream queries become much easier.

---

# 54. Common combinations you should know

### Group + list

```java
Collectors.groupingBy(
    Employee::getDepartment
)
```

### Group + count

```java
Collectors.groupingBy(
    Employee::getDepartment,
    Collectors.counting()
)
```

### Group + sum

```java
Collectors.groupingBy(
    Employee::getDepartment,
    Collectors.summingInt(Employee::getSalary)
)
```

### Group + average

```java
Collectors.groupingBy(
    Employee::getDepartment,
    Collectors.averagingInt(Employee::getAge)
)
```

### Group + set of names

```java
Collectors.groupingBy(
    Employee::getDepartment,
    Collectors.mapping(
        Employee::getName,
        Collectors.toSet()
    )
)
```

### Group + filtered employees

```java
Collectors.groupingBy(
    Employee::getDepartment,
    Collectors.filtering(
        e -> e.getSalary() > 100000,
        Collectors.toList()
    )
)
```

---

# 55. `toMap()` vs `groupingBy()`

Very important distinction.

### `toMap()`

You want:

```text
one key → one value
```

Example:

```java
Map<Integer, Employee> employees =
    list.stream()
        .collect(
            Collectors.toMap(
                Employee::getId,
                Function.identity()
            )
        );
```

### `groupingBy()`

You want:

```text
one key → multiple elements/results
```

Example:

```java
Map<String, List<Employee>> employeesByDept =
    list.stream()
        .collect(
            Collectors.groupingBy(
                Employee::getDepartment
            )
        );
```

Remember:

```text
toMap()
    → key → value

groupingBy()
    → key → group
```

---

# 56. `groupingBy()` vs `partitioningBy()`

|                  | `groupingBy()` | `partitioningBy()`  |
| ---------------- | -------------- | ------------------- |
| Key              | Any type       | `Boolean`           |
| Number of groups | Any            | Exactly 2           |
| Example          | department     | pass/fail           |
| Result           | `Map<K, ...>`  | `Map<Boolean, ...>` |

Think:

```text
groupingBy
    → "Which group?"

partitioningBy
    → "True or false?"
```

---

# 57. `toList()` vs `toCollection()`

```java
toList()
```

when you don't care about the concrete List implementation.

```java
toCollection(ArrayList::new)
```

when you want to specify the Collection implementation.

Example:

```java
TreeSet<String> result =
    stream.collect(
        Collectors.toCollection(TreeSet::new)
    );
```

---

# 58. `toMap()` duplicate-key rule

Memorize this:

```java
toMap(keyMapper, valueMapper)
```

and duplicate key:

```text
💥 IllegalStateException
```

If duplicates are possible:

```java
toMap(
    keyMapper,
    valueMapper,
    mergeFunction
)
```

For example:

```java
Integer::max
```

or:

```java
(a, b) -> a + b
```

---

# 59. Collector characteristics inside `Collectors`

The source defines internal characteristic combinations such as:

```text
CONCURRENT + UNORDERED + IDENTITY_FINISH
CONCURRENT + UNORDERED
IDENTITY_FINISH
UNORDERED + IDENTITY_FINISH
none
UNORDERED
```



You normally don't interact with these internal constants directly, but they explain why different Collectors have different behavior.

For example:

```text
toList()
    → IDENTITY_FINISH

toSet()
    → UNORDERED + IDENTITY_FINISH

groupingByConcurrent()
    → CONCURRENT + UNORDERED
```

---

# 60. A complete real-world example

Imagine:

```java
class Employee {
    String name;
    String department;
    int salary;
    int age;
}
```

We want:

> For every department, calculate the total salary and number of employees.

We can do:

```java
Map<String, Long> employeeCount =
    employees.stream()
             .collect(
                 Collectors.groupingBy(
                     Employee::getDepartment,
                     Collectors.counting()
                 )
             );
```

And:

```java
Map<String, Integer> salaryTotal =
    employees.stream()
             .collect(
                 Collectors.groupingBy(
                     Employee::getDepartment,
                     Collectors.summingInt(
                         Employee::getSalary
                     )
                 )
             );
```

Or use `teeing()` to calculate multiple values together.

This is where the Collector API becomes much more powerful than simply doing:

```java
stream.toList()
```

---

# 61. The entire `Collectors` API — mental map

Think of the class like this:

```text
                         Collectors
                             │
       ┌─────────────────────┼─────────────────────┐
       │                     │                     │
   COLLECTION             MAPS                  GROUPING
       │                     │                     │
   toList()              toMap()             groupingBy()
   toSet()               toMap(...merge)     groupingBy(...downstream)
   toCollection()        toConcurrentMap()   groupingByConcurrent()
   toUnmodifiable...     toUnmodifiableMap()
       │
       └────────────────────────────────────────────
       
       STRINGS
           │
       joining()

       TRANSFORMATIONS
           │
       mapping()
       flatMapping()
       filtering()
       collectingAndThen()

       NUMERIC
           │
       summingInt()
       summingLong()
       summingDouble()
       averagingInt()
       averagingLong()
       averagingDouble()

       STATISTICS
           │
       summarizingInt()
       summarizingLong()
       summarizingDouble()

       REDUCTION
           │
       reducing()
       minBy()
       maxBy()
       counting()

       PARTITION
           │
       partitioningBy()

       MULTIPLE RESULTS
           │
       teeing()
```

---

# 62. The methods I would memorize first

Don't try to memorize the entire class immediately.

### Level 1 — absolutely essential

```java
Collectors.toList()
Collectors.toSet()
Collectors.toMap()
Collectors.joining()
Collectors.groupingBy()
Collectors.partitioningBy()
```

### Level 2 — very common

```java
Collectors.counting()
Collectors.summingInt()
Collectors.summingLong()
Collectors.summingDouble()
Collectors.averagingInt()
Collectors.averagingLong()
Collectors.averagingDouble()
```

### Level 3 — advanced

```java
Collectors.mapping()
Collectors.filtering()
Collectors.flatMapping()
Collectors.collectingAndThen()
Collectors.teeing()
Collectors.reducing()
Collectors.groupingByConcurrent()
Collectors.toConcurrentMap()
```

### Level 4 — specialized

```java
toCollection()
toUnmodifiableList()
toUnmodifiableSet()
toUnmodifiableMap()
minBy()
maxBy()
summarizingInt()
summarizingLong()
summarizingDouble()
```

---

# 63. Final cheat sheet

| Method                   | Main purpose                           | Typical result            |
| ------------------------ | -------------------------------------- | ------------------------- |
| `toList()`               | Collect into List                      | `List<T>`                 |
| `toSet()`                | Remove duplicates                      | `Set<T>`                  |
| `toCollection()`         | Choose collection type                 | `Collection`              |
| `joining()`              | Concatenate strings                    | `String`                  |
| `mapping()`              | Transform before downstream collection | depends                   |
| `flatMapping()`          | Flatten before downstream collection   | depends                   |
| `filtering()`            | Filter inside downstream collection    | depends                   |
| `collectingAndThen()`    | Add final transformation               | depends                   |
| `counting()`             | Count                                  | `Long`                    |
| `minBy()`                | Minimum                                | `Optional<T>`             |
| `maxBy()`                | Maximum                                | `Optional<T>`             |
| `summingInt()`           | Sum int property                       | `Integer`                 |
| `summingLong()`          | Sum long property                      | `Long`                    |
| `summingDouble()`        | Sum double property                    | `Double`                  |
| `averagingInt()`         | Average int property                   | `Double`                  |
| `averagingLong()`        | Average long property                  | `Double`                  |
| `averagingDouble()`      | Average double property                | `Double`                  |
| `reducing()`             | Custom reduction                       | depends                   |
| `groupingBy()`           | Group by key                           | `Map<K,...>`              |
| `groupingByConcurrent()` | Concurrent grouping                    | `ConcurrentMap<K,...>`    |
| `partitioningBy()`       | Split true/false                       | `Map<Boolean,...>`        |
| `toMap()`                | Build Map                              | `Map<K,V>`                |
| `toUnmodifiableMap()`    | Immutable Map                          | `Map<K,V>`                |
| `toConcurrentMap()`      | Concurrent Map                         | `ConcurrentMap<K,V>`      |
| `summarizingInt()`       | Full int statistics                    | `IntSummaryStatistics`    |
| `summarizingLong()`      | Full long statistics                   | `LongSummaryStatistics`   |
| `summarizingDouble()`    | Full double statistics                 | `DoubleSummaryStatistics` |
| `teeing()`               | Run two collectors and merge           | custom `R`                |

---

# 64. The biggest picture

You have now learned three layers:

```text
┌─────────────────────────────────────────┐
│              Stream<T>                  │
│                                         │
│ filter / map / flatMap / sorted / ...   │
└──────────────────┬──────────────────────┘
                   │
                   │ collect(...)
                   ▼
┌─────────────────────────────────────────┐
│             Collectors                  │
│                                         │
│ toList / toSet / groupingBy / toMap /   │
│ joining / summing / averaging / ...     │
└──────────────────┬──────────────────────┘
                   │
                   │ creates
                   ▼
┌─────────────────────────────────────────┐
│             Collector<T,A,R>            │
│                                         │
│ supplier                                │
│ accumulator                            │
│ combiner                                │
│ finisher                                │
└──────────────────┬──────────────────────┘
                   │
                   ▼
                   R
```

So when you see:

```java
employees.stream()
    .filter(...)
    .map(...)
    .collect(
        Collectors.groupingBy(
            Employee::getDepartment,
            Collectors.summingInt(
                Employee::getSalary
            )
        )
    );
```

you should now be able to read it naturally:

```text
Stream employees
      ↓
filter
      ↓
group by department
      ↓
for each department
      ↓
extract salary
      ↓
sum salaries
      ↓
Map<Department, Integer>
```

**The key idea to lock in:** `Stream` describes **how elements are processed**, while `Collectors` provides recipes for **how the processed elements are accumulated into a final result**. The source's grouping, mapping, filtering, and partitioning implementations are all examples of composing these Collector recipes.  
