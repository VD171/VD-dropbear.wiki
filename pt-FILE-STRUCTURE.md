**Languages:** [English](FILE-STRUCTURE) | [العربية](ar-FILE-STRUCTURE) | [Čeština](cs-FILE-STRUCTURE) | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | [فارسی](fa-FILE-STRUCTURE) | [Français](fr-FILE-STRUCTURE) | [हिन्दी](hi-FILE-STRUCTURE) | [Bahasa Indonesia](in-FILE-STRUCTURE) | [Italiano](it-FILE-STRUCTURE) | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | [Polski](pl-FILE-STRUCTURE) | Português | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | [ไทย](th-FILE-STRUCTURE) | [Türkçe](tr-FILE-STRUCTURE) | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | [中文](zh-FILE-STRUCTURE)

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

> **Languages:** [English](pt-FILE-STRUCTURE) · [العربية](pt-FILE-STRUCTURE) · [Čeština](pt-FILE-STRUCTURE) · [Deutsch](pt-FILE-STRUCTURE) · [Español](pt-FILE-STRUCTURE) · [فارسی](pt-FILE-STRUCTURE) · [Français](pt-FILE-STRUCTURE) · [हिन्दी](pt-FILE-STRUCTURE) · [Bahasa Indonesia](pt-FILE-STRUCTURE) · [Italiano](pt-FILE-STRUCTURE) · [日本語](pt-FILE-STRUCTURE) · [한국어](pt-FILE-STRUCTURE) · [Nederlands](pt-FILE-STRUCTURE) · [Polski](pt-FILE-STRUCTURE) · Português · [Русский](pt-FILE-STRUCTURE) · [Svenska](pt-FILE-STRUCTURE) · [ไทย](pt-FILE-STRUCTURE) · [Türkçe](pt-FILE-STRUCTURE) · [Українська](pt-FILE-STRUCTURE) · [Tiếng Việt](pt-FILE-STRUCTURE) · [中文](pt-FILE-STRUCTURE)

---

# Estrutura de arquivos

## No repositório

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

## Em tempo de execução (no dispositivo, não no repositório)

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

A configuração de execução e os segredos são mantidos de propósito quando você desinstala, então uma
reinstalação preserva suas configurações e chaves. Para apagá-los, remova esses diretórios à mão.


<!-- doc-footer -->

---

> Esta documentação foi gerada com o Claude (Anthropic) e é mantida por VD171. Correções e melhorias são bem-vindas; veja [CONTRIBUTING.md](pt-CONTRIBUTING).
