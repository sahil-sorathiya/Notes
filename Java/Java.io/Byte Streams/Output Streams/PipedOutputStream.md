## `PipedOutputStream`

`PipedOutputStream` is a subclass of `OutputStream` used for **communication between two threads**.

It is normally connected to a `PipedInputStream`.

```text
OutputStream
     │
     └── PipedOutputStream
```

The basic idea is:

```text
Thread 1
   │
   ▼
PipedOutputStream
   │
   │  pipe
   ▼
PipedInputStream
   │
   ▼
Thread 2
```

One thread writes data into `PipedOutputStream`, while another thread reads that data from `PipedInputStream`.

## Constructors

```java
// java.io.PipedOutputStream

public PipedOutputStream()
    throws IOException;

public PipedOutputStream(PipedInputStream snk)
    throws IOException;
```

The second constructor immediately connects the `PipedOutputStream` to the specified `PipedInputStream`.

## Important Methods

```java
// ==================== Connection ====================

public void connect(PipedInputStream snk)
    throws IOException;
```

## Example 1: Communication Between Two Threads

```java
import java.io.PipedInputStream;
import java.io.PipedOutputStream;
import java.io.IOException;

public class Example {

    public static void main(String[] args)
            throws IOException, InterruptedException {

        PipedInputStream pis =
                new PipedInputStream();

        PipedOutputStream pos =
                new PipedOutputStream(pis);

        Thread writer = new Thread(() -> {

            try {
                String data = "Hello from Thread 1";

                pos.write(data.getBytes());

                pos.close();

            } catch (IOException e) {
                e.printStackTrace();
            }
        });

        Thread reader = new Thread(() -> {

            try {
                int data;

                while ((data = pis.read()) != -1) {
                    System.out.print((char) data);
                }

                pis.close();

            } catch (IOException e) {
                e.printStackTrace();
            }
        });

        writer.start();
        reader.start();

        writer.join();
        reader.join();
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
       PipedOutputStream
                │
                │
              PIPE
                │
                ▼
        PipedInputStream
                │
                │ read()
                ▼
             Thread 2
```

## Example 2: Writing Multiple Bytes

```java
import java.io.PipedInputStream;
import java.io.PipedOutputStream;
import java.io.IOException;

public class Example {

    public static void main(String[] args)
            throws IOException, InterruptedException {

        PipedInputStream pis =
                new PipedInputStream();

        PipedOutputStream pos =
                new PipedOutputStream(pis);

        Thread writer = new Thread(() -> {

            try {
                byte[] data =
                        "Hello Java".getBytes();

                pos.write(data, 0, data.length);

                pos.close();

            } catch (IOException e) {
                e.printStackTrace();
            }
        });

        Thread reader = new Thread(() -> {

            try {
                byte[] buffer = new byte[1024];

                int bytesRead;

                while ((bytesRead =
                        pis.read(buffer)) != -1) {

                    System.out.print(
                            new String(
                                    buffer,
                                    0,
                                    bytesRead
                            )
                    );
                }

                pis.close();

            } catch (IOException e) {
                e.printStackTrace();
            }
        });

        writer.start();
        reader.start();

        writer.join();
        reader.join();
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
import java.io.PipedInputStream;
import java.io.PipedOutputStream;
import java.io.IOException;

public class Example {

    public static void main(String[] args)
            throws IOException {

        PipedInputStream pis =
                new PipedInputStream();

        PipedOutputStream pos =
                new PipedOutputStream();

        pos.connect(pis);

        pos.write("Hello".getBytes());

        pos.close();

        int data;

        while ((data = pis.read()) != -1) {
            System.out.print((char) data);
        }

        pis.close();
    }
}
```

Output:

```text
Hello
```

The connection is:

```text
PipedOutputStream
        │
        │ connect()
        ▼
PipedInputStream
```

## Important Behavior

`PipedOutputStream` is different from `FileOutputStream`.

```text
FileOutputStream
    ↓
Writes to FILE

PipedOutputStream
    ↓
Writes to PIPE
    ↓
Data goes to PipedInputStream
    ↓
Usually consumed by another THREAD
```

The most common combination is:

```java
PipedInputStream pis =
        new PipedInputStream();

PipedOutputStream pos =
        new PipedOutputStream(pis);
```

So, **`PipedOutputStream` is the producer side, `PipedInputStream` is the consumer side, and the pipe allows one thread to send data to another thread.**
