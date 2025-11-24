# 01 – What Is Path Traversal?

Path Traversal (also known as *Directory Traversal*) is a vulnerability that allows an attacker to access files and directories outside the intended directory root.  
This happens when a web application uses **user-controlled input to build file paths**, but does not properly validate or sanitize that input.

When exploited, attackers can read sensitive files such as:

- application source code  
- configuration files  
- credentials  
- logs  
- system files like `/etc/passwd`  

In some cases, it can even lead to **remote code execution** if the attacker can write or include files.

---

## How Path Traversal Works

A web application might allow a user to request a file like this:

```
GET /download?file=report.pdf
```

If the backend code simply concatenates input:

```python
filepath = "/var/www/files/" + user_input
```

Then an attacker can send:

```
file=../../../../etc/passwd
```

Which results in:

```
/var/www/files/../../../../etc/passwd
```

After path normalization, the OS resolves this to:

```
/etc/passwd
```

This is the core of a path traversal attack.

---

## Common Traversal Sequences

Attackers typically use patterns like:

```
../
..\
../../
..%2f
..%5c
```

Even URL-encoded or double-encoded:

```
..%252f..%252fetc/passwd
```

These sequences escape the intended directory and move up the filesystem hierarchy.

---

## Why Path Traversal Happens

Path Traversal vulnerabilities usually emerge when:

1. **User input is directly concatenated with filesystem paths**
2. **The application assumes the user will only request safe files**
3. **Insufficient canonicalization** (normalization of paths)
4. **Incorrect or incomplete filtering or blacklist approaches**
5. **File system behavior differs between environments** (Windows vs Linux)

---

## Impact of a Path Traversal Vulnerability

A successful exploitation may allow:

### Read access:
- System files  
- Source code  
- API keys  
- Database credentials  
- Internal logs  

### Write or include access (more severe):
- Uploading malicious files  
- Overwriting application files  
- Remote code execution  
- Persistent compromise of the server  

---

## Example of a Vulnerable Endpoint

```php
<?php
    $file = $_GET['file'];
    $path = "documents/" . $file;
    readfile($path);
?>
```

### Attacker input:

```
?file=../../../etc/passwd
```

### Result:
Sensitive file disclosure.

---

## Secure Alternatives

- Use **whitelisting** of allowed filenames  
- Serve files by **ID**, not by direct path  
- Restrict file access to **predefined directories**  
- Validate and normalize paths  
- Use **built-in safe file APIs**  

---

