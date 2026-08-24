## `FileInputStream`

`FileInputStream` is a subclass of `InputStream` used to **read bytes from a file**.

```text
InputStream
     │
     └── FileInputStream
```

## Steps to read data from file

1. Add `import java.io.*;` statement.
2. Create `FileInputStream` object.
3. Invoke `fis.read();` for reading data.
4. Invoke `fis.close();` for closing `fis` stream.
5. Handle exceptions: `FNFE`, `IOException`.

## Constructors

```java
public FileInputStream(String name)
    throws FileNotFoundException;

public FileInputStream(File file)
    throws FileNotFoundException;

public FileInputStream(FileDescriptor fdObj);
```

## `FileNotFoundException`

1. With the given file name, file is not available.
2. File is available but it is not a regular file; rather, it is a directory.
3. File is available but reading permissions are not available.

## Example 1

**Reading a text file byte-by-byte using `FileInputStream`**.

```java
import java.io.FileInputStream;
import java.io.IOException;

public class FileInputStreamExample {
    public static void main(String[] args) {

        try {
            FileInputStream fis = new FileInputStream("input.txt");

            int data;

            while ((data = fis.read()) != -1) {
                System.out.print((char) data);
            }

            fis.close();

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

Suppose `input.txt` contains:

```text
Hello Java
FileInputStream
```

Output:

```text
Hello Java
FileInputStream
```

### What happens internally

```text
input.txt
    │
    ▼
FileInputStream
    │
    │ read()
    ▼
  byte
    │
    │ (char) conversion
    ▼
Console
```

The important part is:

```java
while ((data = fis.read()) != -1) {
    System.out.print((char) data);
}
```

`read()` returns an **int**, and `-1` indicates **end of file (EOF)**.

## Example 2

Another example is using `read(byte[] b)` to read **multiple bytes at once**.

```java
import java.io.FileInputStream;
import java.io.IOException;

public class FileInputStreamExample {
    public static void main(String[] args) {

        try {
            FileInputStream fis =
                    new FileInputStream("input.txt");

            byte[] buffer = new byte[1024];

            int bytesRead;

            while ((bytesRead = fis.read(buffer)) != -1) {
                String data = new String(buffer, 0, bytesRead);
                System.out.print(data);
            }

            fis.close();

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

### Key difference

Instead of:

```java
fis.read();       // reads 1 byte
```

we use:

```java
fis.read(buffer); // reads multiple bytes
```

For example, if:

```java
byte[] buffer = new byte[1024];
```

then `read(buffer)` can read **up to 1024 bytes in one call**.

```text
input.txt
   │
   ▼
FileInputStream
   │
   │ read(buffer)
   ▼
byte[1024]
   │
   ▼
Process the data
```

This is a much more realistic way to use `FileInputStream` when reading a file.

