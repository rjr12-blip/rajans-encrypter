<div align="center">

<img src="./file_00000000171091f8b45fff4cb659d1ad.png" alt="Rajan's Encrypter — original project banner" width="100%" />

<br />

# RAJAN'S ENCRYPTER

### HTML protection, running entirely in your browser.

A focused, browser-based utility for password-encrypting HTML files or making casual source inspection less convenient with an obfuscation mode.

<br />

<a href="https://rjr12-blip.github.io/rajans-encrypter/"><img src="https://img.shields.io/badge/OPEN%20THE%20LIVE%20TOOL-LAUNCH%20NOW%20%E2%86%97-0F766E?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Open the live tool" /></a>

<br /><br />

<a href="https://github.com/rjr12-blip/rajans-encrypter">VIEW SOURCE</a>
&nbsp; · &nbsp;
<a href="https://github.com/rjr12-blip/rajans-encrypter/issues">REPORT AN ISSUE</a>

<br /><br />

<img src="https://img.shields.io/badge/APP-SINGLE%20HTML%20FILE-252525?style=for-the-badge" alt="Single HTML file" />
<img src="https://img.shields.io/badge/CRYPTO-AES--256--GCM-8B1E2D?style=for-the-badge" alt="AES-256-GCM" />
<img src="https://img.shields.io/badge/PROCESSING-CLIENT--SIDE-343A40?style=for-the-badge" alt="Client-side processing" />

</div>

---

## ◈ At a glance

| **One file** | **Local processing** | **Two protection modes** |
|:---:|:---:|:---:|
| No framework build required | Core workflow runs in your browser | Encryption or obfuscation |
| HTML, CSS and JavaScript | No application backend required | Different security properties |

Rajan's Encrypter is designed to keep the workflow straightforward: provide HTML, choose a mode, generate the output, and test the resulting file.

## ✦ Choose the right mode

These modes solve different problems. Choose based on the protection you actually need.

| | **Password Protection** | **Auto-open / Obfuscation** |
|---|---|---|
| Main purpose | Protect the content with encryption | Make casual source inspection less convenient |
| Password prompt | Required to decrypt | No password prompt |
| Security property | Confidentiality when the password stays secret | Obfuscation only |
| Best suited for | Content that should remain unreadable without the password | Convenience and discouraging casual viewing |
| Important limitation | A weak or exposed password undermines protection | The output must expose what it needs to open itself |

<blockquote>
<strong>Quick rule:</strong> If you need confidentiality, use Password Protection. Auto-open / Obfuscation is not encryption and must not be treated as a way to keep secrets.
</blockquote>

## ⚡ Features

| **Cryptography** | **Workflow** | **Output** |
|:---|:---|:---|
| AES-256-GCM | Paste or load HTML | Generate protected HTML |
| PBKDF2-SHA-256 | Select a protection mode | Preview the result |
| HKDF-SHA-256 | Configure available options | Download the output |
| Web Crypto API | Work locally in the browser | Optional Base64 / hex wrapping |

- **Password-based protection** — encrypts the input content; keep the password separate from the generated file.
- **Obfuscation mode** — creates an auto-opening wrapper, but does not hide its key from someone inspecting the output.
- **Available controls** — includes expiry and output-wrapping settings.
- **Single-file application** — interface and application logic live in `index.html`.
- **No application server** — the core processing runs client-side.

## ⟡ How to use

<div align="center">

<a href="https://rjr12-blip.github.io/rajans-encrypter/"><img src="https://img.shields.io/badge/STEP%201-OPEN%20THE%20TOOL-334155?style=flat-square" alt="Step 1: Open the tool" /></a>
<a href="https://rjr12-blip.github.io/rajans-encrypter/"><img src="https://img.shields.io/badge/STEP%202-ADD%20YOUR%20HTML-334155?style=flat-square" alt="Step 2: Add your HTML" /></a>
<a href="https://rjr12-blip.github.io/rajans-encrypter/"><img src="https://img.shields.io/badge/STEP%203-CHOOSE%20A%20MODE-334155?style=flat-square" alt="Step 3: Choose a mode" /></a>

</div>

1. Open the **[live tool](https://rjr12-blip.github.io/rajans-encrypter/)** or open `index.html` in a modern browser.
2. Paste your HTML source or load an HTML file.
3. Choose **Password Protection** or **Auto-open / Obfuscation**.
4. Configure the available options.
5. Generate the output, then preview and download it.
6. Test the downloaded file in the browsers and environment where you intend to use it.

> **Browser note:** For reliable Web Crypto API support, use the hosted HTTPS version or run the file from localhost. Some browser contexts restrict cryptographic APIs on ordinary local files.

## ◈ How the workflow is structured

The application keeps the processing flow on the client side.

```mermaid
flowchart TD
    A["Your HTML file"] --> B["Rajan's Encrypter"]
    B --> C{"Choose a mode"}
    C -->|"Password Protection"| D["Authenticated encryption"]
    C -->|"Auto-open / Obfuscation"| E["Obfuscated wrapper"]
    D --> F["Generated HTML output"]
    E --> F
    F --> G["Preview, download and test"]
```

## 🔐 Security model — read before using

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

| **Layer** | **Technology** |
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
- `README.md` — project documentation.

## ◇ Compatibility

Use a modern browser with Web Crypto API support. The hosted HTTPS version is the simplest way to launch the application.

## Feedback

Found a bug or have a practical improvement? **[Open an issue](https://github.com/rjr12-blip/rajans-encrypter/issues).**

---

<div align="center">

**Built by Rajan Subba**

<sub>Rajan's Encrypter · Browser-first HTML protection utility.</sub>

<br />

<a href="https://rjr12-blip.github.io/rajans-encrypter/"><img src="https://img.shields.io/badge/READY%20TO%20TRY%3F-OPEN%20RAJAN'S%20ENCRYPTER-0F766E?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Open Rajan's Encrypter" /></a>

</div>
