**Languages:** [English](CONTRIBUTING) | [العربية](ar-CONTRIBUTING) | [Čeština](cs-CONTRIBUTING) | [Deutsch](de-CONTRIBUTING) | [Español](es-CONTRIBUTING) | [فارسی](fa-CONTRIBUTING) | [Français](fr-CONTRIBUTING) | [हिन्दी](hi-CONTRIBUTING) | [Bahasa Indonesia](id-CONTRIBUTING) | [Italiano](it-CONTRIBUTING) | [日本語](ja-CONTRIBUTING) | [한국어](ko-CONTRIBUTING) | [Nederlands](nl-CONTRIBUTING) | [Polski](pl-CONTRIBUTING) | [Português](pt-CONTRIBUTING) | [Русский](ru-CONTRIBUTING) | Svenska | [ไทย](th-CONTRIBUTING) | [Türkçe](tr-CONTRIBUTING) | [Українська](uk-CONTRIBUTING) | [Tiếng Việt](vi-CONTRIBUTING) | [中文](zh-CONTRIBUTING)

---

<!--
  ======================================================================
   VD Dropbear  ::  standalone, configurable rooted SSH daemon
   A private SSH server for KernelSU/APatch/Magisk. No invasive ADB exposure.
   Contributing guide.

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


# Bidra till VD Dropbear

Tack för ditt intresse. Det här är ett litet, säkerhetskänsligt projekt (det delar ut root), så
ändringar granskas med det i åtanke.

## Förvarets struktur

```
module/     the installable KernelSU / APatch / Magisk module (scripts, WebUI, config, installer)
patches/    the patch set applied on top of upstream Dropbear (the only changes to the SSH server)
src/        where CI unpacks upstream Dropbear to build (not committed)
scripts/    build and maintenance helpers
.github/    CI workflows and issue/PR templates
docs/       documentation (mirrored to the wiki)
```

## Bygga

Binären byggs från **upstream [mkj/dropbear](https://github.com/mkj/dropbear)** plus patcharna i
`patches/`, checkas in under `module/bin/` och byggs om av CI bara för att bevisa reproducerbarhet. För att bygga lokalt behöver du Android NDK:

```sh
scripts/build.sh            # hämtar den spårade upstream, applicerar patchar, bygger alla fyra ABI:er
```

Patchuppsättningen är avsiktligt minimal och granskningsbar: en neutral/konfigurerbar identitetssträng,
konfigurationsstyrda sökvägar för `authorized_keys` och lösenordsfilen, samt en patch för sessionens hem
och inloggningsskal. Håll gärna nya patchar små, dokumenterade och motiverade i PR:en.

## Pull-förfrågningar

- En logisk ändring per PR, beskriv motivet och säkerhetspåverkan.
- Följ den befintliga skalstilen (POSIX `sh` / Android `mksh`, inga bashismer).
- Varje fil bär en kort SPDX-header. Behåll den.
- Uppdatera [`CHANGELOG.md`](https://github.com/VD171/VD-dropbear/blob/main/CHANGELOG.md) under `[Unreleased]` för varje verklig, användarsynlig ändring.
- Genom att skicka in en PR godkänner du att licensiera ditt bidrag under projektets [Apache-2.0](https://github.com/VD171/VD-dropbear/blob/main/LICENSE)-licens.

## Översättningar

README och dokumentationen underhålls på många språk (`README.<lang>.md`). Engelska är källan till
sanningen, översättningar följer den. Om du förbättrar en översättning eller lägger till ett språk, håll
strukturen och sektionsankarna identiska med den engelska versionen.

## Rapportera buggar och säkerhetsproblem

Använd ärendemallarna för buggar och funktionsförfrågningar. För allt som kan äventyra en enhet, följ
[`SECURITY.md`](sv-SECURITY) och rapportera privat i stället för att öppna ett offentligt ärende.

<!-- doc-footer -->

---

> _Denna dokumentation genererades med Claude (Anthropic) och underhålls av VD171. Rättelser och förbättringar välkomnas, se [CONTRIBUTING.md](sv-CONTRIBUTING)._
