## `PrintStream`

`PrintStream` is a subclass of `FilterOutputStream` used to **write formatted text and other values to an output stream**.

```text
OutputStream
     │
     └── FilterOutputStream
             │
             └── PrintStream
```

It is commonly used for printing values such as `String`, `int`, `double`, `boolean`, objects, etc.

```text
Application
    │
    ▼
PrintStream
    │
    ▼
OutputStream
    │
    ▼
Destination
```

A very common example is:

```java
System.out
```

`System.out` is a `PrintStream`.

## Constructors

```java
// java.io.PrintStream

public PrintStream(OutputStream out);

public PrintStream(OutputStream out, boolean autoFlush);

public PrintStream(OutputStream out, boolean autoFlush, String encoding)
    throws UnsupportedEncodingException;

public PrintStream(String fileName)
    throws FileNotFoundException;

public PrintStream(String fileName, String charsetName)
    throws FileNotFoundException,
           UnsupportedEncodingException;

public PrintStream(File file)
    throws FileNotFoundException;

public PrintStream(File file, String charsetName)
    throws FileNotFoundException,
           UnsupportedEncodingException;
```

Modern Java versions also provide constructors using `Charset`.

## Important Methods

```java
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

public PrintStream printf(String format,
                          Object... args);

public PrintStream format(String format,
                          Object... args);


// ==================== Stream Management ====================
public boolean checkError();
```

## Example 1: Printing Different Data Types

```java
import java.io.PrintStream;

public class Example {
    public static void main(String[] args) {

        PrintStream ps = System.out;

        ps.print("Name: ");
        ps.println("Sahil");

        ps.print("Age: ");
        ps.println(25);

        ps.print("Salary: ");
        ps.println(50000.50);

        ps.print("Active: ");
        ps.println(true);

        ps.close();
    }
}
```

Output:

```text
Name: Sahil
Age: 25
Salary: 50000.5
Active: true
```

Here:

```java
ps.print(...)
```

prints without adding a new line.

Whereas:

```java
ps.println(...)
```

prints the value **and then adds a new line**.

## Example 2: Writing to a File

`PrintStream` can be used to write text directly to a file.

```java
import java.io.FileNotFoundException;
import java.io.PrintStream;

public class Example {
    public static void main(String[] args) {

        try {
            PrintStream ps =
                    new PrintStream("output.txt");

            ps.println("Hello Java");
            ps.println("This is PrintStream");
            ps.println(100);
            ps.println(99.99);

            ps.close();

        } catch (FileNotFoundException e) {
            e.printStackTrace();
        }
    }
}
```

`output.txt`:

```text
Hello Java
This is PrintStream
100
99.99
```

Conceptually:

```text
String / int / double / Object
             │
             ▼
        PrintStream
             │
             ▼
       output.txt
```

## Example 3: Using `printf()`

`PrintStream` also supports formatted output.

```java
import java.io.PrintStream;

public class Example {
    public static void main(String[] args) {

        PrintStream ps = System.out;

        String name = "Sahil";
        int age = 25;
        double salary = 50000.50;

        ps.printf(
            "Name: %s, Age: %d, Salary: %.2f%n",
            name,
            age,
            salary
        );

        ps.close();
    }
}
```

Output:

```text
Name: Sahil, Age: 25, Salary: 50000.50
```

Important format specifiers:

```text
%s  → String
%d  → integer
%f  → floating-point
%c  → character
%b  → boolean
%n  → new line
```

## Example 4: `PrintStream` with `FileOutputStream`

`PrintStream` can wrap another `OutputStream`.

```java
import java.io.FileOutputStream;
import java.io.PrintStream;
import java.io.IOException;

public class Example {
    public static void main(String[] args) {

        try {
            FileOutputStream fos =
                    new FileOutputStream("output.txt");

            PrintStream ps =
                    new PrintStream(fos);

            ps.println("Hello Java");
            ps.println("PrintStream example");

            ps.close();

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

The hierarchy at runtime is:

```text
Application
    │
    ▼
PrintStream
    │
    ▼
FileOutputStream
    │
    ▼
output.txt
```

Here, `FileOutputStream` handles the actual byte output, while `PrintStream` provides convenient methods such as `print()`, `println()`, and `printf()`.

## Important Behavior

```text
FileOutputStream
    ↓
Writes RAW BYTES

PrintStream
    ↓
Wraps an OutputStream
    ↓
Provides convenient text/value printing
    ↓
print()
println()
printf()
format()
```

One important characteristic of `PrintStream` is that its `print()`/`println()` methods **do not throw `IOException` directly**. Instead, errors can be detected using:

```java
boolean error = ps.checkError();
```

So, **`PrintStream` is mainly used when you want convenient printing of text and Java values to an `OutputStream`, such as the console or a file.**
