## `PipedReader`

`PipedReader` is a subclass of `Reader` used for **character-based communication between two threads**.

It is normally connected to a `PipedWriter`.

```text
java.lang.Object
       │
       ▼
java.io.Reader
       │
       └── PipedReader
```

Conceptually:

```text
Thread 1
   │
   ▼
PipedWriter
   │
   │  character pipe
   ▼
PipedReader
   │
   ▼
Thread 2
```

## Constructors

```java
// java.io.PipedReader

public PipedReader()
    throws IOException;

public PipedReader(int pipeSize)
    throws IOException;

public PipedReader(PipedWriter src)
    throws IOException;

public PipedReader(
        PipedWriter src,
        int pipeSize
    )
    throws IOException;
```

The `pipeSize` specifies the size of the internal character buffer.

## Important Methods

```java
// ==================== Connection ====================

public void connect(PipedWriter src)
    throws IOException;
```

## Example 1: Communication Between Two Threads

```java
import java.io.PipedReader;
import java.io.PipedWriter;
import java.io.IOException;

public class Example {

    public static void main(String[] args)
            throws IOException, InterruptedException {

        PipedReader reader =
                new PipedReader();

        PipedWriter writer =
                new PipedWriter(reader);

        Thread producer = new Thread(() -> {

            try {
                String data = "Hello from Thread 1";

                writer.write(data);

                writer.close();

            } catch (IOException e) {
                e.printStackTrace();
            }
        });

        Thread consumer = new Thread(() -> {

            try {
                int ch;

                while ((ch = reader.read()) != -1) {
                    System.out.print((char) ch);
                }

                reader.close();

            } catch (IOException e) {
                e.printStackTrace();
            }
        });

        producer.start();
        consumer.start();

        producer.join();
        consumer.join();
    }
}
```

Output:

```text
Hello from Thread 1
```

Conceptually:

```text
             Thread 1
                │
                │ write()
                ▼
           PipedWriter
                │
                │
        Character Pipe
                │
                ▼
           PipedReader
                │
                │ read()
                ▼
             Thread 2
```

## Example 2: Reading Multiple Characters

```java
import java.io.PipedReader;
import java.io.PipedWriter;
import java.io.IOException;

public class Example {

    public static void main(String[] args)
            throws IOException, InterruptedException {

        PipedReader reader =
                new PipedReader();

        PipedWriter writer =
                new PipedWriter(reader);

        Thread producer = new Thread(() -> {

            try {
                writer.write("Hello Java");

                writer.close();

            } catch (IOException e) {
                e.printStackTrace();
            }
        });

        Thread consumer = new Thread(() -> {

            try {
                char[] buffer = new char[5];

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
        });

        producer.start();
        consumer.start();

        producer.join();
        consumer.join();
    }
}
```

Output:

```text
Hello Java
```

## Example 3: Connecting After Creation

You can create both streams separately and connect them later.

```java
import java.io.PipedReader;
import java.io.PipedWriter;
import java.io.IOException;

public class Example {

    public static void main(String[] args)
            throws IOException {

        PipedReader reader =
                new PipedReader();

        PipedWriter writer =
                new PipedWriter();

        reader.connect(writer);

        writer.write("Hello");

        writer.close();

        int ch;

        while ((ch = reader.read()) != -1) {
            System.out.print((char) ch);
        }

        reader.close();
    }
}
```

The connection is:

```text
PipedWriter
     │
     │ connect()
     ▼
PipedReader
```

## Key Difference

```text
PipedInputStream
    ↓
Byte-based communication
    ↓
PipedOutputStream


PipedReader
    ↓
Character-based communication
    ↓
PipedWriter
```

So:

```text
PipedOutputStream → PipedInputStream
        │
        └── bytes


PipedWriter → PipedReader
        │
        └── characters
```

The most common combination is:

```java
PipedReader reader =
        new PipedReader();

PipedWriter writer =
        new PipedWriter(reader);
```

So, **`PipedWriter` is the producer side, `PipedReader` is the consumer side, and the pipe allows one thread to send character data to another thread.**
