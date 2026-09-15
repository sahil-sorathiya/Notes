## `ByteArrayInputStream`

`ByteArrayInputStream` is a subclass of `InputStream` used to **read bytes from a byte array in memory**.

```text
InputStream
     │
     └── ByteArrayInputStream
```

Unlike `FileInputStream`, it **does not read data from a file**.

```text
byte[]
  │
  ▼
ByteArrayInputStream
  │
  ▼
read()
```

## Constructors

```java
public ByteArrayInputStream(byte[] buf);

public ByteArrayInputStream(byte[] buf, int offset, int length);
```

The second constructor lets you read only a portion of the byte array.

## Example 1: Reading byte-by-byte

```java
import java.io.ByteArrayInputStream;
import java.io.IOException;

public class Example {
    public static void main(String[] args) throws IOException {

        byte[] data = "Hello Java".getBytes();

        ByteArrayInputStream bis =
                new ByteArrayInputStream(data);

        int ch;

        while ((ch = bis.read()) != -1) {
            System.out.print((char) ch);
        }

        bis.close();
    }
}
```

Output:

```text
Hello Java
```

## Example 2: Reading multiple bytes

This is a more practical example:

```java
import java.io.ByteArrayInputStream;
import java.io.IOException;

public class Example {
    public static void main(String[] args) throws IOException {

        byte[] data = "Hello Java".getBytes();

        ByteArrayInputStream bis =
                new ByteArrayInputStream(data);

        byte[] buffer = new byte[5];

        int bytesRead;

        while ((bytesRead = bis.read(buffer)) != -1) {
            System.out.print(
                new String(buffer, 0, bytesRead)
            );
        }

        bis.close();
    }
}
```

Output:

```text
Hello Java
```

Here:

```java
bis.read(buffer);
```

reads **multiple bytes at once**, rather than one byte at a time.

## Example 3: Reading only part of an array

```java
byte[] data = "Hello Java".getBytes();

// Start from index 6 and read 4 bytes
ByteArrayInputStream bis =
        new ByteArrayInputStream(data, 6, 4);

int ch;

while ((ch = bis.read()) != -1) {
    System.out.print((char) ch);
}
```

Output:

```text
Java
```

Because:

```text
"Hello Java"
       ↑
       index 6
       
J a v a
└──────┘
  4 bytes
```

So, whenever you **already have data in a `byte[]` and want to treat that data as an `InputStream`**, `ByteArrayInputStream` is useful.
