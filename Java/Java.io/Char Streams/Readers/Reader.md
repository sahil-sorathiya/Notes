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


# Reader is an abstract class

```text
java.lang.Object
       │
       ▼
java.io.Reader  (abstract)
       │
       ├── BufferedReader ✅
       │
       ├── CharArrayReader ✅
       │
       ├── FilterReader
       │      │
       │      └── PushbackReader
       │
       ├── InputStreamReader
       │      │
       │      └── FileReader ✅
       │
       ├── PipedReader ✅
       │
       ├── StringReader ✅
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

## Important Methods

```java id="9yq5eq"
// ==================== Reading Methods ====================

public int read()
    throws IOException;

public int read(char[] cbuf)
    throws IOException;

public abstract int read(char[] cbuf, int off, int len)
    throws IOException;

public int read(CharBuffer target)
    throws IOException;

public long read(CharBuffer target)
    throws IOException;


// ==================== Bulk Reading ====================

public long skip(long n)
    throws IOException;

public boolean ready()
    throws IOException;

public boolean markSupported();


// ==================== Mark / Reset ====================

public void mark(int readAheadLimit)
    throws IOException;

public void reset()
    throws IOException;


// ==================== Resource Management ====================

public abstract void close()
    throws IOException;
```

Additionally, modern Java versions provide:

```java id="t5phqg"
public long transferTo(Writer out)
    throws IOException;

public long skip(long n)
    throws IOException;
```
