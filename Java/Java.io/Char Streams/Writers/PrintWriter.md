## `PrintWriter`

`PrintWriter` is a class used to **write formatted text and other values to a character output stream**.

```text id="g5f4tz"
java.lang.Object
       │
       ▼
java.io.Writer
       │
       └── PrintWriter
```

Unlike `PrintStream`, which is an `OutputStream`, `PrintWriter` is a **character-oriented** writer.

```text id="7r6k2p"
PrintStream → byte-oriented
PrintWriter  → character-oriented
```

It is commonly used with `FileWriter`, `BufferedWriter`, `OutputStream`, etc.

```text id="q2s8wn"
Application
    │
    ▼
PrintWriter
    │
    ▼
Writer / OutputStream
    │
    ▼
Destination
```

## Constructors

```java id="h3v8nx"
// java.io.PrintWriter

public PrintWriter(Writer out);

public PrintWriter(Writer out,
                   boolean autoFlush);

public PrintWriter(OutputStream out);

public PrintWriter(OutputStream out,
                   boolean autoFlush);

public PrintWriter(String fileName)
    throws FileNotFoundException;

public PrintWriter(String fileName,
                   String csn)
    throws FileNotFoundException,
           UnsupportedEncodingException;

public PrintWriter(File file)
    throws FileNotFoundException;

public PrintWriter(File file,
                   String csn)
    throws FileNotFoundException,
           UnsupportedEncodingException;
```

Modern Java versions also provide constructors using `Charset`.

## Important Methods

```java id="j4k9ps"
// ==================== Printing Methods ====================

public void print(boolean b);

public void print(char c);

public void print(int i);

public void print(long l);

public void print(float f);

public void print(double d);

public void print(char[] s);

public void print(String s);

public void print(Object obj);


// ==================== Printing with New Line ====================

public void println();

public void println(boolean x);

public void println(char x);

public void println(int x);

public void println(long x);

public void println(float x);

public void println(double x);

public void println(char[] x);

public void println(String x);

public void println(Object x);


// ==================== Formatted Output ====================

public PrintWriter printf(String format, Object... args);

public PrintWriter format(String format, Object... args);
```

## Example 1: Printing Different Data Types

```java id="k7p3mz"
import java.io.PrintWriter;

public class Example {
    public static void main(String[] args) {

        PrintWriter pw =
                new PrintWriter(System.out);

        pw.print("Name: ");
        pw.println("Sahil");

        pw.print("Age: ");
        pw.println(25);

        pw.print("Salary: ");
        pw.println(50000.50);

        pw.print("Active: ");
        pw.println(true);

        pw.close();
    }
}
```

Output:

```text id="v8c1rs"
Name: Sahil
Age: 25
Salary: 50000.5
Active: true
```

Here:

```java id="s2n5kc"
pw.print(...)
```

prints without adding a new line.

Whereas:

```java id="e8r4wd"
pw.println(...)
```

prints the value and then adds a new line.

## Example 2: Writing to a File

`PrintWriter` is very convenient for writing text to a file.

```java id="n9w5qx"
import java.io.FileNotFoundException;
import java.io.PrintWriter;

public class Example {
    public static void main(String[] args) {

        try {
            PrintWriter pw =
                    new PrintWriter("output.txt");

            pw.println("Hello Java");
            pw.println("This is PrintWriter");
            pw.println(100);
            pw.println(99.99);

            pw.close();

        } catch (FileNotFoundException e) {
            e.printStackTrace();
        }
    }
}
```

`output.txt`:

```text id="r3k6tv"
Hello Java
This is PrintWriter
100
99.99
```

Conceptually:

```text id="7x2nmc"
String / int / double / Object
             │
             ▼
        PrintWriter
             │
             ▼
       output.txt
```

## Example 3: Using `printf()`

`PrintWriter` supports formatted output.

```java id="m6q2vz"
import java.io.PrintWriter;

public class Example {
    public static void main(String[] args) {

        PrintWriter pw =
                new PrintWriter(System.out);

        String name = "Sahil";
        int age = 25;
        double salary = 50000.50;

        pw.printf(
            "Name: %s, Age: %d, Salary: %.2f%n",
            name,
            age,
            salary
        );

        pw.close();
    }
}
```

Output:

```text id="x7f3qa"
Name: Sahil, Age: 25, Salary: 50000.50
```

Common format specifiers:

```text id="k2m8sv"
%s  → String
%d  → integer
%f  → floating-point
%c  → character
%b  → boolean
%n  → new line
```

## Example 4: `PrintWriter` with `FileWriter`

`PrintWriter` can wrap another `Writer`.

```java id="t4v9cn"
import java.io.FileWriter;
import java.io.PrintWriter;
import java.io.IOException;

public class Example {
    public static void main(String[] args) {

        try {
            FileWriter fw =
                    new FileWriter("output.txt");

            PrintWriter pw =
                    new PrintWriter(fw);

            pw.println("Hello Java");
            pw.println("PrintWriter example");

            pw.close();

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

The runtime structure is:

```text id="p8x2mv"
Application
    │
    ▼
PrintWriter
    │
    ▼
FileWriter
    │
    ▼
output.txt
```

Here, `FileWriter` handles the character output to the file, while `PrintWriter` provides convenient methods such as `print()`, `println()`, and `printf()`.

## Example 5: Auto Flush

`PrintWriter` has an `autoFlush` option.

```java id="c5r7zn"
import java.io.PrintWriter;

public class Example {
    public static void main(String[] args) {

        PrintWriter pw =
                new PrintWriter(
                        System.out,
                        true
                );

        pw.println("Hello Java");
        pw.println("Auto Flush");

        pw.close();
    }
}
```

Here:

```java id="m8x4kp"
new PrintWriter(System.out, true);
```

enables auto-flushing for certain operations such as `println()`, `printf()`, and `format()`.

## Important Behavior

Like `PrintStream`, `PrintWriter` methods such as `print()` and `println()` **do not throw `IOException` directly**.

Instead, errors can be checked using:

```java id="q3w7ns"
if (pw.checkError()) {
    System.out.println("Writing failed");
}
```

## `PrintStream` vs `PrintWriter`

```text id="v6m2qx"
PrintStream
    ↓
extends FilterOutputStream
    ↓
BYTE-oriented

PrintWriter
    ↓
extends Writer
    ↓
CHARACTER-oriented
```

Both provide:

```text id="s9k4pt"
print()
println()
printf()
format()
```

But their underlying stream types differ:

```text id="d3f8mw"
PrintStream
    ↓
OutputStream
    ↓
Bytes


PrintWriter
    ↓
Writer
    ↓
Characters
```

So, **`PrintWriter` is the character-oriented counterpart of `PrintStream`, especially useful for conveniently writing text and formatted output.**
