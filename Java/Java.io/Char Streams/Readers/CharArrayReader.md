## `CharArrayReader`

`CharArrayReader` is a subclass of `Reader` used to **read character data from a `char[]` array in memory**.

```text id="w5n3cv"
java.lang.Object
       │
       ▼
java.io.Reader
       │
       └── CharArrayReader
```

Unlike `FileReader`, it **does not read from a file**.

```text id="h0k4zx"
char[]
  │
  ▼
CharArrayReader
  │
  ▼
Characters
```

## Constructors

```java id="h4q9bp"
// java.io.CharArrayReader

public CharArrayReader(char[] buf);

public CharArrayReader(
        char[] buf,
        int offset,
        int length
);
```

The second constructor allows you to read only a **portion of the character array**.

## Example 1: Reading Character-by-Character

```java id="q1f8hz"
import java.io.CharArrayReader;
import java.io.IOException;

public class Example {
    public static void main(String[] args)
            throws IOException {

        char[] data = "Hello Java".toCharArray();

        CharArrayReader reader =
                new CharArrayReader(data);

        int ch;

        while ((ch = reader.read()) != -1) {
            System.out.print((char) ch);
        }

        reader.close();
    }
}
```

Output:

```text id="k3x2pz"
Hello Java
```

Here:

```java id="8d6x4q"
reader.read()
```

reads one character at a time.

## Example 2: Reading Multiple Characters

```java id="q0z8ph"
import java.io.CharArrayReader;
import java.io.IOException;

public class Example {
    public static void main(String[] args)
            throws IOException {

        char[] data =
                "Hello Java World".toCharArray();

        CharArrayReader reader =
                new CharArrayReader(data);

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

```text id="6z2b4p"
Hello Java World
```

Conceptually:

```text id="2u3w8q"
char[]
  │
  ▼
CharArrayReader
  │
  │ read(buffer)
  ▼
char[5]
  │
  ▼
Application
```

## Example 3: Reading Only Part of a `char[]`

```java id="z8n7sj"
import java.io.CharArrayReader;
import java.io.IOException;

public class Example {
    public static void main(String[] args)
            throws IOException {

        char[] data =
                "Hello Java".toCharArray();

        CharArrayReader reader =
                new CharArrayReader(
                        data,
                        6,
                        4
                );

        int ch;

        while ((ch = reader.read()) != -1) {
            System.out.print((char) ch);
        }

        reader.close();
    }
}
```

Output:

```text id="3v7j9p"
Java
```

Because:

```text id="9x5m0f"
H e l l o   J a v a
0 1 2 3 4 5 6 7 8 9

            ↑
          offset = 6

          J a v a
          └─────┘
          length = 4
```

## Example 4: Using `mark()` and `reset()`

`CharArrayReader` supports `mark()` and `reset()`.

```java id="r1c5q7"
import java.io.CharArrayReader;
import java.io.IOException;

public class Example {
    public static void main(String[] args)
            throws IOException {

        char[] data =
                "ABCDEFG".toCharArray();

        CharArrayReader reader =
                new CharArrayReader(data);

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

```text id="z5q6cb"
ABCDCD
```

Conceptually:

```text id="2j7k9a"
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

```text id="6q7v2m"
FileReader
    ↓
Reads CHARACTERS from FILE

CharArrayReader
    ↓
Reads CHARACTERS from char[] IN MEMORY
```

Typical usage:

```java id="u4k1s8"
char[] data = "Hello Java".toCharArray();

CharArrayReader reader =
        new CharArrayReader(data);
```

So, **`CharArrayReader` is useful when you already have character data in a `char[]` and want to treat that array as a `Reader`.**
