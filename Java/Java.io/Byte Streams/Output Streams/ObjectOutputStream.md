## `ObjectOutputStream`

`ObjectOutputStream` is a subclass of `OutputStream` used to **write Java objects into a byte stream**. This process is called **serialization**.

```text
OutputStream
     │
     └── ObjectOutputStream
```

It is commonly used with `ObjectInputStream`:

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

The class being written must generally implement `Serializable`.

## Constructors

```java
// java.io.ObjectOutputStream

public ObjectOutputStream(OutputStream out)
    throws IOException;
```

It accepts another `OutputStream` as its underlying destination.

For example:

```java
ObjectOutputStream oos =
        new ObjectOutputStream(
                new FileOutputStream("person.dat")
        );
```

## Important Methods

```java
// ==================== Object Writing ====================

public final void writeObject(Object obj)
    throws IOException;

public void writeUnshared(Object obj)
    throws IOException;


// ==================== Primitive Data Writing ====================

public void writeBoolean(boolean v)
    throws IOException;

public void writeByte(int v)
    throws IOException;

public void writeShort(int v)
    throws IOException;

public void writeChar(int v)
    throws IOException;

public void writeInt(int v)
    throws IOException;

public void writeLong(long v)
    throws IOException;

public void writeFloat(float v)
    throws IOException;

public void writeDouble(double v)
    throws IOException;

public void writeBytes(String s)
    throws IOException;

public void writeChars(String s)
    throws IOException;

public void writeUTF(String s)
    throws IOException;
```

## Example 1: Writing an Object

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

Now we can serialize the object:

```java
import java.io.FileOutputStream;
import java.io.ObjectOutputStream;
import java.io.IOException;

public class Example {
    public static void main(String[] args) {

        try {
            Person p = new Person("Sahil", 25);

            ObjectOutputStream oos =
                    new ObjectOutputStream(
                            new FileOutputStream("person.dat")
                    );

            oos.writeObject(p);

            oos.close();

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

The important part is:

```java
oos.writeObject(p);
```

This converts the object's state into a **serialized byte stream**.

## Example 2: Writing Multiple Objects

```java
import java.io.FileOutputStream;
import java.io.ObjectOutputStream;
import java.io.IOException;

public class Example {
    public static void main(String[] args) {

        try {
            ObjectOutputStream oos =
                    new ObjectOutputStream(
                            new FileOutputStream("people.dat")
                    );

            Person p1 = new Person("Sahil", 25);
            Person p2 = new Person("Rahul", 30);

            oos.writeObject(p1);
            oos.writeObject(p2);

            oos.close();

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

Conceptually:

```text
Person 1
   │
   ▼
writeObject()
   │
   ▼
Person 2
   │
   ▼
writeObject()
   │
   ▼
people.dat
```

Later, `ObjectInputStream` can read them in the same order:

```java
Person p1 = (Person) ois.readObject();
Person p2 = (Person) ois.readObject();
```

## Example 3: Writing Primitive Data

`ObjectOutputStream` also implements `DataOutput`, so it can write primitive values.

```java
import java.io.FileOutputStream;
import java.io.ObjectOutputStream;
import java.io.IOException;

public class Example {
    public static void main(String[] args) {

        try {
            ObjectOutputStream oos =
                    new ObjectOutputStream(
                            new FileOutputStream("data.dat")
                    );

            oos.writeInt(25);
            oos.writeDouble(50000.50);
            oos.writeBoolean(true);
            oos.writeUTF("Hello Java");

            oos.close();

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

So `ObjectOutputStream` can write both:

```text
Objects
   ↓
writeObject()

Primitive data
   ↓
writeInt()
writeDouble()
writeBoolean()
writeUTF()
...
```

## Example 4: Serialization with `transient`

A `transient` field is **not serialized**.

```java
import java.io.Serializable;

class Person implements Serializable {

    String name;
    transient int age;

    Person(String name, int age) {
        this.name = name;
        this.age = age;
    }
}
```

If:

```java
Person p = new Person("Sahil", 25);
oos.writeObject(p);
```

then:

```text
name → serialized
age  → NOT serialized
```

After deserialization, `age` will have its default value:

```text
int → 0
```

## Key Difference

```text
FileOutputStream
    ↓
Writes raw BYTES to a file

ObjectOutputStream
    ↓
Writes JAVA OBJECTS
    ↓
Converts object state into byte stream
    ↓
Can be stored in a file / network stream
```

The typical combination is:

```java
ObjectOutputStream oos =
        new ObjectOutputStream(
                new FileOutputStream("person.dat")
        );
```

So, **`FileOutputStream` provides the destination, while `ObjectOutputStream` provides object serialization on top of that stream.**
