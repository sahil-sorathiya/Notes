## `DataOutputStream`

`DataOutputStream` is a subclass of `FilterOutputStream` used to **write Java primitive data types into an underlying byte stream**.

```text
OutputStream
     │
     └── FilterOutputStream
             │
             └── DataOutputStream
```

It is commonly used together with `DataInputStream`:

```text
Primitive Data
     │
     ▼
DataOutputStream
     │
     ▼
byte stream / file
     │
     ▼
DataInputStream
     │
     ▼
Primitive Data
```

## Constructor

```java
// java.io.DataOutputStream

public DataOutputStream(OutputStream out);
```

It accepts another `OutputStream` as its underlying destination.

For example:

```java
DataOutputStream dos =
        new DataOutputStream(
                new FileOutputStream("data.dat")
        );
```

## Important Methods

```java
// ==================== Primitive Data Writing ====================

public final void writeBoolean(boolean v)
    throws IOException;

public final void writeByte(int v)
    throws IOException;

public final void writeShort(int v)
    throws IOException;

public final void writeChar(int v)
    throws IOException;

public final void writeInt(int v)
    throws IOException;

public final void writeLong(long v)
    throws IOException;

public final void writeFloat(float v)
    throws IOException;

public final void writeDouble(double v)
    throws IOException;

public final void writeBytes(String s)
    throws IOException;

public final void writeChars(String s)
    throws IOException;

public final void writeUTF(String s)
    throws IOException;
```

## Example 1: Writing Primitive Data

```java
import java.io.DataOutputStream;
import java.io.FileOutputStream;
import java.io.IOException;

public class Example {
    public static void main(String[] args) {

        try {
            DataOutputStream dos =
                    new DataOutputStream(
                            new FileOutputStream("data.dat")
                    );

            dos.writeInt(25);
            dos.writeDouble(50000.50);
            dos.writeBoolean(true);
            dos.writeUTF("Hello Java");

            dos.close();

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

The important part is:

```java
dos.writeInt(25);
dos.writeDouble(50000.50);
dos.writeBoolean(true);
dos.writeUTF("Hello Java");
```

These values are converted into their **binary representation** and written to the underlying stream.

## Example 2: Reading the Data Back

The data written by `DataOutputStream` can be read using `DataInputStream`.

```java
import java.io.DataInputStream;
import java.io.FileInputStream;
import java.io.IOException;

public class Example {
    public static void main(String[] args) {

        try {
            DataInputStream dis =
                    new DataInputStream(
                            new FileInputStream("data.dat")
                    );

            int age = dis.readInt();
            double salary = dis.readDouble();
            boolean active = dis.readBoolean();
            String name = dis.readUTF();

            System.out.println(age);
            System.out.println(salary);
            System.out.println(active);
            System.out.println(name);

            dis.close();

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

Conceptually:

```text
DataOutputStream                 DataInputStream

writeInt(25)          ────────►  readInt()
writeDouble(50000.5)  ────────►  readDouble()
writeBoolean(true)    ────────►  readBoolean()
writeUTF("Hello")     ────────►  readUTF()
```

**The order and data types must match.**

## Example 3: Writing Different Primitive Types

```java
import java.io.DataOutputStream;
import java.io.FileOutputStream;
import java.io.IOException;

public class Example {
    public static void main(String[] args) {

        try {
            DataOutputStream dos =
                    new DataOutputStream(
                            new FileOutputStream("data.dat")
                    );

            dos.writeByte(10);
            dos.writeShort(1000);
            dos.writeInt(100000);
            dos.writeLong(100000L);
            dos.writeFloat(10.5f);
            dos.writeDouble(99.99);
            dos.writeChar('A');
            dos.writeBoolean(true);

            dos.close();

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

So:

```text
DataOutputStream
│
├── writeBoolean()
├── writeByte()
├── writeShort()
├── writeChar()
├── writeInt()
├── writeLong()
├── writeFloat()
├── writeDouble()
└── writeUTF()
```

## Example 4: Writing a Byte Array

`DataOutputStream` can also write raw bytes because it inherits methods from `OutputStream`.

```java
import java.io.DataOutputStream;
import java.io.FileOutputStream;
import java.io.IOException;

public class Example {
    public static void main(String[] args) {

        try {
            DataOutputStream dos =
                    new DataOutputStream(
                            new FileOutputStream("data.dat")
                    );

            byte[] data = "Hello Java".getBytes();

            dos.write(data);

            dos.close();

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

Here:

```java
dos.write(data);
```

writes the bytes directly.

Whereas:

```java
dos.writeInt(100);
```

writes an `int` in its binary representation.

## Key Difference

```text
FileOutputStream
    ↓
Writes RAW BYTES

DataOutputStream
    ↓
Wraps another OutputStream
    ↓
Converts Java primitive values
into their binary representation
    ↓
Writes those bytes
```

Typical combination:

```java
DataOutputStream dos =
        new DataOutputStream(
                new FileOutputStream("data.dat")
        );
```

So, **`FileOutputStream` provides the byte destination, while `DataOutputStream` provides convenient methods for writing Java primitive data types.**
