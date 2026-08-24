## `ObjectInputStream`

`ObjectInputStream` is a subclass of `InputStream` used to **read Java objects from a byte stream**. This process is called **deserialization**.

```text
InputStream
     │
     └── ObjectInputStream
```

It is commonly used with `ObjectOutputStream`:

```text
Object
  │
  ▼
ObjectOutputStream
  │
  ▼
byte stream / file
  │
  ▼
ObjectInputStream
  │
  ▼
Object
```

The class being read must generally implement `Serializable`.

## Constructors

```java
// java.io.ObjectInputStream

public ObjectInputStream(InputStream in)
    throws IOException;
```

It accepts another `InputStream` as its underlying source.

For example:

```java
ObjectInputStream ois =
        new ObjectInputStream(
                new FileInputStream("person.dat")
        );
```

## Important Implemented Methods

```java
// ==================== Object Reading ====================

public final Object readObject()
    throws IOException, ClassNotFoundException;

public Object readUnshared()
    throws IOException, ClassNotFoundException;


// ==================== Primitive Data Reading ====================

public boolean readBoolean()
    throws IOException;

public byte readByte()
    throws IOException;

public int readInt()
    throws IOException;

public long readLong()
    throws IOException;

public float readFloat()
    throws IOException;

public double readDouble()
    throws IOException;

public char readChar()
    throws IOException;

public short readShort()
    throws IOException;

public int readUnsignedByte()
    throws IOException;

public int readUnsignedShort()
    throws IOException;

public String readUTF()
    throws IOException;
```

## Example 1: Reading an Object

Suppose we have a `Person` class:

```java
import java.io.Serializable;

class Person implements Serializable {

    String name;
    int age;

    Person(String name, int age) {
        this.name = name;
        this.age = age;
    }
}
```

Assume the object was previously written using `ObjectOutputStream`.

```java
import java.io.FileInputStream;
import java.io.ObjectInputStream;
import java.io.IOException;

public class Example {
    public static void main(String[] args) {

        try {
            ObjectInputStream ois =
                    new ObjectInputStream(
                            new FileInputStream("person.dat")
                    );

            Person p = (Person) ois.readObject();

            System.out.println(p.name);
            System.out.println(p.age);

            ois.close();

        } catch (IOException | ClassNotFoundException e) {
            e.printStackTrace();
        }
    }
}
```

If the file contains:

```text
Person("Sahil", 25)
```

then:

```java
Person p = (Person) ois.readObject();
```

reconstructs the `Person` object.

## Example 2: Reading Multiple Objects

```java
import java.io.FileInputStream;
import java.io.ObjectInputStream;
import java.io.IOException;

public class Example {
    public static void main(String[] args) {

        try {
            ObjectInputStream ois =
                    new ObjectInputStream(
                            new FileInputStream("people.dat")
                    );

            Person p1 = (Person) ois.readObject();
            Person p2 = (Person) ois.readObject();

            System.out.println(p1.name);
            System.out.println(p2.name);

            ois.close();

        } catch (IOException | ClassNotFoundException e) {
            e.printStackTrace();
        }
    }
}
```

Conceptually:

```text
people.dat
    │
    ▼
ObjectInputStream
    │
    ├── readObject() → Person 1
    │
    └── readObject() → Person 2
```

## Example 3: Reading Primitive Data

`ObjectInputStream` also implements `DataInput`, so it can read primitive values.

```java
import java.io.FileInputStream;
import java.io.ObjectInputStream;
import java.io.IOException;

public class Example {
    public static void main(String[] args) {

        try {
            ObjectInputStream ois =
                    new ObjectInputStream(
                            new FileInputStream("data.dat")
                    );

            int age = ois.readInt();
            double salary = ois.readDouble();
            boolean active = ois.readBoolean();

            System.out.println(age);
            System.out.println(salary);
            System.out.println(active);

            ois.close();

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

So `ObjectInputStream` can read both:

```text
Objects
   ↓
readObject()

Primitive data
   ↓
readInt()
readDouble()
readBoolean()
...
```

## Key Difference

```text
FileInputStream
    ↓
Reads raw BYTES from a file

ObjectInputStream
    ↓
Reads and reconstructs JAVA OBJECTS
from a byte stream
```

The most important method to remember is:

```java
Object obj = ois.readObject();
```

This is the core method used for **deserialization**.
