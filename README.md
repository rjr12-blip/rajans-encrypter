<div align="center">

<img src="file_00000000171091f8b45fff4cb659d1ad.png" alt="Rajan's Encrypter — military red cybersecurity hero banner" width="100%" />

# RAJAN'S ENCRYPTER

### Browser-based encryption · Source-code obfuscation · Password protection

**Protect the delivered file. Keep the processing in your browser.**

<p>
  <img src="https://img.shields.io/badge/PROCESSING-100%25%20CLIENT--SIDE-cc1717?style=for-the-badge" alt="Client-side processing" />
  <img src="https://img.shields.io/badge/CRYPTO-AES--256--GCM-8b0000?style=for-the-badge" alt="AES-256-GCM" />
  <img src="https://img.shields.io/badge/APP-SINGLE%20HTML-222222?style=for-the-badge" alt="Single HTML file" />
</p>

[Open source](https://github.com/rjr12-blip/rajans-encrypter) · [Report an issue](https://github.com/rjr12-blip/rajans-encrypter/issues)

</div>

---

## Overview

Rajan's Encrypter is a standalone, browser-based tool for creating protected HTML files. It combines authenticated encryption with optional output obfuscation/encoding layers and a password-gated unlock screen.

The application runs locally in the browser. Source input is processed with the browser's Web Crypto API; this repository does not include an application server or a remote encryption backend.

> **Important distinction:** Password mode provides confidentiality when a strong, private password is used. Auto-open mode embeds the decryption key in the generated file and is an obfuscation/convenience feature—not secure confidentiality. Neither mode can make client-side code impossible to inspect after it is unlocked and running.

## What is included

| Capability | What it does |
|---|---|
| Password-protected mode | Encrypts the supplied source and requires the user-provided password to unlock it. The password is not stored in the generated file. |
| Auto-open / obfuscation mode | Generates an auto-opening protected wrapper with its key embedded. Useful for making casual inspection less convenient, not for keeping secrets. |
| Authenticated encryption | Uses AES-256-GCM through the Web Crypto API. |
| Password-based key derivation | Uses PBKDF2-SHA-256 followed by HKDF-SHA-256. |
| Password-strength checks | Evaluates password strength and warns or blocks weak choices. |
| Optional expiry | Can set an expiry timestamp for the generated protected file. |
| Optional output transforms | Offers Base64 and hexadecimal wrapping options. These are encoding/obfuscation layers, not encryption. |
| File workflow | Paste or load source, generate the protected output, copy it, download it, or preview it. |
| Browser-side operation | No application backend is required for the encryption workflow. |

## Cryptography and security model

The implementation uses the browser's native Web Crypto API:

- **Cipher:** AES-256-GCM with a 256-bit key and a 128-bit authentication tag.
- **Password KDF:** PBKDF2 with SHA-256, followed by HKDF with SHA-256.
- **Password-mode work factor:** 1,500,000 PBKDF2 iterations, as configured in the current source.
- **Auto-open work factor:** 100,000 PBKDF2 iterations, as configured in the current source.
- **Randomness:** cryptographic randomness is used for cryptographic parameters and generated tokens.

AES-GCM authenticates encrypted data: incorrect passwords or modified ciphertext should fail to decrypt. Actual resistance to guessing depends heavily on password quality and the configured KDF cost.

### What this protects—and what it does not

- Password mode can protect the encrypted payload at rest when the password is strong and kept separate from the file.
- Auto-open mode embeds the key material needed by the wrapper. Anyone who obtains the file can recover that key; treat this mode as obfuscation, not confidentiality.
- Base64, hexadecimal encoding, XOR masking, disabled context menus, and developer-tools key guards do not provide cryptographic secrecy.
- Once a page is decrypted and rendered in a browser, a determined user can inspect runtime content, capture network/local resources, or otherwise recover what the browser must execute.
- Do not use this tool to conceal API keys, credentials, private tokens, or other secrets in client-side code. Move secrets to a properly secured server-side component instead.

## Technology stack

| Technology | Role |
|---|---|
| HTML5 | Single-file application structure and interface |
| CSS3 | Responsive layout, styling, animations, and visual states |
| Vanilla JavaScript | Input handling, encryption workflow, output generation, preview, and downloads |
| Web Crypto API | AES-GCM, PBKDF2, and HKDF cryptographic operations |
| Browser APIs | File input, Blob downloads, clipboard, and preview handling |

The current repository contains one self-contained HTML application. It does **not** contain a React or TypeScript build system. React/TypeScript projects should be compiled/bundled to browser-ready assets before being treated as a deployable HTML page; do not assume this single-file tool is a React/TSX compiler.

## Getting started

### 1. Open the application

Open [index.html](./index.html) in a modern browser. For Web Crypto support, use a secure context such as HTTPS or localhost. Some browser features may be restricted when opening a file directly with a `file://` URL.

### 2. Choose a protection mode

**Password protection**
1. Paste your HTML source into the input area or load a source file.
2. Select password-protected mode.
3. Enter a strong password and confirm it.
4. Configure optional expiry or output settings if needed.
5. Run the encryption process.
6. Download the generated HTML file.
7. Keep the password somewhere safe and separate from the generated file. If you lose it, the encrypted content cannot be recovered by this tool.

**Auto-open / obfuscation**
1. Load or paste your source.
2. Select auto-open mode.
3. Choose any optional output settings.
4. Generate and download the wrapper.

The auto-open mode is not suitable for confidential source or secrets because its key is embedded in the output.

### 3. Test before distribution

Always test the downloaded file in the browsers you intend to support. Verify the unlock flow, page behavior, expiry behavior (if enabled), and any external assets or dependencies.

## Project structure

```text
rajans-encrypter/
├── assets/                         # Reserved for project assets
├── index.html                      # Complete browser-based application
├── file_00000000171091f8b45fff4cb659d1ad.png  # Project hero banner
└── README.md                       # Documentation
```

The hero image is the banner already uploaded to this repository. The application remains a single `index.html` file; no framework or build step is required for the current version.

## Browser requirements

- A modern browser with Web Crypto API support.
- HTTPS or localhost for reliable Web Crypto availability.
- JavaScript enabled.
- Sufficient memory for the source file and generated output.

The application enforces a source-size limit in its configuration. Actual practical limits also depend on the device and browser memory—especially on mobile devices.

## Limitations

- This is a client-side protection tool, not a server-side access-control system.
- Password mode protects the encrypted payload, but cannot hide content after successful decryption and execution.
- Auto-open mode is deliberately not represented as secure encryption.
- Encoding and anti-inspection controls only add friction; they do not prevent source recovery.
- The current codebase is a single HTML/CSS/JavaScript application, not a general-purpose compiler for every frontend framework.

## Responsible use

Use this project only for code and content you own or are authorized to protect. Never rely on browser-side obfuscation to protect credentials, private keys, or server secrets.

## License

No license has been added yet. Until a license is selected, reuse and redistribution permissions are not explicitly granted. Add a license file if you want to permit others to use, modify, or distribute the project.

---

<div align="center">

**RAJAN'S ENCRYPTER**  
*Client-side processing. Authenticated encryption. Clear security boundaries.*

</div>
