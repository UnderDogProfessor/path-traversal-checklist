# Bypassing Validation That Only Checks the Start of a Path

Some applications attempt to prevent path traversal by validating only the **beginning** of a user-supplied file path. For example, they may check that every file request starts with a specific base directory such as:

```
/var/www/images/
```

If the requested path begins with this prefix, the application assumes it is safe and passes it directly to the filesystem.

While this feels like a reasonable protection, it fails when the application does not validate the **rest** of the path. Attackers can exploit this behavior by injecting traversal sequences *after* the trusted prefix.

### How the Weak Validation Works

A vulnerable application might perform a check like:

- Does the input start with `/var/www/images/`?
- If yes → allow it.

This only ensures the attacker cannot change the beginning of the path.  
It **does not** stop traversal sequences placed after the base directory.

### Example of a Bypass

If the server constructs the path like this:

```
/var/www/images/ + user-input
```

An attacker could supply:

```
../../../../etc/passwd
```

This produces:

```
/var/www/images/../../../../etc/passwd
```

Even though the path **starts** with the correct folder, the traversal segments allow the attacker to escape the directory and access sensitive system files.

The application passes the check, but the filesystem resolves the final path to:

```
/etc/passwd
```

### Why This Vulnerability Happens

This issue arises when developers rely on simple string-prefix checks, such as:

- `startsWith()`
- substring comparisons
- naive concatenation followed by no further validation

File systems do not care how the path *starts* — they resolve every segment, including `../`, to reach the final absolute path.

### Additional Bypass Techniques

Attackers may also try:

- **Multiple nested traversal sequences**, e.g. `images/.....//../etc/passwd`
- **Encoded traversal sequences**, such as `%2e%2e%2f`
- **Mixed slashes** to bypass weak regex filters (`..\../`)  
- **Oversized input** to break simple prefix checks

All of these still preserve the required prefix while escaping the intended directory.

### How to Prevent This

Effective defenses include:

- Canonicalizing (normalizing) the full path after joining user input
- Rejecting the path if it resolves *outside* the allowed directory
- Denying any request containing traversal sequences (including encoded ones)
- Using strict allow-lists of known filenames rather than allowing raw path input

### Key Takeaways

- Some applications validate only the beginning of a file path.
- Attackers can place traversal sequences *after* the trusted prefix.
- The filesystem resolves the final path, not the application’s naive check.
- Proper canonicalization and allow-listing are required to prevent this issue.
