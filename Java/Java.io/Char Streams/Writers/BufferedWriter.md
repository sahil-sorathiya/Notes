## `BufferedWriter`

`BufferedWriter` is a subclass of `Writer` used to **add buffering to another character output stream**.

```text
java.lang.Object
       │
       ▼
java.io.Writer
       │
       └── BufferedWriter
```

Its main purpose is to **improve writing performance** by collecting characters in an internal buffer before sending them to the underlying `Writer`.

It also provides a convenient method:

```java
newLine()
```

for writing a platform-independent line separator.

```text
Application
    │
    ▼
BufferedWriter
    │
    │ internal buffer
    ▼
FileWriter
    │
    ▼
File
```

## Constructors

```java
// java.io.BufferedWriter

public BufferedWriter(Writer out);

public BufferedWriter(Writer out, int sz);
```

The second constructor allows you to specify the **buffer size**.

## Example 1: Writing a String

```java
import java.io.BufferedWriter;
import java.io.FileWriter;
import java.io.IOException;

public class Example {
    public static void main(String[] args) {

        try {
            BufferedWriter writer =
                    new BufferedWriter(
                            new FileWriter("output.txt")
                    );

            writer.write("Hello Java");
            writer.write("BufferedWriter");

            writer.flush();
            writer.close();

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

`output.txt`:

```text
Hello JavaBufferedWriter
```

Here:

```java
writer.write("Hello Java");
```

writes characters into the `BufferedWriter`'s internal buffer.

## Example 2: Writing Line-by-Line

This is one of the most useful ways to use `BufferedWriter`.

```java
import java.io.BufferedWriter;
import java.io.FileWriter;
import java.io.IOException;

public class Example {
    public static void main(String[] args) {

        try {
            BufferedWriter writer =
                    new BufferedWriter(
                            new FileWriter("output.txt")
                    );

            writer.write("Hello Java");
            writer.newLine();

            writer.write("BufferedWriter");
            writer.newLine();

            writer.write("File I/O");

            writer.close();

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

`output.txt`:

```text
Hello Java
BufferedWriter
File I/O
```

The important method is:

```java
writer.newLine();
```

It writes the appropriate line separator for the operating system.

## Example 3: Writing a `char[]`

```java
import java.io.BufferedWriter;
import java.io.FileWriter;
import java.io.IOException;

public class Example {
    public static void main(String[] args) {

        try {
            BufferedWriter writer =
                    new BufferedWriter(
                            new FileWriter("output.txt")
                    );

            char[] data =
                    "Hello Java".toCharArray();

            writer.write(data);

            writer.close();

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

Here:

```java
writer.write(data);
```

writes the entire character array.

## Example 4: Writing Character-by-Character

Even if you write one character at a time, `BufferedWriter` can accumulate the characters in its internal buffer.

```java
import java.io.BufferedWriter;
import java.io.FileWriter;
import java.io.IOException;

public class Example {
    public static void main(String[] args) {

        try {
            BufferedWriter writer =
                    new BufferedWriter(
                            new FileWriter("output.txt")
                    );

            String data = "Hello Java";

            for (char c : data.toCharArray()) {
                writer.write(c);
            }

            writer.flush();
            writer.close();

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

Conceptually:

```text
write('H') ──┐
write('e')   │
write('l')   │
write('l')   ├──► Internal Buffer
write('o')   │
write(' ')   │
write('J') ──┘
                  │
                  ▼
              FileWriter
                  │
                  ▼
                 File
```

## Example 5: Appending to a File

`BufferedWriter` itself doesn't have an `append` constructor. Instead, make the underlying `FileWriter` append:

```java
import java.io.BufferedWriter;
import java.io.FileWriter;
import java.io.IOException;

public class Example {
    public static void main(String[] args) {

        try {
            BufferedWriter writer =
                    new BufferedWriter(
                            new FileWriter(
                                    "output.txt",
                                    true
                            )
                    );

            writer.newLine();
            writer.write("New data appended");

            writer.close();

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

The important part is:

```java
new FileWriter("output.txt", true)
```

```text
false → overwrite existing content
true  → append to existing content
```

## Why `flush()` is Important

Data written to `BufferedWriter` may initially remain in its internal buffer.

```java
writer.write("Hello Java");
```

does not necessarily mean the data has immediately reached the file.

Calling:

```java
writer.flush();
```

forces the buffered characters to be written to the underlying `Writer`.

```text
writer.write()
      ↓
Internal Buffer
      ↓
writer.flush()
      ↓
FileWriter
      ↓
File
```

`close()` also flushes the buffered data before closing the underlying writer.

## Key Difference

```text
FileWriter
    ↓
Writes CHARACTERS to a file

BufferedWriter
    ↓
Wraps another Writer
    ↓
Maintains an INTERNAL CHARACTER BUFFER
    ↓
Improves writing performance
    ↓
Provides newLine()
```

The typical combination is:

```java
BufferedWriter writer =
        new BufferedWriter(
                new FileWriter("output.txt")
        );
```

So, **`FileWriter` provides the connection to the file, while `BufferedWriter` provides buffering and convenient character/line writing.**
