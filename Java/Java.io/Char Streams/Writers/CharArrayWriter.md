## `CharArrayWriter`

`CharArrayWriter` is a subclass of `Writer` used to **write character data into a `char[]` array in memory**.

```text id="q7v3mn"
java.lang.Object
       │
       ▼
java.io.Writer
       │
       └── CharArrayWriter
```

Unlike `FileWriter`, it **does not write directly to a file**.

```text id="p9k4ds"
Characters
    │
    ▼
CharArrayWriter
    │
    ▼
char[] in memory
```

## Constructors

```java id="m2x7qa"
// java.io.CharArrayWriter

public CharArrayWriter();

public CharArrayWriter(int initialSize);
```

The second constructor specifies the **initial size of the internal character buffer**.

## Important Methods

```java id="f8q2zr"
// ==================== Writing Methods ====================
public void writeTo(Writer out)
    throws IOException;


// ==================== Data Retrieval ====================
public char[] toCharArray();

public String toString();

public int size();


// ==================== Stream Management ====================
public void reset();
```

## Example 1: Writing Character-by-Character

```java id="k3w8np"
import java.io.CharArrayWriter;

public class Example {
    public static void main(String[] args) {

        CharArrayWriter writer =
                new CharArrayWriter();

        String data = "Hello Java";

        for (char c : data.toCharArray()) {
            writer.write(c);
        }

        char[] result =
                writer.toCharArray();

        System.out.println(result);

        writer.close();
    }
}
```

Output:

```text id="j2q5vx"
Hello Java
```

Here:

```java id="v6p8sm"
writer.write(c);
```

writes one character at a time into the **internal character buffer**.

## Example 2: Writing a String

```java id="s4n6ky"
import java.io.CharArrayWriter;

public class Example {
    public static void main(String[] args) {

        CharArrayWriter writer =
                new CharArrayWriter();

        writer.write("Hello Java");

        char[] result =
                writer.toCharArray();

        System.out.println(result);

        writer.close();
    }
}
```

Output:

```text id="q8m1zr"
Hello Java
```

Conceptually:

```text id="y5c2wx"
"Hello Java"
      │
      ▼
CharArrayWriter
      │
      ▼
Internal char[]
      │
      ▼
toCharArray()
      │
      ▼
char[]
```

## Example 3: Writing Multiple Pieces of Data

```java id="e6v9kp"
import java.io.CharArrayWriter;

public class Example {
    public static void main(String[] args) {

        CharArrayWriter writer =
                new CharArrayWriter();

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

```text id="r2z7mc"
Hello Java World
```

The data keeps accumulating in memory:

```text id="d8p4qs"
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

## Example 4: Getting the `char[]`

Use `toCharArray()` when you need the actual character array.

```java id="v5j8nb"
import java.io.CharArrayWriter;

public class Example {
    public static void main(String[] args) {

        CharArrayWriter writer =
                new CharArrayWriter();

        writer.write("Hello Java");

        char[] data =
                writer.toCharArray();

        for (char c : data) {
            System.out.print(c);
        }

        writer.close();
    }
}
```

Output:

```text id="w9c3kt"
Hello Java
```

The important method is:

```java id="x2h7pm"
char[] data = writer.toCharArray();
```

This gives you a **copy of the characters currently stored in the writer**.

## Example 5: Using `writeTo()`

`writeTo()` allows you to transfer the contents of `CharArrayWriter` to another `Writer`.

```java id="a4k6rz"
import java.io.CharArrayWriter;
import java.io.FileWriter;
import java.io.IOException;

public class Example {
    public static void main(String[] args)
            throws IOException {

        CharArrayWriter writer =
                new CharArrayWriter();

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

```text id="c7m2vx"
CharArrayWriter
      │
      │ writeTo()
      ▼
  FileWriter
      │
      ▼
 output.txt
```

## Example 6: Using `reset()`

`reset()` clears the current contents of the internal buffer.

```java id="n4q8sy"
import java.io.CharArrayWriter;

public class Example {
    public static void main(String[] args) {

        CharArrayWriter writer =
                new CharArrayWriter();

        writer.write("Hello Java");

        System.out.println(writer);

        writer.reset();

        writer.write("New Data");

        System.out.println(writer);

        writer.close();
    }
}
```

Output:

```text id="m6v3qa"
Hello Java
New Data
```

Conceptually:

```text id="z1p5kr"
Before reset():

[ H e l l o   J a v a ]

        reset()
           ↓

[ empty buffer ]

        ↓

write("New Data")

[ N e w   D a t a ]
```

## Key Difference

```text id="j8w4px"
FileWriter
    ↓
Writes CHARACTERS to FILE

CharArrayWriter
    ↓
Writes CHARACTERS to char[] IN MEMORY
```

Typical usage:

```java id="u3n7ms"
CharArrayWriter writer =
        new CharArrayWriter();

writer.write("Hello Java");

char[] data =
        writer.toCharArray();
```

So, **`CharArrayWriter` is useful when you want to accumulate character output in memory and later obtain it as a `char[]` or `String`.**
