<div align="center">

<img src="./file_00000000171091f8b45fff4cb659d1ad.png" alt="Rajan's Encrypter — original project banner" width="100%" />

<br />

# RAJAN'S ENCRYPTER

### Browser-based HTML protection. No application server. No installation.

Protect HTML files with password-based encryption or make casual source inspection less convenient with an obfuscation mode.

<br />

<a href="https://rjr12-blip.github.io/rajans-encrypter/"><strong>↗ OPEN THE LIVE TOOL</strong></a>
&nbsp; · &nbsp;
<a href="https://github.com/rjr12-blip/rajans-encrypter">SOURCE CODE</a>
&nbsp; · &nbsp;
<a href="https://github.com/rjr12-blip/rajans-encrypter/issues">REPORT AN ISSUE</a>

<br /><br />

<img src="https://img.shields.io/badge/APP-SINGLE%20HTML%20FILE-252525?style=for-the-badge" alt="Single HTML file" />
<img src="https://img.shields.io/badge/CRYPTO-AES--256--GCM-8B1E2D?style=for-the-badge" alt="AES-256-GCM" />
<img src="https://img.shields.io/badge/PROCESSING-IN%20YOUR%20BROWSER-343A40?style=for-the-badge" alt="Browser processing" />

</div>

---

## ◈ Overview

**Rajan's Encrypter** is a browser-based utility for protecting HTML source. It offers two modes for two different goals:

| Mode | What it does | Appropriate use |
|---|---|---|
| **Password Protection** | Encrypts the HTML content using authenticated encryption. A password is required to decrypt it. | Confidentiality of the protected content, provided the password remains secret. |
| **Auto-open / Obfuscation** | Wraps the content in an obfuscated output that opens without asking for a password. | Making casual source inspection less convenient. **Not confidentiality.** |

The application processes the HTML content in the browser. It does not require an application backend to perform the encryption workflow.

## ✦ Features

<div align="center">

| 🔐 Cryptography | ⚙️ Workflow | 📦 Output |
|:---:|:---:|:---:|
| AES-256-GCM | Paste or load HTML | Generate protected HTML |
| PBKDF2-SHA-256 | Select a protection mode | Preview the result |
| HKDF-SHA-256 | Configure available options | Download the output |
| Web Crypto API | Work locally in the browser | Optional Base64 / hex wrapping |

</div>

- **Password-based protection** — encrypts the input content; keep the password separate from the generated file.
- **Obfuscation mode** — creates an auto-opening wrapper, but does not hide its key from someone inspecting the output.
- **Optional controls** — includes available expiry and output-wrapping settings.
- **Single-file application** — interface and application logic live in `index.html`.
- **No application server** — the core processing runs client-side.

## ⟡ How to use

1. Open the [live tool](https://rjr12-blip.github.io/rajans-encrypter/) or open `index.html` in a modern browser.
2. Paste your HTML source or load an HTML file.
3. Choose **Password Protection** or **Auto-open / Obfuscation**.
4. Configure the available options.
5. Generate the output, then preview and download it.
6. Test the downloaded file in the browsers and environment where you intend to use it.

> For reliable Web Crypto API support, use the hosted HTTPS version or run the file from localhost. Some browser contexts restrict cryptographic APIs on ordinary local files.

## ◈ Security model — read before using

This tool offers two modes, but they do **not** provide the same security properties.

### Password Protection

- Uses **AES-256-GCM**, an authenticated encryption mode.
- Uses **PBKDF2-SHA-256** for password-based key derivation.
- Uses **HKDF-SHA-256** where key derivation is required by the application.
- The password must remain private. Do not store it alongside the generated encrypted file.

### Auto-open / Obfuscation

- The output must contain or otherwise expose the material needed to open itself.
- Someone who can inspect and execute the generated file can recover its content.
- Base64, hexadecimal encoding, minification, and anti-inspection tricks are not encryption.

<blockquote>
<strong>Important:</strong> Browser-side code cannot keep a secret from the person who receives and runs it. Once content is decrypted in a browser, it can be inspected, copied, or captured. Do not use this tool to protect API keys, credentials, private tokens, server secrets, or other sensitive secrets embedded in client-side code.
</blockquote>

## ⌘ Under the hood

| Layer | Technology |
|---|---|
| Interface | HTML and CSS |
| Application logic | Vanilla JavaScript |
| Encryption | Web Crypto API |
| Authenticated encryption | AES-256-GCM |
| Password key derivation | PBKDF2-SHA-256 |
| Additional key derivation | HKDF-SHA-256 |
| Deployment | GitHub Pages |

The application is intentionally kept as a single HTML file rather than split into a framework-based build.

## ▣ Project structure

```text
rajans-encrypter/
├── index.html
├── file_00000000171091f8b45fff4cb659d1ad.png
└── README.md
```

- `index.html` — the application.
- `file_00000000171091f8b45fff4cb659d1ad.png` — the original project banner.
- `README.md` — this documentation.

## ◇ Compatibility

Use a modern browser with Web Crypto API support. The hosted HTTPS version is the simplest way to launch the application.

## Feedback

Found a bug or have a practical improvement? [Open an issue](https://github.com/rjr12-blip/rajans-encrypter/issues).

---

<div align="center">

**Built by Rajan Subba**

<sub>Rajan's Encrypter · A focused, browser-first HTML protection utility.</sub>

</div>
