# Null Byte Bypass for File Extension Validation

Some applications try to protect themselves by restricting which file extensions users are allowed to request. For example, an image viewer might only allow filenames ending in `.png`, `.jpg`, or `.gif`. This check is often performed by inspecting the end of the filename before the server attempts to read the file from disk.

However, if the validation is implemented incorrectly, it’s sometimes possible to bypass it using a *null byte*.

A null byte (`%00`) is a special character historically used in low-level languages to mark the end of a string. In some server-side environments, anything that appears **after** a null byte is ignored by the filesystem functions, even if the application’s validation still sees the full string.

This creates a mismatch:

- The **application** sees:  
  `secret.txt%00.png`  
  and thinks it ends with `.png` → allowed.

- The **filesystem** sees:  
  `secret.txt`  
  because everything after `%00` is cut off → unsafe file is loaded.

This discrepancy allows attackers to request files that should normally be blocked by extension validation.

### Simple Example

If the server checks that the filename ends with `.png`, an attacker might send:

```
?filename=/etc/passwd%00.png
```

The application thinks it is working with a PNG file, but the server may interpret it as `/etc/passwd`.

### Why This Works

Null byte issues happen when:

- The extension validation is done using string operations (e.g., checking the last characters of the input).
- The actual file read is performed by a function that stops reading at the null byte.
- The developer assumes the validation logic and file-access logic behave the same way.

These differences create an opportunity for attackers to bypass security checks.

### Modern Considerations

Most modern languages and frameworks have patched null byte handling, reducing how often this vulnerability appears. However, it can still occur in:

- Legacy codebases
- Older libraries that rely on C functions under the hood
- File-handling systems written in lower-level languages
- Custom-built validation logic that assumes input is always safe

### Key Takeaways

- Null bytes can terminate strings unexpectedly at the filesystem level.
- The application’s “safe extension” validation may not match how files are actually read.
- If the backend stops processing at `%00`, attackers may access files outside the allowed scope.
- Always validate paths using canonicalization, not simple suffix checks.

