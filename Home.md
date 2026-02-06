# Cipher Toolbox Wiki  

## Building a Comprehensive Cipher Toolbox    
**From Classical Cryptography to Modern Encryption**    
_A project by Gabriel D. Vincent_  

---  

## 📌 Overview  

**Cipher Toolbox** is a Python-based cryptography library designed for **learning, experimentation, and structured exploration** of cryptographic concepts.    
It unifies **classical ciphers** and **modern encryption algorithms** under a clean, extensible architecture with both a Python **API** and a **CLI**.  

Key goals:  
- Clarity over obscurity  
- Consistent cipher interfaces  
- Hands-on learning  
- Solid software engineering practices (tests, CI, packaging)  

---  

## 🎯 Purpose & Motivation  

Cryptography is often encountered either as abstract theory or hidden behind production libraries.    
Cipher Toolbox bridges that gap by:  

- Combining **historical** and **modern** cryptography in one project  
- Providing **readable implementations**  
- Encouraging safe experimentation  
- Demonstrating **real-world Python packaging**  
- Serving as a long-term **educational reference**  

---  

## 🧱 Project Architecture  

The project is organized by cryptographic category, making it easy to navigate and extend.  

```text  
cipher_tool/  
├── classical/  
│   ├── substitution/  
│   │   ├── caesar.py  
│   │   ├── atbash.py  
│   │   └── affine.py  
│   ├── polyalphabetic/  
│   │   ├── vigenere.py  
│   │   ├── autokey.py  
│   │   └── beaufort.py  
│   └── transposition/  
│       ├── rail_fence.py  
│       └── columnar.py  
│  
├── modern/  
│   ├── symmetric/  
│   │   ├── xor.py  
│   │   ├── aes.py  
│   │   └── chacha20.py  
│   └── asymmetric/  
│       └── rsa.py  
│  
└── core/  
    ├── base.py  
    └── registry.py  

```  

⸻  

🧩 Core Design Principles  

### Unified Cipher Interface  

All cipher implementations inherit from a shared abstract base class defined in core/base.py.  

Each cipher exposes:  
	•	encrypt()  
	•	decrypt()  

This ensures:  
	•	Predictable behavior  
	•	Interchangeable algorithms  
	•	Cleaner tests and documentation  
	•	Easier future extensions  

⸻  

🔐 Classical Cryptography  

Classical ciphers illustrate foundational ideas such as substitution, permutation, and key-based transformation.  

### Included Classical Ciphers  

### Substitution Ciphers  
	•	Caesar Cipher  
	•	Atbash Cipher  
	•	Affine Cipher  

### Polyalphabetic Ciphers  
	•	Vigenère Cipher  
	•	Autokey Cipher  
	•	Beaufort Cipher  

### Transposition Ciphers  
	•	Rail Fence Cipher  
	•	Columnar Transposition Cipher  

⚠️ These ciphers are included for educational and historical purposes and are not secure by modern standards.  

⸻  

🔒 Modern Cryptography  

Cipher Toolbox also includes implementations of widely used cryptographic primitives.  

### Symmetric Encryption  
	•	**XOR** (educational)  
	•	**AES** (via the cryptography library)  
	•	ChaCha20  

### Asymmetric Encryption  
	•	**RSA** (key generation, encryption, decryption)  

⚠️ While modern algorithms are implemented carefully, review is advised before any production use.  

⸻  

🖥️ Command-Line Interface (**CLI**)  

The project provides a **CLI** for quick testing and experimentation.  

Example  

```python  

cipher-tool encrypt caesar *HELLO* --shift 3  

```  

**CLI** Capabilities  
	•	Encrypt and decrypt messages  
	•	Select cipher and parameters  
	•	List available algorithms  
	•	Scriptable and beginner-friendly  

⸻  

🧪 Testing Strategy  
	•	Each cipher has dedicated unit tests  
	•	Encryption → decryption round-trip validation  
	•	Edge-case handling  
	•	Tests written using pytest  

Continuous Integration is enforced via GitHub Actions, ensuring stability across releases.  

⸻  

📦 Packaging & Distribution  

Cipher Toolbox is distributed as a pip-installable Python package.  

Features  
	•	pyproject.toml configuration  
	•	Semantic versioning  
	•	Dependency management  
	•	**CLI** entry points  

Installation  

```bash  

pip install cipher-toolbox  

```  

⸻  

🧑‍💻 Usage Examples  

Python **API**  

```python  
from cipher_tool.classical.substitution.caesar import CaesarCipher  

cipher = CaesarCipher(shift=3)  

encrypted = cipher.encrypt(*HELLO*)  
decrypted = cipher.decrypt(encrypted)  

```  

### Command Line  

```bash  

cipher-tool encrypt vigenere ***SECRET** **MESSAGE*** --key *KEY*  

```  

⸻  

📚 Educational Focus  

Cipher Toolbox is well suited for:  
	•	Students learning cryptography  
	•	Developers exploring cipher internals  
	•	Cybersecurity practitioners teaching fundamentals  
	•	Open-source contributors practicing clean architecture  

The project prioritizes understanding how things work, not just using them.  

⸻  

🤝 Contributing  

Contributions are welcome and encouraged.  

You can contribute by:  
	•	Adding new ciphers  
	•	Improving documentation  
	•	Writing or expanding tests  
	•	Enhancing the **CLI**  
	•	Refactoring for clarity and maintainability  

⸻  

📜 License  

This project is open-source and intended primarily for educational use.  
Refer to the repository license for full terms.  

⸻  

⭐ Final Note  

Cipher Toolbox is a guided journey through cryptography —  
from classical techniques to modern encryption —  
built with clarity, structure, and curiosity.  