**Languages:** [English](AI-AGENTS) | [العربية](ar-AI-AGENTS) | [Čeština](cs-AI-AGENTS) | Deutsch | [Español](es-AI-AGENTS) | [فارسی](fa-AI-AGENTS) | [Français](fr-AI-AGENTS) | [हिन्दी](hi-AI-AGENTS) | [Bahasa Indonesia](in-AI-AGENTS) | [Italiano](it-AI-AGENTS) | [日本語](ja-AI-AGENTS) | [한국어](ko-AI-AGENTS) | [Nederlands](nl-AI-AGENTS) | [Polski](pl-AI-AGENTS) | [Português](pt-AI-AGENTS) | [Русский](ru-AI-AGENTS) | [Svenska](sv-AI-AGENTS) | [ไทย](th-AI-AGENTS) | [Türkçe](tr-AI-AGENTS) | [Українська](uk-AI-AGENTS) | [Tiếng Việt](vi-AI-AGENTS) | [中文](zh-AI-AGENTS)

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

> **Languages:** [English](de-AI-AGENTS) · [العربية](de-AI-AGENTS) · [Čeština](de-AI-AGENTS) · Deutsch · [Español](de-AI-AGENTS) · [فارسی](de-AI-AGENTS) · [Français](de-AI-AGENTS) · [हिन्दी](de-AI-AGENTS) · [Bahasa Indonesia](de-AI-AGENTS) · [Italiano](de-AI-AGENTS) · [日本語](de-AI-AGENTS) · [한국어](de-AI-AGENTS) · [Nederlands](de-AI-AGENTS) · [Polski](de-AI-AGENTS) · [Português](de-AI-AGENTS) · [Русский](de-AI-AGENTS) · [Svenska](de-AI-AGENTS) · [ไทย](de-AI-AGENTS) · [Türkçe](de-AI-AGENTS) · [Українська](de-AI-AGENTS) · [Tiếng Việt](de-AI-AGENTS) · [中文](de-AI-AGENTS)

---

# KI-Agenten auf deinem Gerät

Ein ständig laufender SSH-Endpunkt macht dein Telefon zu etwas, das ein **autonomer KI-Agent direkt
bedienen kann**. Jeder Agent, der eine Shell oder eine SSH-Verbindung steuern kann (Claude Code,
aider, ein Skript mit einem LLM in der Schleife, deine eigene Automatisierung) erhält eine echte
Root-Sitzung auf dem Gerät, über das Netzwerk, ohne USB-Kabel und ohne die sich selbst verratenden
Debug-Flags von ADB.

Diese Seite vertieft die Idee, die in der README vorgestellt wird.

## Warum SSH statt ADB für Agenten

ADB macht sich bemerkbar: `adb_enabled` und `development_settings_enabled` sind für alle lesbar, die
Verbindung wird protokolliert, und es gibt keinen unterstützten Weg, zu verbergen, dass Debugging
aktiv ist (oder war). Ein Agent, der über ADB arbeitet, hinterlässt diese Spur auf dem Gerät, die
jede App oder jedes Anti-Betrugs-SDK auslesen kann. VD Dropbear ist die private Alternative: eine
normale SSH-Anmeldung, mit Zugangsdaten, die du kontrollierst, und einem Banner, das nichts verrät.

## Was ein Agent tun kann

Über eine einzige Verbindung sieht ein Agent eine normale Linux-artige Shell und kann:

- Dateien lesen und bearbeiten, Einstellungen umschalten sowie Module, Pakete und Dienste verwalten;
- Logs sichten, Artefakte abrufen und bei Bedarf Diagnosen oder Forensik ausführen;
- Dateien in beide Richtungen über `scp` / `sftp` / `rsync` verschieben und synchronisieren: Backups, Migrationen, Provisionierung;
- eine ganze Flotte gerooteter Geräte von einem Ort aus steuern, jedes über seinen eigenen Schlüssel erreichbar.

Weil das Projekt darauf ausgelegt ist, **KI-freundlich** zu sein (eine dokumentierte
Konfigurationsdatei, ein expliziter [Env-Vertrag](../../patches/README.md) zur Laufzeit,
vorhersehbare Pfade und Status im Klartext), kann ein Agent ohne Raten herausfinden, wie er es
benutzt.

## Sicher vorgehen

Das ist Root, also behandle es wie Root:

- gib dem Agenten **eigene Zugangsdaten**, nicht deine persönlichen, und verweise ihn auf ein Konto mit geringeren Rechten (`shell`), wenn du seine Reichweite begrenzen willst;
- beschränke die Bindungen auf Netzwerke, denen du vertraust: Loopback oder ein VPN statt des
  offenen Internets (siehe [Konfiguration](de-CONFIGURATION));
- lass die Passwort-Authentifizierung aus; ein Schlüssel ist widerrufbar und wird nie eingetippt;
- du kannst einen Schlüssel jederzeit widerrufen oder den Daemon über die WebUI stoppen;
- denk daran, dass eine Standardverbindung eine vollständige Root-Sitzung ist: gib dem Agenten nur die Reichweite, die er braucht.

## Eine minimale Einrichtung

1. Erzeuge ein Schlüsselpaar nur für den Agenten.
2. Füge seinen öffentlichen Schlüssel in der WebUI hinzu (**Authorized keys**).
3. Binde nur an Loopback oder dein VPN, auf einem nicht standardmäßigen Port.
4. Richte die SSH-Konfiguration des Agenten auf das Gerät und lass ihn arbeiten.


<!-- doc-footer -->

---

> Diese Dokumentation wurde mit Claude (Anthropic) erstellt und wird von VD171 gepflegt. Korrekturen und Verbesserungen sind willkommen; siehe [CONTRIBUTING.md](de-CONTRIBUTING).
