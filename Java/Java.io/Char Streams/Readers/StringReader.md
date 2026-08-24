## `StringReader`

`StringReader` is a subclass of `Reader` used to **read character data from a `String` in memory**.

```text id="s8r2kp"
java.lang.Object
       │
       ▼
java.io.Reader
       │
       └── StringReader
```

Unlike `FileReader`, it **does not read from a file**.

```text id="x5k7mq"
String
  │
  ▼
StringReader
  │
  ▼
Characters
```

## Constructor

```java id="f3m9qa"
// java.io.StringReader

public StringReader(String s);
```

It takes a `String` as its source.

## Example 1: Reading Character-by-Character

```java id="n4s8qx"
import java.io.StringReader;
import java.io.IOException;

public class Example {
    public static void main(String[] args)
            throws IOException {

        String data = "Hello Java";

        StringReader reader =
                new StringReader(data);

        int ch;

        while ((ch = reader.read()) != -1) {
            System.out.print((char) ch);
        }

        reader.close();
    }
}
```

Output:

```text id="x6p1mr"
Hello Java
```

Here:

```java id="k8q4vs"
reader.read()
```

reads one character at a time.

## Example 2: Reading Multiple Characters

```java id="r3m7kw"
import java.io.StringReader;
import java.io.IOException;

public class Example {
    public static void main(String[] args)
            throws IOException {

        String data = "Hello Java World";

        StringReader reader =
                new StringReader(data);

        char[] buffer = new char[5];

        int charsRead;

        while ((charsRead =
                reader.read(buffer)) != -1) {

            System.out.print(
                    new String(
                            buffer,
                            0,
                            charsRead
                    )
            );
        }

        reader.close();
    }
}
```

Output:

```text id="q7v2ns"
Hello Java World
```

Conceptually:

```text id="k3s9yw"
String
  │
  ▼
StringReader
  │
  │ read(buffer)
  ▼
char[5]
  │
  ▼
Application
```

## Example 3: Using `skip()`

```java id="v6x1qp"
import java.io.StringReader;
import java.io.IOException;

public class Example {
    public static void main(String[] args)
            throws IOException {

        StringReader reader =
                new StringReader("Hello Java");

        reader.skip(6);

        int ch;

        while ((ch = reader.read()) != -1) {
            System.out.print((char) ch);
        }

        reader.close();
    }
}
```

Output:

```text id="p5n8rz"
Java
```

Because:

```text id="j2k7mx"
Hello Java
──────
skip 6 characters

       Java
       ↓
      read()
```

## Example 4: Using `mark()` and `reset()`

`StringReader` supports `mark()` and `reset()`.

```java id="w4m8kc"
import java.io.StringReader;
import java.io.IOException;

public class Example {
    public static void main(String[] args)
            throws IOException {

        StringReader reader =
                new StringReader("ABCDEFG");

        System.out.print((char) reader.read()); // A
        System.out.print((char) reader.read()); // B

        reader.mark(100);

        System.out.print((char) reader.read()); // C
        System.out.print((char) reader.read()); // D

        reader.reset();

        System.out.print((char) reader.read()); // C
        System.out.print((char) reader.read()); // D

        reader.close();
    }
}
```

Output:

```text id="z8q3pt"
ABCDCD
```

Conceptually:

```text id="e7m2sx"
A B | C D E F G
      ↑
    mark()

A B | C D
      ↑
    reset()
      │
      └── C D again
```

## Key Difference

```text id="z3f6qp"
FileReader
    ↓
Reads CHARACTERS from FILE

CharArrayReader
    ↓
Reads CHARACTERS from char[] in MEMORY

StringReader
    ↓
Reads CHARACTERS from String in MEMORY
```

Typical usage:

```java id="c5m8vk"
String data = "Hello Java";

StringReader reader =
        new StringReader(data);
```

So, **`StringReader` is useful when you already have character data as a `String` and want to treat that string as a `Reader`.**
