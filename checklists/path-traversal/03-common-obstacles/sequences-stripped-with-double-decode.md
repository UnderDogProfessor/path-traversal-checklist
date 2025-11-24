# Bypassing Traversal Filtering Using Double-Decoding

Some applications attempt to block path traversal by stripping or rejecting dangerous sequences like `../` before processing the request. While this may stop simple attacks, many systems make a critical mistake:  
they sanitize the *decoded* input, but the filesystem later receives a version of the input that has been **decoded again**.

This creates a gap between what the application thinks it is validating and what the server ultimately processes. Attackers can exploit this gap using a technique known as **double-decoding**.

### What Double-Decoding Means

User input is often URL-encoded before it reaches the server. For example:

```
..%2f
```

decodes to:

```
../
```

A vulnerable application might:

1. Receive encoded input  
2. Decode once  
3. Strip any `../` sequences  
4. Pass the modified string to a lower-level function  
5. That function decodes **again**, revealing a hidden traversal sequence

Because the application only removes traversal sequences after the **first** decode, attackers can hide traversal markers with encoding tricks.

### Simple Example

Consider the payload:

```
..%252fetc%252fpasswd
```

Here’s what happens:

- `%25` decodes to `%`
- So `%252f` becomes `%2f`
- Then `%2f` becomes `/`

If the application decodes once, it sees harmless-looking text.  
If the backend decodes **twice**, it suddenly becomes:

```
../etc/passwd
```

Now the traversal is fully intact.

### Why This Happens

Double-decoding issues appear when:

- Input is decoded at multiple layers (framework → library → OS)
- Filters run only on the first decoded version
- Developers assume decoding happens only once
- Filesystem functions automatically decode URL-encoded sequences

This mismatch between layers gives attackers a reliable foothold.

### Common Payload Structures

Attackers may use encodings like:

- `%252e%252e%252f`
- `%2e%2e%2f` mixed with partial encodings
- Double-encoded slashes such as `%252f`
- Triple-encoding to bypass over-aggressive filters

The goal is simple:  
**hide traversal sequences until they are decoded deeper in the stack.**

### Realistic Walkthrough Example

Suppose the application receives:

```
file=%252e%252e%252fconfig.yaml
```

Processing might go like this:

- Application decodes once → `%2e%2e/`
- It removes nothing because `%2e` isn’t recognized as dangerous
- Filesystem decodes again → `../config.yaml`
- Traversal succeeds

### Mitigation Strategies

To prevent double-decoding attacks:

- Normalize paths *after* fully decoding them  
- Reject input if it contains encoded dots or slashes
- Use strict allow-lists for file names
- Avoid passing user-controlled paths into filesystem APIs
- Ensure only *one canonical decoding step* is allowed

### Key Takeaways

- Some systems decode user input multiple times at different layers.
- Attackers can hide traversal sequences inside double-encoded payloads.
- Filters that run only after the first decode will miss the malicious content.
- Proper canonicalization and strict file handling rules are required to prevent this bypass.
