## `DataInputStream`

`DataInputStream` is a subclass of `FilterInputStream` used to **read Java primitive data types from an underlying byte stream**.

```text
InputStream
     │
     └── FilterInputStream
             │
             └── DataInputStream
```

It is commonly used together with `DataOutputStream`:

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
// java.io.DataInputStream

public DataInputStream(InputStream in);
```

It accepts another `InputStream` as its underlying source.

For example:

```java
DataInputStream dis =
        new DataInputStream(
                new FileInputStream("data.dat")
        );
```

## Important Methods

```java
// ==================== Primitive Data Reading ====================

public boolean readBoolean()
    throws IOException;

public byte readByte()
    throws IOException;

public int readUnsignedByte()
    throws IOException;

public short readShort()
    throws IOException;

public int readUnsignedShort()
    throws IOException;

public char readChar()
    throws IOException;

public int readInt()
    throws IOException;

public long readLong()
    throws IOException;

public float readFloat()
    throws IOException;

public double readDouble()
    throws IOException;

public String readUTF()
    throws IOException;


// ==================== Array / Bulk Reading ====================

public void readFully(byte[] b)
    throws IOException;

public void readFully(byte[] b, int off, int len)
    throws IOException;

public int skipBytes(int n)
    throws IOException;
```

## Example 1: Reading Primitive Data

Suppose the file was written using `DataOutputStream`:

```java
DataOutputStream dos =
        new DataOutputStream(
                new FileOutputStream("data.dat")
        );

dos.writeInt(25);
dos.writeDouble(50000.50);
dos.writeBoolean(true);
dos.writeUTF("Hello Java");

dos.close();
```

We can read the same data using `DataInputStream`:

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

Output:

```text
25
50000.5
true
Hello Java
```

The important point is that the **reading order must match the writing order**.

```text
DataOutputStream                 DataInputStream

writeInt(25)          ────────►  readInt()
writeDouble(50000.5)  ────────►  readDouble()
writeBoolean(true)    ────────►  readBoolean()
writeUTF("Hello")     ────────►  readUTF()
```

## Example 2: Reading an Array Completely

`readFully()` keeps reading until the requested number of bytes has been read or an exception occurs.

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

            byte[] buffer = new byte[10];

            dis.readFully(buffer);

            System.out.println(
                    new String(buffer)
            );

            dis.close();

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

Difference:

```text
read()
    ↓
May read fewer bytes

readFully()
    ↓
Attempts to read EXACTLY the requested number of bytes
```

## Example 3: Reading Different Primitive Types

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

            byte b = dis.readByte();
            short s = dis.readShort();
            int i = dis.readInt();
            long l = dis.readLong();
            float f = dis.readFloat();
            double d = dis.readDouble();
            char c = dis.readChar();
            boolean flag = dis.readBoolean();

            dis.close();

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

So:

```text
DataInputStream
│
├── readBoolean()
├── readByte()
├── readShort()
├── readChar()
├── readInt()
├── readLong()
├── readFloat()
├── readDouble()
└── readUTF()
```

## Key Difference

```text
FileInputStream
    ↓
Reads RAW BYTES

DataInputStream
    ↓
Wraps another InputStream
    ↓
Interprets bytes as JAVA PRIMITIVE TYPES
```

For example:

```java
int age = dis.readInt();
```

Instead of manually combining four bytes, `DataInputStream` interprets the bytes and returns an `int`.

The typical combination is:

```java
DataInputStream dis =
        new DataInputStream(
                new FileInputStream("data.dat")
        );
```

So, **`FileInputStream` provides the byte source, while `DataInputStream` provides convenient methods for reading primitive Java data types from that source.**
