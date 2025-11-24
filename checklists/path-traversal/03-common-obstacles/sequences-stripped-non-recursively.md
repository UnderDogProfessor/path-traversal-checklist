# Bypassing Non-Recursive Filtering of Traversal Sequences

Some applications try to defend against path traversal by removing traversal patterns like `../` or `..\` from user input. At first glance, this looks like an effective protection: if the dangerous sequence is removed, the attacker shouldn’t be able to climb up directories.

However, many implementations do this incorrectly. A common mistake is that the filter removes traversal sequences **only once** instead of repeatedly. This is known as *non-recursive stripping*.

This flaw allows attackers to hide traversal sequences inside larger patterns. When the application removes the obvious part, the hidden traversal sequence is exposed and becomes valid again.

### How the Weak Filtering Works

A vulnerable application might follow this logic:

1. Look for the sequence `../`  
2. Remove the first occurrence  
3. Stop the check  
4. Pass the modified input to the filesystem

This fails because attackers can nest traversal markers in clever ways.

### Example of a Bypass

Imagine the filter removes only one `../` sequence from input like this:

```
....//etc/passwd
```

What the filter sees first:

- It removes the `../` portion inside the string
- The leftover becomes:

```
../etc/passwd
```

Now the input contains a clean and valid `../` again — even though it wasn’t originally visible to the application.

When this modified path is passed to the filesystem, the traversal works as expected.

### Why This Happens

Non-recursive filters fail because:

- They perform sanitization only once
- They assume attackers will send obvious traversal sequences
- They do not consider nested or obfuscated patterns
- They trust that “removing one bad substring” is enough

Attackers simply wrap or pad the sequence until it survives the filter and becomes a usable path on the second pass.

### Common Payload Structures

Attackers may use patterns like:

- `....//`  
- `....\/`  
- `..../../`  
- Mixed slashes: `....\../`

The goal is to **bury** a traversal sequence so the weak filter exposes it after cleaning.

### Mitigation Tips

Developers should avoid string-based removal entirely. Proper defenses include:

- Canonicalizing paths using secure library functions
- Resolving symbolic links and absolute paths safely
- Rejecting paths that escape the intended directory after normalization
- Using allow-lists of specific, known-safe files instead of handling raw user input

### Key Takeaways

- Some filters remove traversal sequences only once, making them easy to bypass.
- Nested or obfuscated payloads can “survive” the cleaning process.
- After the filter runs, a valid traversal sequence is revealed and executed.
- Proper canonicalization and strict allow-listing are required to prevent this issue.

