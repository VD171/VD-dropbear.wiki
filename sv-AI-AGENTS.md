**Languages:** [English](AI-AGENTS) | [العربية](ar-AI-AGENTS) | [Čeština](cs-AI-AGENTS) | [Deutsch](de-AI-AGENTS) | [Español](es-AI-AGENTS) | [فارسی](fa-AI-AGENTS) | [Français](fr-AI-AGENTS) | [हिन्दी](hi-AI-AGENTS) | [Bahasa Indonesia](in-AI-AGENTS) | [Italiano](it-AI-AGENTS) | [日本語](ja-AI-AGENTS) | [한국어](ko-AI-AGENTS) | [Nederlands](nl-AI-AGENTS) | [Polski](pl-AI-AGENTS) | [Português](pt-AI-AGENTS) | [Русский](ru-AI-AGENTS) | Svenska | [ไทย](th-AI-AGENTS) | [Türkçe](tr-AI-AGENTS) | [Українська](uk-AI-AGENTS) | [Tiếng Việt](vi-AI-AGENTS) | [中文](zh-AI-AGENTS)

---

<!--
  ======================================================================
   VD Dropbear  ::  standalone, configurable rooted SSH daemon
   A private SSH server for KernelSU/APatch/Magisk. No invasive ADB exposure.
   AI agents on your device.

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

> **Languages:** [English](sv-AI-AGENTS) · [العربية](sv-AI-AGENTS) · [Čeština](sv-AI-AGENTS) · [Deutsch](sv-AI-AGENTS) · [Español](sv-AI-AGENTS) · [فارسی](sv-AI-AGENTS) · [Français](sv-AI-AGENTS) · [हिन्दी](sv-AI-AGENTS) · [Bahasa Indonesia](sv-AI-AGENTS) · [Italiano](sv-AI-AGENTS) · [日本語](sv-AI-AGENTS) · [한국어](sv-AI-AGENTS) · [Nederlands](sv-AI-AGENTS) · [Polski](sv-AI-AGENTS) · [Português](sv-AI-AGENTS) · [Русский](sv-AI-AGENTS) · Svenska · [ไทย](sv-AI-AGENTS) · [Türkçe](sv-AI-AGENTS) · [Українська](sv-AI-AGENTS) · [Tiếng Việt](sv-AI-AGENTS) · [中文](sv-AI-AGENTS)

---

# AI-agenter på din enhet

En ständigt aktiv SSH-slutpunkt gör din telefon till något som en **autonom AI-agent kan styra
direkt**. Vilken agent som helst som kan köra ett skal eller en SSH-anslutning (Claude Code, aider,
ett LLM-i-loopen-skript, din egen automatisering) får en riktig root-session på enheten, över
nätverket, utan USB-kabel och utan någon av ADB:s självavslöjande felsökningsflaggor.

Den här sidan bygger vidare på idén som introduceras i README.

## Varför SSH, inte ADB, för agenter

ADB tillkännager sig självt: `adb_enabled` och `development_settings_enabled` är läsbara för alla,
anslutningen loggas, och det finns inget stödt sätt att dölja att felsökning är (eller har varit) på.
En agent som arbetar över ADB lämnar det spåret på enheten för vilken app eller anti-bedrägeri-SDK som
helst att läsa. VD Dropbear är det privata alternativet: en vanlig SSH-inloggning, med
inloggningsuppgifter du styr och en banner som inte avslöjar något.

## Vad en agent kan göra

Över en enda anslutning ser en agent ett vanligt Linux-liknande skal och kan:

- läsa och redigera filer, ändra inställningar och hantera moduler, paket och tjänster;
- sortera loggar, hämta artefakter och köra diagnostik eller forensik på begäran;
- flytta och synkronisera filer åt båda hållen över `scp` / `sftp` / `rsync`: säkerhetskopior, migreringar, provisionering;
- styra en hel flotta av root-enheter från ett ställe, var och en nåbar med sin egen nyckel.

Eftersom projektet är byggt för att vara **AI-vänligt** (en dokumenterad konfigurationsfil, ett
uttryckligt [env-kontrakt](../../patches/README.md) vid körning, förutsägbara sökvägar och status i
klartext) kan en agent lista ut hur den ska användas utan gissningar.

## Att göra det säkert

Det här är root, så behandla det som root:

- ge agenten sin **egen autentiseringsuppgift**, inte din personliga, och peka den mot ett konto med lägre behörighet (`shell`) om du vill begränsa dess räckvidd;
- begränsa bindningarna till nätverk du litar på: loopback eller ett VPN snarare än det öppna
  internet (se [Konfiguration](sv-CONFIGURATION));
- håll lösenordsautentisering avstängd; en nyckel går att återkalla och skrivs aldrig in;
- du kan återkalla en nyckel eller stoppa daemonen när som helst från WebUI;
- kom ihåg att en standardanslutning är en fullständig root-session. Ge agenten bara den räckvidd den behöver.

## En minimal uppsättning

1. Generera ett nyckelpar enbart för agenten.
2. Lägg till dess publika nyckel i WebUI (**Authorized keys**).
3. Bind endast till loopback eller ditt VPN, på en icke-standardport.
4. Rikta agentens SSH-konfiguration mot enheten och låt den arbeta.


<!-- doc-footer -->

---

> Denna dokumentation genererades med Claude (Anthropic) och underhålls av VD171. Rättelser och förbättringar välkomnas; se [CONTRIBUTING.md](sv-CONTRIBUTING).
