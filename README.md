# Web Application Pentesting Checklists

## Overview

A comprehensive and structured repository for penetration testing checklists, starting with **Path Traversal attacks** and expandable to more vulnerability categories.

This repository includes:

* A detailed Path Traversal pentesting checklist
* Folder structure for future checklists (XSS, SQLi, SSRF, etc.)
* Contribution guidelines
* License details
* Project description & roadmap

---

# 📌 Project Goals

* Provide actionable checklists for pentesters
* Offer clear testing payloads and bypass examples
* Maintain organized, easy-to-navigate documentation
* Allow community contributions

---

# 📁 Repository Structure

```
/
|-- README.md
|-- LICENSE
|-- checklists/
|   |-- path-traversal.md
|   |-- xss.md (future)
|   |-- sqli.md (future)
|   |-- ssrf.md (future)
|
|-- resources/
|   |-- wordlists/
|   |   |-- path-traversal.txt
|   |   |-- xss.txt (future)
|   |   |-- sqli.txt (future)
|   |
|   |-- tools.md
|
|-- CONTRIBUTING.md
```

---

# 🗂️ Checklists Overview

This repository contains organized checklists for different web application vulnerabilities. Each vulnerability has its own folder inside `checklists/` with a dedicated `checklist.md` file.

Checklists include:

* Basic to advanced testing steps
* Payload categories
* Validation and verification criteria
* Notes and common pitfalls

No attack-specific details are included here. Refer to the individual folders under `checklists/` for full content.

# 📁 Structure of an Attack Checklist

Each checklist will follow a consistent structure:

* Overview

* Key concepts

* Basic tests

* Advanced tests

* Encoding/obfuscation variations

* Server/framework-specific considerations

* Indicators of vulnerability

* References

* Pre-built traversal wordlists (in `/resources/wordlists/`)

* Tips for fuzzing traversal vulnerabilities

* Community tools for scanning and exploitation

---

# 🤝 Contribution Guidelines

See `CONTRIBUTING.md` for:

* How to propose new checklists
* Naming conventions
* Folder structure rules
* Testing methodology

---

# 📄 License

MIT License

Copyright (c) 2025 UnderDogProfessor

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
