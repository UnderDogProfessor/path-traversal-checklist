# 03 – Common Obstacles When Exploiting Path Traversal

Not every path traversal vulnerability is straightforward.  
Modern applications often include partial filters or basic checks that *seem* to block malicious file paths. However, many of these protections are incomplete, inconsistent, or easy to bypass.

This section explains the typical barriers attackers run into — and why those barriers often fail in real-world systems.

---

## 1. Applications That “Strip Out” Traversal Sequences

Some servers try to remove dangerous substrings like:

```
../
..\ 
```

At first glance, this sounds safe.  
But in practice, attackers rarely rely on the plain `../` pattern.

### Why stripping fails
- Many encodings still represent the same traversal sequence  
- Blacklists don’t account for mixed or double-encoded payloads  
- App removes **only one instance**, and attackers send many  
- Filtering happens **before** the filesystem normalizes the path

### Real example scenario

A developer adds this defensive code:

```js
filename = filename.replace("../", "");
```

But attackers send:

```
..%2f..%2fsecret.txt
```

The application strips `../`, but `%2f` (encoded slash) survives.  
The file path still escapes the directory.

---

## 2. Applications That “Disallow Dots”

Some systems block filenames containing a dot (`.`), assuming this prevents `../`.

### Why this fails
Attackers can use valid alternative encodings:

```
.%2e/    (dot encoded)
..%2f    (dot-dot slash encoded)
%2e%2e/  (encoded twice)
```

Even if dots are blocked, encoded dots slip through.

---

## 3. Relying on Blacklists (Instead of Whitelists)

Blacklists often block a few known patterns:

```
../
../../
..\
```

The problem?  
There are **countless** equivalent path patterns.

Attackers might use:
- UTF-8 encoded slashes  
- Overlong encodings  
- Mixed slash/backslash strategies  
- File system quirks (Windows normalizes differently than Linux)

### Analogy
Blocking `../` is like blocking the word “password” but allowing “p@ssword”, “passw0rd”, “PASSWORD”, etc.

---

## 4. Overlooking Absolute Paths

Some applications attempt to secure file access by preventing upward directory traversal, but forget to block **absolute paths**.

For example:

```
filename=/etc/passwd
```

Even without any `../` sequences, the application reads the file because
