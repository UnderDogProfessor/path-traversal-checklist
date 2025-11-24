# 02 – Reading Arbitrary Files via Path Traversal

Some web applications allow users to request files stored on the server. A common example is when a site loads product images, documents, or user-uploaded content by taking a filename from a query parameter. If the application directly combines this filename with a directory path on the server, it may unintentionally expose files that were never meant to be accessible.

---

## How the Problem Begins

Consider a web application that displays product images.  
The page might load an item like this:

```
<img src="/loadImage?filename=218.png">
```

On the server, image files are stored in:

```
/var/www/images/
```

To serve the file, the backend builds a path:

```
/var/www/images/ + filename_from_user
```

So a normal request returns:

```
/var/www/images/218.png
```

At this point, everything works as expected — **if** the filename is safe.

---

## When Attackers Take Control of the Path

If the application does **not** validate the `filename` parameter, an attacker can intentionally supply path-changing sequences. These sequences instruct the filesystem to move “up” directories.

For example:

```
../../../etc/passwd
```

If this is allowed, the resulting path becomes:

```
/var/www/images/../../../etc/passwd
```

The operating system resolves this to:

```
/etc/passwd
```

This means the application unintentionally allows users to read **any file the web server has permission to access**, simply by navigating out of the intended directory.

---

## What Makes This Dangerous?

A successful exploit might reveal sensitive files such as:

- Server configuration files  
- Credentials stored in environment files  
- Keys or tokens used by the application  
- Logs with user data  
- Source code of the backend  

Once attackers can read arbitrary files, they may be able to gather enough information to escalate their attack or compromise the entire system.

---

## Different Behavior on Windows Systems

On Windows servers, directory traversal works differently because the filesystem uses backslashes. However, many frameworks normalize both slashes and backslashes, which allows traversal using:

```
..\..\..\windows\win.ini
```

This means Windows is also vulnerable if the underlying application does not sanitize user input.

---

## Summary

A file-serving endpoint becomes dangerous when:

1. User input is added directly to a filesystem path  
2. The application trusts the filename parameter  
3. No validation or canonicalization is performed  
4. The server relies on the filesystem to resolve the path  

As a result, attackers can move outside the intended directory and read files that should never be exposed.

---

