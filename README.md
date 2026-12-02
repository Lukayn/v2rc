<div align="center">

<img src="assets/header.svg" alt="V2RC — multi-protocol proxy client for iOS, macOS and Android" width="100%" />

<br/>

[![Platform](https://img.shields.io/badge/platform-iOS%20%7C%20macOS%20%7C%20Android-6d5dfc?style=for-the-badge)](https://v2rc.app)
[![Source](https://img.shields.io/badge/source-coming%202027-3fd4ff?style=for-the-badge)](#%EF%B8%8F-roadmap)
[![License](https://img.shields.io/badge/license-MPL--2.0-8b7bff?style=for-the-badge)](#-license)

[![Website](https://img.shields.io/badge/Website-v2rc.app-0a0f1f?style=flat-square&logo=safari&logoColor=white)](https://v2rc.app)
[![Telegram](https://img.shields.io/badge/Telegram-@v2rc__client-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/v2rc_client)

</div>

---

## ✨ What is V2RC?

V2RC is a **client-only** app. It does not sell or provide servers. You bring your own config or server, and V2RC connects you to it.

Don't have a server yet? The built-in **Server Setup Agent** can set one up for you. Enter your server's IP, log in, and V2RC installs and configures everything automatically.

## 🔄 How it works

<div align="center">
<img src="assets/flow.svg" alt="Your device → V2RC → Your server → Open internet" width="100%" />
</div>

## 🚀 Features

| | |
|---|---|
| 🔌 **Multi-protocol** | VLESS / Xray, Hysteria and DNS tunnel in one app |
| 🛠️ **Server Setup Agent** | Turn a fresh server into a working endpoint in minutes |
| 📥 **Easy import** | Add configs by link, QR code or clipboard |
| 📱 **Cross-platform** | iOS, macOS and Android |
| 🙅 **Client only** | No accounts and no servers of ours. Your traffic goes where you choose |

## 🗺️ Roadmap

We are preparing V2RC for a full open-source release.

### Phase 1 · Jan – Feb 2027
- [ ] Publish the full client source code on this repository
- [ ] Remove all advertising and tracking SDKs
- [ ] Clean git history with no secrets

### Phase 2 · Mar – Apr 2027
- [ ] DNS leak protection
- [ ] Kill switch
- [ ] Safer handling of imported configs
- [ ] Protocol updates

### Phase 3 · May – Jun 2027
- [ ] F-Droid release
- [ ] Direct downloads and mirror sites
- [ ] User guides in Russian, Chinese and Farsi

## 📦 Get the app

| Platform | Where |
|---|---|
| iOS / macOS | App Store · TestFlight |
| Android | Coming with Phase 3 (F-Droid and direct download) |

See [v2rc.app](https://v2rc.app) for download links.

> [!NOTE]
> Current App Store builds include an advertising SDK. It will be removed in the first open-source release.

## 🧩 Built on

V2RC builds on these open-source projects:

| Project | License |
|---|---|
| [Xray-core](https://github.com/XTLS/Xray-core) | MPL-2.0 |
| [Hysteria](https://github.com/apernet/hysteria) | MIT |
| [hev-socks5-tunnel](https://github.com/heiher/hev-socks5-tunnel) | MIT |

A full list of third-party licenses will be included in `THIRD_PARTY_NOTICES.md` with the first source code release.

## ❓ FAQ

<details>
<summary><b>Does V2RC provide servers?</b></summary>
<br/>
No. V2RC is a client. You use your own server or a config from a provider you trust.
</details>

<details>
<summary><b>When will the source code be available?</b></summary>
<br/>
The full source code is planned for Phase 1 (January – February 2027). Watch or star this repository to get notified.
</details>

<details>
<summary><b>Why MPL-2.0?</b></summary>
<br/>
MPL-2.0 is the same license used by Xray-core. It keeps V2RC's code open: anyone who changes a V2RC source file and distributes it must share those changes. It also works with app store distribution and with GPL projects, so V2RC can reach users on every platform.
</details>

## 🤝 Contributing

Contributions will be welcome after the first source code release. We will use the [Developer Certificate of Origin](https://developercertificate.org) (DCO): sign off your commits with `git commit -s`.

## 🔐 Security

Found a security issue? Please **do not** open a public issue.
Email **support@lukayn.com** with `Security` in the subject line.

## 📄 License

V2RC will be released under the **[Mozilla Public License 2.0](https://www.mozilla.org/en-US/MPL/2.0/)**. The license file will be added with the first source code release.

---

<div align="center">

Made by **[Lukayn LTD](https://lukayn.com)**

⭐ Star this repo to follow our progress

</div>
