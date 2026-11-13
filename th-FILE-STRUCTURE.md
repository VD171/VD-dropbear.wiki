**Languages:** [English](FILE-STRUCTURE) | [العربية](ar-FILE-STRUCTURE) | [Čeština](cs-FILE-STRUCTURE) | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | [فارسی](fa-FILE-STRUCTURE) | [Français](fr-FILE-STRUCTURE) | [हिन्दी](hi-FILE-STRUCTURE) | [Bahasa Indonesia](in-FILE-STRUCTURE) | [Italiano](it-FILE-STRUCTURE) | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | [Polski](pl-FILE-STRUCTURE) | [Português](pt-FILE-STRUCTURE) | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | ไทย | [Türkçe](tr-FILE-STRUCTURE) | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | [中文](zh-FILE-STRUCTURE)

---

<!--
  ======================================================================
   VD Dropbear  ::  standalone, configurable rooted SSH daemon
   A private SSH server for KernelSU/APatch/Magisk. No invasive ADB exposure.
   File structure.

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

> **Languages:** [English](th-FILE-STRUCTURE) · [العربية](th-FILE-STRUCTURE) · [Čeština](th-FILE-STRUCTURE) · [Deutsch](th-FILE-STRUCTURE) · [Español](th-FILE-STRUCTURE) · [فارسی](th-FILE-STRUCTURE) · [Français](th-FILE-STRUCTURE) · [हिन्दी](th-FILE-STRUCTURE) · [Bahasa Indonesia](th-FILE-STRUCTURE) · [Italiano](th-FILE-STRUCTURE) · [日本語](th-FILE-STRUCTURE) · [한국어](th-FILE-STRUCTURE) · [Nederlands](th-FILE-STRUCTURE) · [Polski](th-FILE-STRUCTURE) · [Português](th-FILE-STRUCTURE) · [Русский](th-FILE-STRUCTURE) · [Svenska](th-FILE-STRUCTURE) · ไทย · [Türkçe](th-FILE-STRUCTURE) · [Українська](th-FILE-STRUCTURE) · [Tiếng Việt](th-FILE-STRUCTURE) · [中文](th-FILE-STRUCTURE)

---

# โครงสร้างไฟล์

## ในที่เก็บโค้ด

```
module/                     the installable module
  module.prop               id, name, version
  service.sh                boot entry (BFU/AFU start policy)
  action.sh                 manager Action: (re)launch the daemon
  customize.sh              install-time setup
  uninstall.sh              stop the daemon on removal
  common/
    vddropbear.sh           core library (config, secret store, daemon, argv)
    vddb-webui.sh           WebUI backend (the verbs the page drives)
    config.default          shipped default configuration (documented)
  webroot/
    index.html              the WebUI
    assets/                 logos
  bin/<abi>/                CI-built binaries (not committed)
  META-INF/                 Magisk/KSU installer stub
patches/                    auditable patches vs upstream Dropbear + localoptions.h
scripts/
  build.sh                  build the daemon for all ABIs
  build-bundles.sh          build sftp-server, scp, rsync for all ABIs
docs/                       documentation (this folder) + per-language subdirs
.github/workflows/build.yml CI: build, assemble, track upstream, release
UPSTREAM_VERSION            the pinned upstream Dropbear tag
```

## ขณะรันไทม์ (บนอุปกรณ์ ไม่ใช่ในที่เก็บโค้ด)

```
/data/adb/vddropbear/
  config                    the live configuration you (or the WebUI) edit
  state/daemon.log          the daemon log
  secret/                   secrets, ONLY when START_IN_BFU=1 (device-encrypted)

/data/misc_ce/0/vddropbear/
  secret/                   secrets by default (credential-encrypted, AFU only)
    hostkey_<type>          the host key
    authorized_keys         public keys
    passwd                  password hashes (PBKDF2)
```

การกำหนดค่าขณะรันไทม์และความลับจะถูกเก็บไว้โดยเจตนาเมื่อคุณถอนการติดตั้ง ดังนั้นการติดตั้งใหม่
จะคงการตั้งค่าและคีย์ของคุณไว้ หากต้องการล้างมัน ให้ลบไดเรกทอรีเหล่านั้นด้วยมือ


<!-- doc-footer -->

---

> เอกสารนี้สร้างขึ้นด้วย Claude (Anthropic) และดูแลโดย VD171 ยินดีรับการแก้ไขและการปรับปรุง ดู [CONTRIBUTING.md](th-CONTRIBUTING)
