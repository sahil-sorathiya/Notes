## `StringWriter`

`StringWriter` is a subclass of `Writer` used to **write character data into a `String` in memory**.

```text
java.lang.Object
       │
       ▼
java.io.Writer
       │
       └── StringWriter
```

Unlike `FileWriter`, it **does not write directly to a file**.

```text
Characters
    │
    ▼
StringWriter
    │
    ▼
String in memory
```

## Constructors

```java
// java.io.StringWriter

public StringWriter();

public StringWriter(int initialSize);
```

The second constructor specifies the **initial size of the internal `StringBuffer`**.

## Important Methods

```java
// ==================== Data Retrieval ====================

public StringBuffer getBuffer();

public String toString();
```

## Example 1: Writing a String

```java
import java.io.StringWriter;

public class Example {
    public static void main(String[] args) {

        StringWriter writer =
                new StringWriter();

        writer.write("Hello Java");

        String result =
                writer.toString();

        System.out.println(result);

        writer.close();
    }
}
```

Output:

```text
Hello Java
```

Here:

```java
writer.write("Hello Java");
```

writes the characters into the **internal buffer in memory**.

Then:

```java
String result = writer.toString();
```

gets the accumulated content as a `String`.

## Example 2: Writing Multiple Pieces of Data

```java
import java.io.StringWriter;

public class Example {
    public static void main(String[] args) {

        StringWriter writer =
                new StringWriter();

        writer.write("Hello ");
        writer.write("Java ");
        writer.write("World");

        System.out.println(
                writer.toString()
        );

        writer.close();
    }
}
```

Output:

```text
Hello Java World
```

Conceptually:

```text
write("Hello ")
      ↓
Hello 

write("Java ")
      ↓
Hello Java 

write("World")
      ↓
Hello Java World
```

Everything is accumulated **in memory**.

## Example 3: Using `append()`

```java
import java.io.StringWriter;

public class Example {
    public static void main(String[] args) {

        StringWriter writer =
                new StringWriter();

        writer
            .append("Hello ")
            .append("Java ")
            .append("World");

        System.out.println(
                writer.toString()
        );

        writer.close();
    }
}
```

Output:

```text
Hello Java World
```

Unlike `write()`, `append()` returns the same `StringWriter`, allowing chaining.

## Example 4: Using `getBuffer()`

`StringWriter` internally maintains a `StringBuffer`.

```java
import java.io.StringWriter;

public class Example {
    public static void main(String[] args) {

        StringWriter writer =
                new StringWriter();

        writer.write("Hello Java");

        StringBuffer buffer =
                writer.getBuffer();

        System.out.println(buffer);

        writer.close();
    }
}
```

Output:

```text
Hello Java
```

Conceptually:

```text
StringWriter
     │
     ▼
StringBuffer
     │
     ▼
"Hello Java"
```

## Example 5: Writing to Another `Writer`

`StringWriter` can also transfer its contents to another `Writer`.

```java
import java.io.StringWriter;
import java.io.FileWriter;
import java.io.IOException;

public class Example {
    public static void main(String[] args)
            throws IOException {

        StringWriter writer =
                new StringWriter();

        writer.write("Hello Java");

        FileWriter fileWriter =
                new FileWriter("output.txt");

        writer.writeTo(fileWriter);

        fileWriter.close();
        writer.close();
    }
}
```

Conceptually:

```text
StringWriter
     │
     │ writeTo()
     ▼
 FileWriter
     │
     ▼
output.txt
```

## `StringWriter` vs `CharArrayWriter`

Both store character data **in memory**, but their primary output representation differs:

```text
CharArrayWriter
      │
      ▼
    char[]
```

```text
StringWriter
      │
      ▼
   String
```

For example:

```java
char[] data = charArrayWriter.toCharArray();
```

versus:

```java
String data = stringWriter.toString();
```

## Key Difference

```text
FileWriter
    ↓
Writes CHARACTERS to FILE

CharArrayWriter
    ↓
Writes CHARACTERS to char[] in MEMORY

StringWriter
    ↓
Writes CHARACTERS to String data in MEMORY
```

Typical usage:

```java
StringWriter writer =
        new StringWriter();

writer.write("Hello Java");

String result =
        writer.toString();
```

So, **`StringWriter` is useful when you want to build character output in memory and ultimately need that output as a `String`.**
