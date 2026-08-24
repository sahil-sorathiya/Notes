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

# Writer is an abstract class

```text
java.lang.Object
       │
       ▼
java.io.Writer  (abstract)
       │
       ├── BufferedWriter ✅
       │
       ├── CharArrayWriter ✅
       │
       ├── FilterWriter
       │
       ├── OutputStreamWriter
       │      │
       │      └── FileWriter ✅
       │
       ├── PipedWriter ✅
       │
       ├── PrintWriter ✅
       │
       ├── StringWriter ✅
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

```java id="3y0yqf"
// ==================== Writing Methods ====================

public void write(int c)
    throws IOException;

public void write(char[] cbuf)
    throws IOException;

public abstract void write(char[] cbuf, int off, int len)
    throws IOException;

public void write(String str)
    throws IOException;

public void write(String str, int off, int len)
    throws IOException;


// ==================== Stream Management ====================

public void flush()
    throws IOException;

public abstract void close()
    throws IOException;


// ==================== Append Methods ====================

public Writer append(char c)
    throws IOException;

public Writer append(CharSequence csq)
    throws IOException;

public Writer append(CharSequence csq, int start, int end)
    throws IOException;
```
