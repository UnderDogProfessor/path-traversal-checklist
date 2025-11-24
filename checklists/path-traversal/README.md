# Path Traversal – Master Directory

This folder (`/checklists/path-traversal/`) contains all documentation, examples, explanations, and checklists related to **Path Traversal vulnerabilities**.  
It is organized into clear subfolders so that both beginners and experienced testers can navigate, learn, and apply the material easily — whether during a CTF, penetration test, bug bounty assessment, or internal security audit.

---

## 📁 Folder Overview

### **01-path-traversal/**
Contains the introductory documentation explaining what Path Traversal is, how it occurs, and why it matters.  
This is the foundation for understanding all subsequent files.

---

### **02-reading-arbitrary-files/**
Explains how attackers access sensitive files through directory traversal flaws.  
Contains step-by-step examples, logic breakdowns, and safe test scenarios.

---

### **03-common-obstacles/**
Covers the most frequently used filters, validations, and security controls that developers try to implement — and how they can fail.  
Each sub-file documents one specific obstacle and includes detailed explanations and bypass reasoning.

This includes topics such as:

- Absolute path bypass  
- Null-byte behaviors  
- Non-recursive stripping  
- Double decoding  
- Mixed separators  
- Start-of-path validation bypass  
- And several other real-world cases

---

### **04-preventing-path-traversal/**
This is the defensive section.  
It contains in-depth guidance meant for engineers, security teams, and organizations to correctly harden their systems and eliminate the root cause of traversal vulnerabilities.

This folder is not part of the attack checklist — it exists for remediation and educational completeness.

---

## 🧭 The Main Checklist

The file:

### **`path-traversal-checklist.md`**

is the **central actionable checklist** for testers.

This document is designed to be used directly during:

- Web application penetration tests  
- Bug bounty assessments  
- CTF challenges  
- Internal audit/manual validation  
- Configuration verification before production releases  

It provides the *full attack flow* — from simple payload attempts to advanced bypass verification — allowing testers to confirm whether any misconfiguration or path-handling flaw exists.

Organizations can also use this checklist internally to:

- Verify their systems are properly hardened  
- Test their own APIs and file-handling code  
- Validate whether remediation is effective  
- Ensure new deployments don't reintroduce traversal weaknesses  

---

## 🏁 How to Use This Directory

1. **Start with** `01-path-traversal/`  
2. **Understand common attack patterns** in `02-reading-arbitrary-files/`  
3. **Explore real-world bypass techniques** in `03-common-obstacles/`  
4. **Use the master checklist** (`path-traversal-checklist.md`) during testing  
5. **Refer to** `04-preventing-path-traversal/` for accurate remediation guidance  

---
## 📚 Quick Navigation

- [01 – What Is Path Traversal?](01-path-traversal/what-is-path-traversal.md)
- [02 – Reading Arbitrary Files](02-reading-arbitrary-files/reading-arbitrary-files.md)
- [03 – Common Obstacles](03-common-obstacles/README.md)
  - [Absolute Path Bypass](03-common-obstacles/absolute-path-bypass.md)
  - [Null Byte / Extension Validation Bypass](03-common-obstacles/extension-validation-null-byte-bypass.md)
  - [Sequences Stripped Non-Recursively](03-common-obstacles/sequences-stripped-non-recursively.md)
  - [Double-Decode Bypass](03-common-obstacles/sequences-stripped-with-double-decode.md)
  - [Start-of-Path Validation Bypass](03-common-obstacles/validation-of-start-of-path.md)
- [04 – Preventing Path Traversal](04-preventing-path-traversal/how-to-prevent-path-traversal.md)
- **[Master Checklist](path-traversal-checklist.md)** → *Mostly to be used during testing*

