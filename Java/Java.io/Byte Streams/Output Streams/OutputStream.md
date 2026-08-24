# Types of Streams

```text
java.io
│
└── Streams
    │
    ├── Byte Streams
    │   │
    │   ├── InputStream
    │   │   └── InputStream subclasses
    │   │
    │   └── OutputStream
    │       └── OutputStream subclasses
    │
    └── Character Streams
        │
        ├── Reader
        │   └── Reader subclasses
        │
        └── Writer
            └── Writer subclasses
```

# OutputStream is an abstract class

```text
java.lang.Object
       │
       ▼
java.io.OutputStream (abstract)
       │
       ├── ByteArrayOutputStream ✅
       │
       ├── FileOutputStream ✅
       │
       ├── FilterOutputStream
       │      │
       │      ├── BufferedOutputStream ✅
       │      │
       │      ├── DataOutputStream ✅
       │      │
       │      └── PrintStream ✅
       │
       ├── ObjectOutputStream ✅
       │
       ├── PipedOutputStream ✅
       │
       └── SequenceOutputStream
```

## Examples

| Data    | Usually use                    |
| ------- | ------------------------------ |
| `.txt`  | `Reader` / `Writer`            |
| `.csv`  | `Reader` / `Writer`            |
| `.json` | `Reader` / `Writer`            |
| `.xml`  | `Reader` / `Writer`            |
| `.java` | `Reader` / `Writer`            |
| `.jpg`  | `InputStream` / `OutputStream` |
| `.png`  | `InputStream` / `OutputStream` |
| `.pdf`  | `InputStream` / `OutputStream` |
| `.mp3`  | `InputStream` / `OutputStream` |
| `.zip`  | `InputStream` / `OutputStream` |

## Methods

```java
// java.io.OutputStream

// ==================== Writing Methods ====================

public abstract void write(int b);

public void write(byte[] b);

public void write(byte[] b, int off, int len);


// ==================== Stream / Resource Management ====================

public void flush();

public void close();
```
