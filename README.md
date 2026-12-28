<div align="center">

<img src="./file_00000000171091f8b45fff4cb659d1ad.png" alt="Rajan's Encrypter" width="100%" />

<br />

# RAJAN'S ENCRYPTER

**HTML protection. Entirely in your browser.**

Encrypt HTML with a password or use obfuscation to discourage casual source inspection.

<br />

<a href="https://rjr12-blip.github.io/rajans-encrypter/"><img src="https://img.shields.io/badge/LAUNCH%20ENCRYPTER-OPEN%20LIVE%20TOOL-087F73?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Launch Rajan's Encrypter" /></a>

<br /><br />

<a href="https://github.com/rjr12-blip/rajans-encrypter">SOURCE CODE</a>
&nbsp; · &nbsp;
<a href="https://github.com/rjr12-blip/rajans-encrypter/issues">REPORT A BUG</a>

<br /><br />

<img src="https://img.shields.io/badge/FORMAT-SINGLE%20HTML-252525?style=flat-square" alt="Single HTML file" />
<img src="https://img.shields.io/badge/CRYPTO-AES--256--GCM-8B1E2D?style=flat-square" alt="AES-256-GCM" />
<img src="https://img.shields.io/badge/RUNS-CLIENT--SIDE-343A40?style=flat-square" alt="Client-side" />

</div>

---

## Choose a mode

| **Password Protection** | **Auto-open / Obfuscation** |
|---|---|
| Encrypts HTML using a password. | Wraps HTML in an auto-opening output. |
| Password required to decrypt. | No password prompt. |
| Provides confidentiality while the password remains secret. | Discourages casual inspection; **not encryption**. |

> **Important:** Obfuscation cannot keep secrets. The generated file exposes what it needs to open itself.

## Features

- **Encryption:** AES-256-GCM with PBKDF2-SHA-256 and HKDF-SHA-256.
- **Browser-based:** Uses the Web Crypto API; no application backend.
- **HTML workflow:** Paste or load, configure, preview, and download.
- **Output options:** Includes available expiry and Base64 / hex wrapping controls.
- **Lightweight:** Single-file HTML, CSS, and JavaScript application.

## How to use

1. **Open** the [live tool](https://rjr12-blip.github.io/rajans-encrypter/).
2. **Add** your HTML by pasting or loading a file.
3. **Choose** Password Protection or Auto-open / Obfuscation.
4. **Configure** the available options.
5. **Generate** your output, preview it, and download.

<details>
<summary><strong>How it works</strong></summary>

Your HTML is processed in the browser. Choose one of two paths:

- **Password Protection:** authenticated encryption with AES-256-GCM.
- **Obfuscation:** an auto-opening wrapper designed to deter casual inspection.

</details>

## Security notes

- Keep your encryption password separate from the output file.
- A weak or exposed password weakens protection.
- Obfuscation, Base64, and hexadecimal encoding are not encryption.
- Browser-delivered code cannot keep secrets from its recipient. Do not embed API keys, credentials, or server secrets in HTML.

## Technology

HTML · CSS · Vanilla JavaScript · Web Crypto API · GitHub Pages

<details>
<summary><strong>Project structure</strong></summary>

```text
rajans-encrypter/
├── index.html
├── file_00000000171091f8b45fff4cb659d1ad.png
└── README.md
```

</details>

---

<div align="center">

**Built by Rajan Subba**

<sub>Simple workflow. Browser-first processing. Clear security boundaries.</sub>

<br /><br />

<a href="https://rjr12-blip.github.io/rajans-encrypter/"><img src="https://img.shields.io/badge/TRY%20IT%20NOW-OPEN%20THE%20LIVE%20TOOL-087F73?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Try Rajan's Encrypter" /></a>

</div>
