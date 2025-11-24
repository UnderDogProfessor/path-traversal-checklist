# How to Prevent Path Traversal Vulnerabilities

Path traversal vulnerabilities occur when user-controlled input is used to build file system paths without proper validation. Attackers exploit these weaknesses to escape intended directories and access sensitive files. Preventing these issues requires a combination of careful design, robust validation, and secure filesystem handling.

This document summarizes the core strategies needed to prevent all path traversal attacks discussed in this repository.

---

## 1. Never Trust User-Controlled Paths

The most reliable defense is simple:

**Do not allow raw user input to directly influence file paths.**

Instead of letting users specify arbitrary filenames:

- Use fixed filenames
- Map user-friendly identifiers to real file paths
- Provide server-side routing for all file access

Minimizing user influence removes the attack surface entirely.

---

## 2. Use Canonicalization on All Paths

If you must work with user-supplied paths, normalize them using trusted library functions.  
Canonicalization resolves:

- `.` and `..` sequences  
- mixed slashes  
- symbolic links  
- encoded characters  

After canonicalizing the path:

- Verify that the final resolved path still resides inside the intended directory.
- Reject the request if the canonical path escapes the allowed root.

This prevents traversal regardless of encoding or obfuscation.

---

## 3. Reject Traversal Sequences Before Canonicalization

While canonicalization is essential, it is also important to **block clearly malicious patterns** up front:

- `../`
- `..\`
- encoded variants (`%2e%2e%2f`, `%252e%252e%252f`)
- nested traversal (`....//`)
- null-byte tricks (`%00`)

Any encoded dots or slashes in user input should be treated as suspicious.

---

## 4. Prevent Double-Decoding Vulnerabilities

Some applications decode user input multiple times across different layers.  
To prevent this:

- Ensure decoding happens **exactly once** in a controlled location.
- Reject requests containing encoded traversal elements before decoding further.
- Disable automatic decoding in deeper layers if possible.

This closes the gap attackers use to hide traversal sequences.

---

## 5. Do Not Rely on Simple String Checks

Weak validations such as:

- checking if a path starts with a safe prefix  
- removing a traversal sequence only once  
- allowing only certain extensions  
- blacklisting substrings  

These approaches can be bypassed easily.

Instead, rely on strict path resolution via canonicalization and allow-listing.

---

## 6. Use Allow-Lists Rather Than Block-Lists

When users must choose from multiple files, use a server-side mapping:

- IDs → Safe filenames  
- Tokens → Safe resources

This avoids exposing raw filesystem names and prevents attackers from injecting malicious paths.

Avoid blocklists entirely — attackers can always find new encodings or variations.

---

## 7. Enforce a Secure Working Directory

Define a dedicated directory that user-driven file operations are allowed to access, such as:

```
/var/www/public/
```

After canonicalizing the user path:

- Verify that the final resolved path begins with this directory.
- Reject any path that escapes it.

This ensures file access is limited to a known safe area.

---

## 8. Disable File-System Features That Enable Traversal

Where possible:

- Disable symbolic links in sensitive directories
- Restrict directory listings
- Remove unnecessary file permissions
- Use OS or container-level sandboxing

Reducing exposure limits what an attacker can access even if traversal is partially successful.

---

## 9. Implement Strong Logging and Monitoring

Detecting traversal attempts early helps prevent escalation.

Log events such as:

- requests containing encoded dots/slashes  
- double-decoding detections  
- repeated invalid file requests  
- canonical paths escaping expected directories  

Alerting on these patterns enables rapid response and investigation.

---

## 10. Test Continuously With Automated Scanners

Use automated security testing tools to:

- identify traversal sequences being accepted
- detect inconsistencies between validation and filesystem behavior
- catch regressions introduced by code changes

Combine this with manual testing to simulate real attacker techniques.

---

## Summary

Preventing path traversal requires validating and controlling *every* step where user input touches the filesystem. The core principles are:

- Never use raw user input as file paths  
- Normalize and validate all paths  
- Block traversal indicators and encoded variations  
- Avoid double-decoding  
- Use allow-lists and directory restrictions  
- Continuously test and monitor for risky patterns  

When applied together, these techniques eliminate the full range of traversal vulnerabilities — from basic `../` attacks to advanced encoding and filtering bypasses.
