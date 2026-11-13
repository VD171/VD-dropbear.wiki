**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](in-SECURITY) | Italiano | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](it-SECURITY) · [العربية](it-SECURITY) · [Čeština](it-SECURITY) · [Deutsch](it-SECURITY) · [Español](it-SECURITY) · [فارسی](it-SECURITY) · [Français](it-SECURITY) · [हिन्दी](it-SECURITY) · [Bahasa Indonesia](it-SECURITY) · Italiano · [日本語](it-SECURITY) · [한국어](it-SECURITY) · [Nederlands](it-SECURITY) · [Polski](it-SECURITY) · [Português](it-SECURITY) · [Русский](it-SECURITY) · [Svenska](it-SECURITY) · [ไทย](it-SECURITY) · [Türkçe](it-SECURITY) · [Українська](it-SECURITY) · [Tiếng Việt](it-SECURITY) · [中文](it-SECURITY)

---

# Politica di Sicurezza

## L'unica cosa da capire

VD Dropbear avvia un server SSH, e **ogni connessione che si autentica con successo riceve una shell
root**. La sicurezza del tuo dispositivo equivale quindi alla sicurezza della configurazione e delle
credenziali di questo server. Per favore:

- **Preferisci le chiavi pubbliche alle password.** L'accesso con password è disattivato per impostazione predefinita.
- Se devi usare una password, usane una forte. La WebUI impone un minimo e memorizza solo un hash.
- **Non esporre la porta all'Internet pubblico.** Fai il bind su loopback o su una LAN fidata, oppure
  raggiungila tramite VPN / tunnel.
- Comprendi il **compromesso BFU**: abilitare l'avvio prima dello sblocco colloca la host key e le
  credenziali sullo storage device-encrypted, leggibili prima che il dispositivo venga sbloccato.
  Lascialo disattivato a meno che tu non abbia bisogno di SSH prima dello sblocco.
- Tieni il forwarding disattivato a meno che non ti serva (è disattivato per impostazione predefinita).

## Cosa fa VD Dropbear per aiutare

- Un banner di versione neutro e privo di informazioni, così che gli scanner di rete non possano
  riconoscere server e versione esatti.
- Credenziali sullo storage credential-encrypted per impostazione predefinita (decrittate solo dopo lo sblocco).
- Nessuna telemetria, nessuna chiamata di rete propria, nessuna analisi. Funziona interamente sul tuo dispositivo.

## Versioni supportate

Le correzioni di sicurezza arrivano nell'ultima release. Il binario del server segue Dropbear upstream;
le release di sicurezza upstream vengono ricompilate e distribuite non appena la CI le recepisce.

## Segnalare una vulnerabilità

Segnala i problemi di sicurezza in privato, non in una issue pubblica:

- **E-mail:** vd.priv8@pm.me
- **Telegram:** [@VD_Priv8](https://t.me/VD_Priv8)

Includi la versione, una descrizione e (idealmente) una riproduzione. Riceverai un riscontro e
coordineremo con te una tempistica di correzione e divulgazione. Per le vulnerabilità in Dropbear
stesso, segnala anche a monte su <https://matt.ucc.asn.au/dropbear/>.


<!-- doc-footer -->

---

> Questa documentazione è stata generata con Claude (Anthropic) ed è gestita da VD171. Correzioni e miglioramenti sono benvenuti; vedi [CONTRIBUTING.md](it-CONTRIBUTING).
