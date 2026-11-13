**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | Čeština | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](in-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](cs-SECURITY) · [العربية](cs-SECURITY) · Čeština · [Deutsch](cs-SECURITY) · [Español](cs-SECURITY) · [فارسی](cs-SECURITY) · [Français](cs-SECURITY) · [हिन्दी](cs-SECURITY) · [Bahasa Indonesia](cs-SECURITY) · [Italiano](cs-SECURITY) · [日本語](cs-SECURITY) · [한국어](cs-SECURITY) · [Nederlands](cs-SECURITY) · [Polski](cs-SECURITY) · [Português](cs-SECURITY) · [Русский](cs-SECURITY) · [Svenska](cs-SECURITY) · [ไทย](cs-SECURITY) · [Türkçe](cs-SECURITY) · [Українська](cs-SECURITY) · [Tiếng Việt](cs-SECURITY) · [中文](cs-SECURITY)

---

# Zásady zabezpečení

## Jedna věc, kterou je třeba pochopit

VD Dropbear spouští server SSH a **každé spojení, které se úspěšně ověří, dostane root shell**.
Bezpečnost tvého zařízení se proto rovná bezpečnosti konfigurace a přihlašovacích údajů tohoto
serveru. Prosíme:

- **Upřednostňuj veřejné klíče před hesly.** Přihlášení heslem je ve výchozím stavu vypnuté.
- Pokud heslo použít musíš, zvol silné. WebUI vynucuje minimum a ukládá pouze otisk.
- **Nevystavuj port do veřejného internetu.** Naváž na loopback nebo důvěryhodnou LAN, nebo se k němu
  připojuj přes VPN / tunel.
- Pochop **kompromis BFU**: zapnutí spuštění před odemčením umístí hostitelský klíč a přihlašovací
  údaje na úložiště šifrované zařízením, čitelné dřív, než je zařízení odemčeno. Nech to vypnuté,
  pokud SSH před odemčením nepotřebuješ.
- Nech přesměrování vypnuté, dokud je nepotřebuješ (ve výchozím stavu je vypnuté).

## Čím VD Dropbear pomáhá

- Neutrální, málo vypovídající banner verze, aby síťové skenery nemohly přesně otiskovat server
  a verzi.
- Přihlašovací údaje ve výchozím nastavení na úložišti šifrovaném přihlašovacími údaji (dešifrují se
  až po odemčení).
- Žádná telemetrie, žádná vlastní síťová volání, žádná analytika. Běží výhradně na tvém zařízení.

## Podporované verze

Bezpečnostní opravy míří na nejnovější vydání. Binárka serveru sleduje upstreamový Dropbear;
upstreamová bezpečnostní vydání se znovu sestaví a dodají, jakmile je CI zachytí.

## Hlášení zranitelnosti

Bezpečnostní problémy prosím hlas soukromě, ne ve veřejném issue:

- **E-mail:** vd.priv8@pm.me
- **Telegram:** [@VD_Priv8](https://t.me/VD_Priv8)

Uveď verzi, popis a (ideálně) postup reprodukce. Dostaneš potvrzení o přijetí a domluvíme s tebou
opravu a časový plán zveřejnění. U zranitelností v samotném Dropbearu prosím nahlas také upstream na
<https://matt.ucc.asn.au/dropbear/>.


<!-- doc-footer -->

---

> Tato dokumentace byla vytvořena pomocí Claude (Anthropic) a spravuje ji VD171. Opravy a vylepšení jsou vítány; viz [CONTRIBUTING.md](cs-CONTRIBUTING).
