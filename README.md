<div align="center">

# Lazygram

[Русский](README-ru.md)

**Unofficial Telegram client for Android**

Written entirely in Rust · UI in Slint · Native plugins in Rust

<br>

[![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Slint](https://img.shields.io/badge/UI-Slint-2379f4?style=for-the-badge)](https://slint.dev/)
[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://www.android.com/)
[![License](https://img.shields.io/badge/License-GPL%20v3-blue?style=for-the-badge)](LICENSE)

<br>

[Download](https://t.me/LazygramClient) · [Chat](https://t.me/LazygramChat) · [Report an issue](https://github.com/lazy-route/lazygram/issues)

</div>

---

## About

**Lazygram** is an independent, unofficial Telegram client for Android.

It is built from scratch using a modern tech stack and **is not** a fork or modification of any existing third-party clients (ExteraGram, OpexGram, CherryGram, or other *Gram clients and beyond).

The foundation is the official Telegram source code only.

### Why Lazygram

- Fully native **Rust** code — high performance and low resource usage
- Modern UI built with **Slint**
- Native plugin system written in Rust
- Extended options for customizing appearance and behavior
- A unique interface and features that aren't there just for the sake of having them — they actually serve a purpose

---

## System requirements

| Parameter | Value |
|---|---|
| Minimum OS version | Android 8.0 (API 26) |
| Recommended version | Android 12 and newer |
| Architectures | `arm64-v8a`, `armeabi-v7a` |

---

## Features

- Fast and responsive interface
- Flexible customization of chat appearance and behavior
- Rust-based plugin system
- Support for alternative app icons
- Additional features not available in the official client

---

## Installation

1. Visit the release channel: [**@LazygramClient**](https://t.me/LazygramClient)
2. Download the latest APK
3. Install the app
4. Log in to your Telegram account

All your chats and data will stay where they are.

---

## Plugins

Lazygram supports plugins written entirely in Rust.

This gives you:
- memory safety
- high performance
- something else

Plugins themselves can add new features and UI elements, or change existing ones.

Documentation and the SDK for plugin developers will be available later.

---

## Frequently asked questions

<details>
<summary><b>Which Android versions are supported?</b></summary>
<br>
Android 8.0 is the minimum supported version. Android 12 and newer are recommended, since the dev (me) tests on Android 15.
</details>

<details>
<summary><b>Is it safe?</b></summary>
<br>
Lazygram uses the official Telegram protocol — all traffic goes directly to Telegram servers, without intermediaries. The source code is open under GPL v3 and can be reviewed.
</details>

<details>
<summary><b>Is this a fork of another client?</b></summary>
<br>
No. Lazygram is written from scratch and does not contain code from other third-party clients.
</details>

<details>
<summary><b>How can I report a bug or suggest an idea?</b></summary>
<br>
Write in the <a href="https://t.me/LazygramChat">@LazygramChat</a> chat or create an issue on GitHub.
</details>

---

## License

The project is distributed under the **GNU GPLv3** license. See the [LICENSE](LICENSE) file for details.
