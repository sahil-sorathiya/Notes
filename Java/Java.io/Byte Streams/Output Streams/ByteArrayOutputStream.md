## `ByteArrayOutputStream`

`ByteArrayOutputStream` is a subclass of `OutputStream` used to **write bytes into a byte array in memory**.

```text
OutputStream
     │
     └── ByteArrayOutputStream
```

Unlike `FileOutputStream`, it **does not write data directly to a file**.

```text
Application
    │
    ▼
ByteArrayOutputStream
    │
    ▼
byte[] in memory
```

## Constructors

```java
public ByteArrayOutputStream();

public ByteArrayOutputStream(int size);
```

## Other Special Methods

```java
public void writeTo(OutputStream out);
```

The `size` constructor specifies the **initial size of the internal buffer**.

## Example 1: Writing byte-by-byte

```java
import java.io.ByteArrayOutputStream;
import java.io.IOException;

public class Example {
    public static void main(String[] args) throws IOException {

        ByteArrayOutputStream bos =
                new ByteArrayOutputStream();

        String data = "Hello Java";

        for (byte b : data.getBytes()) {
            bos.write(b);
        }

        byte[] result = bos.toByteArray();

        System.out.println(new String(result));

        bos.close();
    }
}
```

Output:

```text
Hello Java
```

Here:

```java
bos.write(b);
```

writes **one byte at a time into memory**.

## Example 2: Writing multiple bytes

```java
import java.io.ByteArrayOutputStream;
import java.io.IOException;

public class Example {
    public static void main(String[] args) throws IOException {

        ByteArrayOutputStream bos =
                new ByteArrayOutputStream();

        byte[] data = "Hello Java".getBytes();

        bos.write(data);

        byte[] result = bos.toByteArray();

        System.out.println(new String(result));

        bos.close();
    }
}
```

Output:

```text
Hello Java
```

Here:

```java
bos.write(data);
```

writes the entire byte array into the internal buffer.

## Example 3: Writing multiple pieces of data

This is one of the useful features of `ByteArrayOutputStream`.

```java
import java.io.ByteArrayOutputStream;
import java.io.IOException;

public class Example {
    public static void main(String[] args) throws IOException {

        ByteArrayOutputStream bos =
                new ByteArrayOutputStream();

        bos.write("Hello ".getBytes());
        bos.write("Java ".getBytes());
        bos.write("World".getBytes());

        byte[] result = bos.toByteArray();

        System.out.println(new String(result));

        bos.close();
    }
}
```

Output:

```text
Hello Java World
```

Conceptually:

```text
"Hello "
   ↓
ByteArrayOutputStream
   ↓
"Hello Java "
   ↓
ByteArrayOutputStream
   ↓
"Hello Java World"
```

The data keeps accumulating in the **internal byte array/buffer**.

## Example 4: `writeTo()` another OutputStream

You can transfer everything stored in `ByteArrayOutputStream` to another `OutputStream`.

```java
import java.io.ByteArrayOutputStream;
import java.io.FileOutputStream;
import java.io.IOException;

public class Example {
    public static void main(String[] args) throws IOException {

        ByteArrayOutputStream bos =
                new ByteArrayOutputStream();

        bos.write("Hello Java".getBytes());

        FileOutputStream fos =
                new FileOutputStream("output.txt");

        bos.writeTo(fos);

        fos.close();
        bos.close();
    }
}
```

Conceptually:

```text
ByteArrayOutputStream
        │
        │ writeTo()
        ▼
FileOutputStream
        │
        ▼
   output.txt
```

## Key Difference

```text
FileOutputStream
    ↓
Writes bytes to FILE

ByteArrayOutputStream
    ↓
Writes bytes to BYTE ARRAY in MEMORY
```

So, whenever you want to **collect/accumulate output in memory as a `byte[]`**, `ByteArrayOutputStream` is useful.
