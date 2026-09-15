## `FileOutputStream`

`FileOutputStream` is a subclass of `InputStream` used to **write bytes from a file**.

```text
InputStream
     │
     └── FileOutputStream
```

## Steps to write data into file

1. Add `import java.io.*;` statement.
2. Create `FileOutputStream` object.
3. Invoke `fos.write(data);`
4. Invoke `fos.flush();`
5. Invoke `fos.close();`
6. Handle exceptions.

## Constructors

```java
public FileOutputStream(String name)
    throws FileNotFoundException;

public FileOutputStream(String name, boolean append)
    throws FileNotFoundException;

public FileOutputStream(File file)
    throws FileNotFoundException;

public FileOutputStream(File file, boolean append)
    throws FileNotFoundException;

public FileOutputStream(FileDescriptor fdObj);
```

## `FileNotFoundException`

1. If unable to create file.
2. If it is available as a directory, not as a file.
3. No writing permissions.

## Example 1

To **append data byte-by-byte**, use the `FileOutputStream(String name, boolean append)` constructor with `append = true`.

```java
import java.io.FileOutputStream;
import java.io.IOException;

public class FileOutputStreamExample {
    public static void main(String[] args) {

        try {
            FileOutputStream fos =
                    new FileOutputStream("output.txt", true);

            String data = "Hello";

            for (byte b : data.getBytes()) {
                fos.write(b);       // append one byte at a time
            }

            fos.close();

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

If `output.txt` already contains:

```text
Java
```

After running the program:

```text
JavaHello
```

The important part is:

```java
new FileOutputStream("output.txt", true);
```

Here `true` means **append mode**, and:

```java
fos.write(b);
```

writes **one byte at a time**.


## Example 2

Another example is using `write(byte[] b)` to write **multiple bytes at once**.

```java
import java.io.FileOutputStream;
import java.io.IOException;

public class FileOutputStreamExample {
    public static void main(String[] args) {

        try {
            FileOutputStream fos = new FileOutputStream("output.txt");

            String data = "Hello Java\nFileOutputStream";

            fos.write(data.getBytes());

            fos.flush();
            fos.close();

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

If `output.txt` doesn't exist, `FileOutputStream` will normally **create it**.

The important part is:

```java
String data = "Hello Java\nFileOutputStream";

fos.write(data.getBytes());
```

Here:

```text
String
  ↓
getBytes()
  ↓
byte[]
  ↓
FileOutputStream
  ↓
output.txt
```

`FileOutputStream` works with **bytes**, so `String` data is converted to `byte[]` before calling `write()`.


