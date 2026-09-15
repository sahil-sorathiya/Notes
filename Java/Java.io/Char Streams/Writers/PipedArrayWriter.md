## `PipedWriter`

`PipedWriter` is a subclass of `Writer` used for **character-based communication between two threads**.

It is normally connected to a `PipedReader`.

```text
java.lang.Object
       │
       ▼
java.io.Writer
       │
       └── PipedWriter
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
// java.io.PipedWriter

public PipedWriter()
    throws IOException;

public PipedWriter(PipedReader snk)
    throws IOException;
```

The second constructor immediately connects the `PipedWriter` to the specified `PipedReader`.

## Important Methods

```java
// ==================== Connection ====================

public void connect(PipedReader snk)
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

## Example 2: Writing Multiple Characters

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
                char[] data =
                        "Hello Java".toCharArray();

                writer.write(data, 0, data.length);

                writer.close();

            } catch (IOException e) {
                e.printStackTrace();
            }
        });

        Thread consumer = new Thread(() -> {

            try {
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

        writer.connect(reader);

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
PipedOutputStream → PipedInputStream
        │
        └── bytes


PipedWriter → PipedReader
        │
        └── characters
```

So, **`PipedWriter` is the producer side, `PipedReader` is the consumer side, and the pipe allows one thread to send character data to another thread.**
