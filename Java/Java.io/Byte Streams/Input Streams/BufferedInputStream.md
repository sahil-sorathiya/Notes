## `BufferedInputStream`

`BufferedInputStream` is a subclass of `FilterInputStream` used to **add buffering to another `InputStream`**.

```text
InputStream
     │
     └── FilterInputStream
             │
             └── BufferedInputStream
```

Its main purpose is to **improve input performance** by reading a block of bytes into an internal buffer instead of making the underlying stream perform a read operation for every byte.

```text
File
 │
 ▼
FileInputStream
 │
 │ reads a block
 ▼
BufferedInputStream
 │
 │ reads from buffer
 ▼
Application
```

## Constructors

```java
// java.io.BufferedInputStream

public BufferedInputStream(InputStream in);

public BufferedInputStream(InputStream in, int size);
```

The second constructor allows you to specify the **buffer size**.

## Example 1: Reading a File Using Buffering

```java
import java.io.BufferedInputStream;
import java.io.FileInputStream;
import java.io.IOException;

public class Example {
    public static void main(String[] args) {

        try {
            FileInputStream fis =
                    new FileInputStream("input.txt");

            BufferedInputStream bis =
                    new BufferedInputStream(fis);

            int data;

            while ((data = bis.read()) != -1) {
                System.out.print((char) data);
            }

            bis.close();

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

The important part is:

```java
BufferedInputStream bis =
        new BufferedInputStream(fis);
```

Here `BufferedInputStream` **wraps** the `FileInputStream`.

## Example 2: Reading Multiple Bytes

This is a more practical way to use it:

```java
import java.io.BufferedInputStream;
import java.io.FileInputStream;
import java.io.IOException;

public class Example {
    public static void main(String[] args) {

        try {
            BufferedInputStream bis =
                    new BufferedInputStream(
                            new FileInputStream("input.txt")
                    );

            byte[] buffer = new byte[1024];

            int bytesRead;

            while ((bytesRead = bis.read(buffer)) != -1) {
                System.out.print(
                        new String(buffer, 0, bytesRead)
                );
            }

            bis.close();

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
FileInputStream
   │
   │  reads block of bytes
   ▼
BufferedInputStream
   │
   │  reads from internal buffer
   ▼
byte[1024]
   │
   ▼
Application
```

## Example 3: Using `mark()` and `reset()`

`BufferedInputStream` supports marking and resetting.

```java
import java.io.BufferedInputStream;
import java.io.ByteArrayInputStream;
import java.io.IOException;

public class Example {
    public static void main(String[] args) throws IOException {

        byte[] data = "ABCDEFG".getBytes();

        BufferedInputStream bis =
                new BufferedInputStream(
                        new ByteArrayInputStream(data)
                );

        System.out.print((char) bis.read()); // A
        System.out.print((char) bis.read()); // B

        bis.mark(100);

        System.out.print((char) bis.read()); // C
        System.out.print((char) bis.read()); // D

        bis.reset();

        System.out.print((char) bis.read()); // C
        System.out.print((char) bis.read()); // D

        bis.close();
    }
}
```

Output:

```text
ABCDCD
```

Conceptually:

```text
A B | C D E F G
      ↑
     mark()

A B | C D
      ↑
     reset()
      │
      └── C D again
```

## Key Difference

```text
FileInputStream
    ↓
Reads bytes directly from FILE

BufferedInputStream
    ↓
Wraps another InputStream
    ↓
Maintains an INTERNAL BUFFER
    ↓
Improves reading performance
```

The typical combination is:

```java
BufferedInputStream bis =
        new BufferedInputStream(
                new FileInputStream("input.txt")
        );
```

So, **`FileInputStream` provides the connection to the file, while `BufferedInputStream` provides buffering around that connection.**
