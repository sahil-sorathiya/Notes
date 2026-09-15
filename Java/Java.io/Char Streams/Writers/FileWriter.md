## `FileWriter`

`FileWriter` is a subclass of `OutputStreamWriter`, used to **write character data to a file**.

```text
java.lang.Object
       │
       ▼
java.io.Writer
       │
       └── OutputStreamWriter
               │
               └── FileWriter
```

Conceptually:

```text
Characters
    │
    ▼
FileWriter
    │
    ▼
OutputStreamWriter
    │
    ▼
FileOutputStream
    │
    ▼
File
```

`FileWriter` is essentially a convenient way to write **characters to a file** rather than writing raw bytes.

## Constructors

```java
// java.io.FileWriter

public FileWriter(String fileName)
    throws IOException;

public FileWriter(String fileName, boolean append)
    throws IOException;

public FileWriter(File file)
    throws IOException;

public FileWriter(File file, boolean append)
    throws IOException;

public FileWriter(FileDescriptor fd)
    throws IOException;

public FileWriter(String fileName, Charset charset)
    throws IOException;

public FileWriter(String fileName, Charset charset, boolean append)
    throws IOException;

public FileWriter(File file, Charset charset)
    throws IOException;

public FileWriter(File file, Charset charset, boolean append)
    throws IOException;
```

The `append` parameter determines whether the existing file is **overwritten** or **appended to**.

```java
new FileWriter("output.txt", true);
```

`true` → append mode.

## Example 1: Writing a String to a File

```java
import java.io.FileWriter;
import java.io.IOException;

public class Example {
    public static void main(String[] args) {

        try {
            FileWriter writer =
                    new FileWriter("output.txt");

            writer.write("Hello Java");
            writer.write("\n");
            writer.write("FileWriter Example");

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
Hello Java
FileWriter Example
```

Here:

```java
writer.write("Hello Java");
```

writes **characters** to the file.

## Example 2: Writing Character-by-Character

```java
import java.io.FileWriter;
import java.io.IOException;

public class Example {
    public static void main(String[] args) {

        try {
            FileWriter writer =
                    new FileWriter("output.txt");

            String data = "Hello Java";

            for (char c : data.toCharArray()) {
                writer.write(c);
            }

            writer.close();

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

Conceptually:

```text
'H' ──┐
'e'   │
'l'   │
'l'   ├──► FileWriter ──► output.txt
'o'   │
' '   │
'J' ──┘
```

## Example 3: Writing Multiple Characters

```java
import java.io.FileWriter;
import java.io.IOException;

public class Example {
    public static void main(String[] args) {

        try {
            FileWriter writer =
                    new FileWriter("output.txt");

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

writes the entire `char[]`.

## Example 4: Appending to a File

This is an important use of `FileWriter`.

```java
import java.io.FileWriter;
import java.io.IOException;

public class Example {
    public static void main(String[] args) {

        try {
            FileWriter writer =
                    new FileWriter(
                            "output.txt",
                            true
                    );

            writer.write("\nNew data appended");

            writer.close();

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

The important part is:

```java
new FileWriter("output.txt", true);
```

```text
false → overwrite existing content
true  → append to existing content
```

## Key Difference

```text
FileOutputStream
    ↓
Writes RAW BYTES to a file

FileWriter
    ↓
Writes CHARACTERS to a file
```

For example:

```java
FileOutputStream fos =
        new FileOutputStream("output.txt");
```

works with:

```text
byte[]
```

while:

```java
FileWriter writer =
        new FileWriter("output.txt");
```

works directly with:

```text
char[]
String
char
```

So, **`FileWriter` is the character-oriented counterpart of `FileOutputStream` for writing text files.**
