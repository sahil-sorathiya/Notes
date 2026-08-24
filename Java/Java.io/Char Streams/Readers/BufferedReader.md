## `BufferedReader`

`BufferedReader` is a subclass of `Reader` used to **add buffering to another character input stream**.

```text id="g9qv1x"
java.lang.Object
       │
       ▼
java.io.Reader
       │
       └── BufferedReader
```

Its main purpose is to **improve reading performance** by maintaining an internal character buffer.

It also provides a very useful method:

```java
readLine()
```

which allows you to read an entire line at once.

```text id="3f9n5h"
File
 │
 ▼
FileReader
 │
 ▼
BufferedReader
 │
 ▼
Application
```

## Constructors

```java id="j3x1pn"
// java.io.BufferedReader

public BufferedReader(Reader in);

public BufferedReader(Reader in, int sz);
```

The second constructor allows you to specify the **buffer size**.

## Example 1: Reading Character-by-Character

```java id="6g9q8w"
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;

public class Example {
    public static void main(String[] args) {

        try {
            BufferedReader reader =
                    new BufferedReader(
                            new FileReader("input.txt")
                    );

            int ch;

            while ((ch = reader.read()) != -1) {
                System.out.print((char) ch);
            }

            reader.close();

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

Here:

```java id="1u8e3f"
reader.read()
```

reads one character at a time, but `BufferedReader` can obtain data from its internal buffer rather than repeatedly accessing the underlying file.

## Example 2: Reading Multiple Characters

```java id="c1m6ps"
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;

public class Example {
    public static void main(String[] args) {

        try {
            BufferedReader reader =
                    new BufferedReader(
                            new FileReader("input.txt")
                    );

            char[] buffer = new char[1024];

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

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

Conceptually:

```text id="5o1wqk"
input.txt
    │
    ▼
FileReader
    │
    ▼
BufferedReader
    │
    │ internal buffer
    ▼
char[1024]
    │
    ▼
Application
```

## Example 3: Reading Line-by-Line

This is the **most important feature of `BufferedReader`**.

```java id="v0q3za"
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;

public class Example {
    public static void main(String[] args) {

        try {
            BufferedReader reader =
                    new BufferedReader(
                            new FileReader("input.txt")
                    );

            String line;

            while ((line = reader.readLine()) != null) {
                System.out.println(line);
            }

            reader.close();

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

If the file contains:

```text id="6u4y6m"
Hello Java
BufferedReader
File I/O
```

Output:

```text id="xyw0ha"
Hello Java
BufferedReader
File I/O
```

Here:

```java id="r7c4ca"
reader.readLine()
```

reads **one complete line** at a time.

Conceptually:

```text id="w7l0ps"
input.txt
    │
    ├── "Hello Java"      ← readLine()
    │
    ├── "BufferedReader"  ← readLine()
    │
    └── "File I/O"        ← readLine()
```

When there are no more lines:

```java id="ym7l3q"
reader.readLine()
```

returns:

```text id="q7d4wn"
null
```

## Example 4: Using `mark()` and `reset()`

`BufferedReader` supports marking and resetting.

```java id="qj6c4w"
import java.io.BufferedReader;
import java.io.StringReader;
import java.io.IOException;

public class Example {
    public static void main(String[] args)
            throws IOException {

        BufferedReader reader =
                new BufferedReader(
                        new StringReader("ABCDEFG")
                );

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

```text id="0w5x6r"
ABCDCD
```

## Key Difference

```text id="z4u9tp"
FileReader
    ↓
Reads CHARACTERS from a file

BufferedReader
    ↓
Wraps another Reader
    ↓
Maintains an INTERNAL CHARACTER BUFFER
    ↓
Improves reading performance
    ↓
Provides readLine()
```

The typical combination is:

```java id="3f8y0w"
BufferedReader reader =
        new BufferedReader(
                new FileReader("input.txt")
        );
```

So, **`FileReader` provides the connection to the file, while `BufferedReader` provides buffering and convenient line-by-line reading through `readLine()`.**
