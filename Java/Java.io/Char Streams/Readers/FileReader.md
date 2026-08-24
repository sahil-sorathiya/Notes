## `FileReader`

`FileReader` is a subclass of `InputStreamReader`, used to **read character data from a file**.

```text
java.lang.Object
       │
       ▼
java.io.Reader
       │
       └── InputStreamReader
               │
               └── FileReader
```

Conceptually:

```text
File
 │
 ▼
FileInputStream
 │
 ▼
InputStreamReader
 │
 ▼
FileReader
 │
 ▼
Characters
```

`FileReader` is essentially a convenient way to read a file as **characters** rather than raw bytes.

## Constructors

```java
// java.io.FileReader

public FileReader(String fileName)
    throws FileNotFoundException;

public FileReader(File file)
    throws FileNotFoundException;

public FileReader(FileDescriptor fd)
    throws FileNotFoundException;

public FileReader(String fileName,
                  Charset charset)
    throws IOException;

public FileReader(File file,
                  Charset charset)
    throws IOException;
```

## Example 1: Reading Character-by-Character

```java
import java.io.FileReader;
import java.io.IOException;

public class Example {
    public static void main(String[] args) {

        try {
            FileReader reader =
                    new FileReader("input.txt");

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

If `input.txt` contains:

```text
Hello Java
```

Output:

```text
Hello Java
```

Here:

```java
reader.read()
```

reads **one character at a time**.

## Example 2: Reading Multiple Characters

A more practical approach is to use a character buffer.

```java
import java.io.FileReader;
import java.io.IOException;

public class Example {
    public static void main(String[] args) {

        try {
            FileReader reader =
                    new FileReader("input.txt");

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

```text
input.txt
    │
    ▼
FileReader
    │
    │ read(char[])
    ▼
char[1024]
    │
    ▼
Application
```

## Example 3: Reading a Portion of a File

```java
import java.io.FileReader;
import java.io.IOException;

public class Example {
    public static void main(String[] args) {

        try {
            FileReader reader =
                    new FileReader("input.txt");

            char[] buffer = new char[5];

            int charsRead =
                    reader.read(buffer, 0, 5);

            System.out.println(
                    new String(buffer, 0, charsRead)
            );

            reader.close();

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

If the file contains:

```text
Hello Java
```

Output:

```text
Hello
```

Here:

```java
reader.read(buffer, 0, 5);
```

means:

```text
buffer → destination
0      → starting index
5      → maximum characters to read
```

## Key Difference

```text
FileInputStream
    ↓
Reads RAW BYTES from a file

FileReader
    ↓
Reads CHARACTERS from a file
```

So:

```java
FileInputStream fis =
        new FileInputStream("input.txt");
```

is byte-oriented, while:

```java
FileReader reader =
        new FileReader("input.txt");
```

is character-oriented.

For normal text files, `FileReader` is much more convenient because you work directly with **characters instead of manually converting bytes to characters**.
