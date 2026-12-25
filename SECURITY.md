**Languages:** English | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

---

<!--
  ======================================================================
   VD Dropbear  ::  standalone, configurable rooted SSH daemon
   A private SSH server for KernelSU/APatch/Magisk. No invasive ADB exposure.
   Security policy.

   Copyright (C) 2026  VD171
   SPDX-License-Identifier: Apache-2.0

   Licensed under the Apache License, Version 2.0; you may obtain a copy at
   http://www.apache.org/licenses/LICENSE-2.0

   Site           : https://vd171.ru
   Site           : https://vd.priv8.ru
   Site           : https://vd171.github.io/VD-Modules/
   Source         : https://github.com/VD171/VD-dropbear
   GitHub         : @VD171 https://github.com/VD171
   XDA-Developers : @VD171 https://xdaforums.com/m/vd171.4699873/
   XDA thread     : https://xdaforums.com/t/VD-Dropbear.4808524/
   Telegram       : @VD_Priv8 https://t.me/VD_Priv8
   Channel        : @Priv8_VD https://t.me/Priv8_VD
   Discord        : @VD.Priv8 https://discord.com/users/1296831918989639721
   E-mail         : vd.priv8@pm.me
  ======================================================================
-->


# Security Policy

## The one thing to understand

VD Dropbear starts an SSH server, and **a login defaults to a root shell**. The security of your device therefore equals the security of this server's
configuration and credentials. Please:

- **Prefer public keys over passwords.** Password login is off by default.
- If you must use a password, use a strong one, the WebUI enforces a minimum and stores only a hash.
- **Do not expose the port to the public Internet.** Bind to loopback or a trusted LAN, or reach it
  over a VPN / tunnel.
- Understand the **BFU trade-off**: enabling start-before-unlock places the host key and credentials
  on device-encrypted storage, readable before the device is unlocked. Leave it off unless you need
  pre-unlock SSH.
- Keep forwarding off unless you need it (it is off by default).

## What VD Dropbear does to help

- A neutral, uninformative version banner so network scanners cannot fingerprint the exact server and
  version.
- Credentials on credential-encrypted storage by default (decrypted only after you unlock).
- The SSH daemon makes no network calls of its own, no telemetry, no analytics. The incremental updater
  (VDLU) is **on by default**: at boot and when the WebUI opens it downloads its signed feed from GitHub
  Pages and installs what changed. Turn off both switches in the **Updates** tab to stop that.

## Supported versions

Security fixes land on the latest release. The server binary tracks upstream Dropbear, and an upstream
security release is rebuilt and committed by hand, then shipped in the next release.

## Reporting a vulnerability

Please report security issues privately, not in a public issue:

- **E-mail:** vd.priv8@pm.me
- **Telegram:** [@VD_Priv8](https://t.me/VD_Priv8)

Include the version, a description, and (ideally) a reproduction. You will get an acknowledgement, and
we will coordinate a fix and disclosure timeline with you. For vulnerabilities in Dropbear itself,
please also report upstream at <https://matt.ucc.asn.au/dropbear/>.

<!-- doc-footer -->

---

> _This documentation was generated with Claude (Anthropic) and is maintained by VD171. Corrections and improvements are welcome, see [CONTRIBUTING.md](CONTRIBUTING)._
