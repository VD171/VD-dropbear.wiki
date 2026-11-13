**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | Bahasa Indonesia | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](in-SECURITY) · [العربية](in-SECURITY) · [Čeština](in-SECURITY) · [Deutsch](in-SECURITY) · [Español](in-SECURITY) · [فارسی](in-SECURITY) · [Français](in-SECURITY) · [हिन्दी](in-SECURITY) · Bahasa Indonesia · [Italiano](in-SECURITY) · [日本語](in-SECURITY) · [한국어](in-SECURITY) · [Nederlands](in-SECURITY) · [Polski](in-SECURITY) · [Português](in-SECURITY) · [Русский](in-SECURITY) · [Svenska](in-SECURITY) · [ไทย](in-SECURITY) · [Türkçe](in-SECURITY) · [Українська](in-SECURITY) · [Tiếng Việt](in-SECURITY) · [中文](in-SECURITY)

---

# Kebijakan Keamanan

## Satu hal yang perlu dipahami

VD Dropbear menjalankan server SSH, dan **setiap koneksi yang berhasil terautentikasi menerima shell
root**. Karena itu, keamanan perangkat Anda setara dengan keamanan konfigurasi dan kredensial server
ini. Mohon:

- **Utamakan kunci publik daripada kata sandi.** Login kata sandi mati secara default.
- Jika Anda harus memakai kata sandi, gunakan yang kuat. WebUI menetapkan batas minimum dan hanya menyimpan hash.
- **Jangan paparkan port ke Internet publik.** Lakukan bind ke loopback atau LAN tepercaya, atau
  jangkau lewat VPN / tunnel.
- Pahami **trade-off BFU**: mengaktifkan start-before-unlock menempatkan host key dan kredensial di
  penyimpanan device-encrypted, yang dapat dibaca sebelum perangkat dibuka kuncinya. Biarkan mati
  kecuali Anda memang perlu SSH sebelum unlock.
- Biarkan forwarding mati kecuali Anda memerlukannya (mati secara default).

## Apa yang dilakukan VD Dropbear untuk membantu

- Banner versi yang netral dan tak informatif agar pemindai jaringan tidak bisa mengenali server dan
  versi persisnya.
- Kredensial di penyimpanan credential-encrypted secara default (didekripsi hanya setelah Anda unlock).
- Tanpa telemetri, tanpa panggilan jaringan sendiri, tanpa analitik. Ia berjalan sepenuhnya di perangkat Anda.

## Versi yang didukung

Perbaikan keamanan masuk ke rilis terbaru. Binary server mengikuti Dropbear upstream; rilis keamanan
upstream dibangun ulang dan dikirim segera setelah CI mengambilnya.

## Melaporkan kerentanan

Mohon laporkan masalah keamanan secara pribadi, bukan di issue publik:

- **E-mail:** vd.priv8@pm.me
- **Telegram:** [@VD_Priv8](https://t.me/VD_Priv8)

Sertakan versi, deskripsi, dan (idealnya) langkah reproduksi. Anda akan menerima tanda terima, dan kami
akan menyelaraskan jadwal perbaikan dan pengungkapan bersama Anda. Untuk kerentanan di Dropbear itu
sendiri, mohon laporkan juga ke upstream di <https://matt.ucc.asn.au/dropbear/>.


<!-- doc-footer -->

---

> Dokumentasi ini dibuat dengan Claude (Anthropic) dan dikelola oleh VD171. Koreksi dan perbaikan dipersilakan; lihat [CONTRIBUTING.md](in-CONTRIBUTING).
