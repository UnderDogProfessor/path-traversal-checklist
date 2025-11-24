# Absolute Path Bypass

Some applications try to prevent directory traversal attacks by blocking patterns like `../` or `..\`. While this may stop simple traversal attempts, it does **not** protect against attackers who provide a **full, absolute path**.

An absolute path begins at the root of the filesystem (for example `/etc/passwd` on Linux or `C:\Windows\win.ini` on Windows). When a user supplies an absolute path, the operating system ignores the application's “default directory” and navigates directly to the file specified.

This makes absolute path bypass one of the simplest — and most overlooked — ways to exploit a poorly implemented file-load feature.

---

## Why This Vulnerability Happens

Many applications assume all filenames will be *relative* to a specific working directory.  
For example:

```
/var/www/images/
```

A backend might construct file paths like:

```python
path = IMAGES_DIR + user_supplied_filename
```

When the filename is something normal like `cat.png`, everything behaves as expected:

```
/var/www/images/cat.png
```

However, if an attacker supplies:

```
/etc/passwd
```

The operating system resolves the path as:

```
/etc/passwd
```

The application’s intended base directory (`/var/www/images/`) becomes irrelevant — the absolute path takes priority.

---

## Why Filters Often Fail

Developers sometimes rely on rules such as:

- “Block `../`”
- “Reject path traversal sequences”
- “Prevent encoded dot-dot patterns”

But if the attacker never uses traversal sequences, these filters do nothing.

Example:

```
filename=/etc/passwd
```

No traversal.  
No dots.  
No encoded slashes.  
But still fully exploitable.

---

## Real-World Scenario (General Example)

Imagine an online store that retrieves product images using a URL like:

```
/product/image?filename=chair.png
```

If the backend code treats the filename as relative to:

```
/app/static/images/
```

Attackers can perform a simple absolute path bypass:

```
/product/image?filename=/etc/passwd
```

If the server doesn’t verify whether the path stays within the images directory, it ends up serving system files instead.

---

## Why This Is Dangerous

Absolute path bypass allows attackers to read:

- System account information  
- Configuration files  
- Application secrets  
- Logs containing sensitive data  
- Source code or environment variables  

This often leads to further compromise, especially when credentials or API keys are stored in readable locations.

---

## Key Points to Remember

- Blocking traversal sequences does **not** stop absolute paths.  
- The filesystem resolves absolute paths regardless of the app’s base directory.  
- Any file the web server user can read becomes accessible.  
- Proper validation must ensure the final resolved path stays within the allowed directory.  

---

## In a Testing Checklist, You Should Always Try:

1. Provide a simple absolute path appropriate for the target OS  
2. Confirm whether the server ignores its intended working directory  
3. Test OS-specific variants (Linux `/etc/passwd`, Windows `C:\Windows\win.ini`)  
4. Observe whether filters block traversal patterns only  
5. Test normalized and encoded absolute paths if needed  

---

This page is part of the **Common Obstacles** category and explains one of the most frequent — and most overlooked — bypass techniques attackers use when path traversal blocking is incomplete.
