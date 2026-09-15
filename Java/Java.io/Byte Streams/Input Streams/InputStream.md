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

# InputStream is an abstract class

```text
java.lang.Object
       │
       ▼
java.io.InputStream  (abstract)
       │
       ├── ByteArrayInputStream ✅
       │
       ├── FileInputStream ✅
       │
       ├── FilterInputStream
       │      │
       │      ├── BufferedInputStream ✅
       │      │
       │      ├── DataInputStream ✅
       │      │
       │      └── PushbackInputStream
       │
       ├── ObjectInputStream ✅
       │
       ├── PipedInputStream ✅
       │
       ├── SequenceInputStream
       │
       ├── StringBufferInputStream  [Deprecated]
       │
       └── ... other specialized implementations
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
// java.io.InputStream

// ==================== Importent Reading Methods ====================

public abstract int read();

public int read(byte[] b);

public int read(byte[] b, int off, int len);

// ==================== Other Reading Methods ====================

public byte[] readAllBytes();

public byte[] readNBytes(int len);

public int readNBytes(byte[] b, int off, int len);

public long transferTo(OutputStream out);


// ==================== Position / Stream State Methods ====================

public long skip(long n);

public void skipNBytes(long n);

public int available();

public synchronized void mark(int readlimit);

public synchronized void reset();

public boolean markSupported();


// ==================== Resource Management ====================

public void close();
```


