## `BufferedOutputStream`

`BufferedOutputStream` is a subclass of `FilterOutputStream` used to **add buffering to another `OutputStream`**.

```text
OutputStream
     │
     └── FilterOutputStream
             │
             └── BufferedOutputStream
```

Its main purpose is to **improve output performance** by collecting bytes in an internal buffer and writing them to the underlying stream in larger blocks.

```text
Application
    │
    ▼
BufferedOutputStream
    │
    │ internal buffer
    ▼
FileOutputStream
    │
    ▼
File
```

## Constructors

```java
// java.io.BufferedOutputStream

public BufferedOutputStream(OutputStream out);

public BufferedOutputStream(OutputStream out, int size);
```

The second constructor allows you to specify the **buffer size**.

## Example 1: Writing to a File Using Buffering

```java
import java.io.BufferedOutputStream;
import java.io.FileOutputStream;
import java.io.IOException;

public class Example {
    public static void main(String[] args) {

        try {
            FileOutputStream fos =
                    new FileOutputStream("output.txt");

            BufferedOutputStream bos =
                    new BufferedOutputStream(fos);

            String data = "Hello Java";

            bos.write(data.getBytes());

            bos.flush();
            bos.close();

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

The important part is:

```java
BufferedOutputStream bos =
        new BufferedOutputStream(fos);
```

Here `BufferedOutputStream` **wraps** the `FileOutputStream`.

## Example 2: Writing Multiple Bytes

```java
import java.io.BufferedOutputStream;
import java.io.FileOutputStream;
import java.io.IOException;

public class Example {
    public static void main(String[] args) {

        try {
            BufferedOutputStream bos =
                    new BufferedOutputStream(
                            new FileOutputStream("output.txt")
                    );

            byte[] data = "Hello Java World".getBytes();

            bos.write(data, 0, data.length);

            bos.flush();
            bos.close();

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

Conceptually:

```text
Application
   │
   │ write()
   ▼
BufferedOutputStream
   │
   │ Internal Buffer
   │
   │ buffer becomes full
   ▼
FileOutputStream
   │
   ▼
output.txt
```

## Example 3: Writing Byte-by-Byte with Buffering

Even if you call `write()` one byte at a time, `BufferedOutputStream` can reduce the number of actual writes to the underlying stream.

```java
import java.io.BufferedOutputStream;
import java.io.FileOutputStream;
import java.io.IOException;

public class Example {
    public static void main(String[] args) {

        try {
            BufferedOutputStream bos =
                    new BufferedOutputStream(
                            new FileOutputStream("output.txt")
                    );

            String data = "Hello Java";

            for (byte b : data.getBytes()) {
                bos.write(b);
            }

            bos.flush();
            bos.close();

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
            FileOutputStream
                  │
                  ▼
                 File
```

## Why `flush()` is Important

Data written to `BufferedOutputStream` may initially remain in its internal buffer.

```java
bos.write(data);
```

does **not necessarily mean the data has immediately reached the file**.

Calling:

```java
bos.flush();
```

forces the buffered data to be written to the underlying `OutputStream`.

```text
bos.write()
     ↓
Internal Buffer
     ↓
bos.flush()
     ↓
FileOutputStream
     ↓
File
```

`close()` also flushes the buffered data before closing the underlying stream.

## Key Difference

```text
FileOutputStream
    ↓
Writes bytes directly to FILE

BufferedOutputStream
    ↓
Wraps another OutputStream
    ↓
Maintains an INTERNAL BUFFER
    ↓
Writes data in larger blocks
    ↓
Improves output performance
```

The typical combination is:

```java
BufferedOutputStream bos =
        new BufferedOutputStream(
                new FileOutputStream("output.txt")
        );
```

So, **`FileOutputStream` provides the connection to the file, while `BufferedOutputStream` provides buffering around that connection.**
