<div align="center">

<img src="file_00000000171091f8b45fff4cb659d1ad.png" alt="Rajan's Encrypter banner" width="100%" />

# Rajan's Encrypter

**A simple browser-based tool for encrypting and obfuscating HTML source.**

[GitHub Repository](https://github.com/rjr12-blip/rajans-encrypter) · [Report a bug](https://github.com/rjr12-blip/rajans-encrypter/issues)

![Single HTML app](https://img.shields.io/badge/Single%20file-HTML-252525?style=flat-square)
![Browser crypto](https://img.shields.io/badge/Crypto-Web%20Crypto%20API-9b111e?style=flat-square)
![Client-side](https://img.shields.io/badge/Processing-Client--side-333333?style=flat-square)

</div>

---

## About

Rajan's Encrypter turns HTML source into a protected HTML file using browser-based cryptography. Choose password protection for encrypted content, or auto-open mode when your goal is to make casual source inspection less convenient.

No application server or installation is required.

## Features

- **Password mode** — encrypts the content and requires the password to unlock it.
- **Auto-open mode** — creates an obfuscated wrapper for convenience, not confidential protection.
- **AES-256-GCM** — authenticated encryption through the Web Crypto API.
- **PBKDF2-SHA-256 and HKDF-SHA-256** — key derivation.
- **Optional settings** — expiry, Base64/hex output wrapping, preview, and download.
- **Single-file app** — the interface and logic are contained in `index.html`.

## Use it

1. Open [index.html](./index.html) in a modern browser.
2. Paste your HTML source or load a file.
3. Choose **Password Protection** or **Auto-open**.
4. Set your options and generate the protected file.
5. Download it and test it before sharing.

For reliable Web Crypto support, use the hosted HTTPS version or run it on localhost.

## Security note

Password mode uses AES-256-GCM and a password-derived key. Use a strong password and keep it separate from the generated file.

**Auto-open is obfuscation, not secure encryption:** its key is included in the output. Base64, hexadecimal encoding, and anti-inspection measures do not make source code impossible to recover. Once content is decrypted in a browser, it can be inspected.

Do not put API keys, passwords, private tokens, or other secrets in browser-side code.

## Built with

HTML · CSS · Vanilla JavaScript · Web Crypto API

## Project files

```
rajans-encrypter/
├── index.html
├── file_00000000171091f8b45fff4cb659d1ad.png
└── README.md
```

The banner above is the original image already uploaded to this repository. The application remains a single HTML file.

---

<div align="center">

**Made by Rajan Subba**

</div>
