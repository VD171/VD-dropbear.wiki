**Languages:** [English](USER-GUIDE) | [العربية](ar-USER-GUIDE) | [Čeština](cs-USER-GUIDE) | Deutsch | [Español](es-USER-GUIDE) | [فارسی](fa-USER-GUIDE) | [Français](fr-USER-GUIDE) | [हिन्दी](hi-USER-GUIDE) | [Bahasa Indonesia](in-USER-GUIDE) | [Italiano](it-USER-GUIDE) | [日本語](ja-USER-GUIDE) | [한국어](ko-USER-GUIDE) | [Nederlands](nl-USER-GUIDE) | [Polski](pl-USER-GUIDE) | [Português](pt-USER-GUIDE) | [Русский](ru-USER-GUIDE) | [Svenska](sv-USER-GUIDE) | [ไทย](th-USER-GUIDE) | [Türkçe](tr-USER-GUIDE) | [Українська](uk-USER-GUIDE) | [Tiếng Việt](vi-USER-GUIDE) | [中文](zh-USER-GUIDE)

---

<!--
  ======================================================================
   VD Dropbear  ::  standalone, configurable rooted SSH daemon
   A private SSH server for KernelSU/APatch/Magisk. No invasive ADB exposure.
   User guide.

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

> **Languages:** [English](de-USER-GUIDE) · [العربية](de-USER-GUIDE) · [Čeština](de-USER-GUIDE) · Deutsch · [Español](de-USER-GUIDE) · [فارسی](de-USER-GUIDE) · [Français](de-USER-GUIDE) · [हिन्दी](de-USER-GUIDE) · [Bahasa Indonesia](de-USER-GUIDE) · [Italiano](de-USER-GUIDE) · [日本語](de-USER-GUIDE) · [한국어](de-USER-GUIDE) · [Nederlands](de-USER-GUIDE) · [Polski](de-USER-GUIDE) · [Português](de-USER-GUIDE) · [Русский](de-USER-GUIDE) · [Svenska](de-USER-GUIDE) · [ไทย](de-USER-GUIDE) · [Türkçe](de-USER-GUIDE) · [Українська](de-USER-GUIDE) · [Tiếng Việt](de-USER-GUIDE) · [中文](de-USER-GUIDE)

---

# Benutzerhandbuch

VD Dropbear gibt deinem gerooteten Gerät einen privaten SSH-Server. Dieses Handbuch führt dich von
der Installation bis zu einer funktionierenden Verbindung, einschließlich Dateiübertragung und des
Modus vor der ersten Entsperrung (BFU).

> **Eine Anmeldung ist standardmäßig eine vollständige Root-Shell.** Bevorzuge Schlüssel gegenüber
> Passwörtern, binde nur an Netzwerke, denen du vertraust, und gib den Port niemals ohne Grund ins
> offene Internet frei.

## 1. Installieren

Flashe das Modul-Zip im **KernelSU**-, **APatch**- oder **Magisk**-Manager (oder aus einer Shell mit
`ksud module install` / `apd module install`) und öffne dann die **WebUI** des Moduls.

## 2. Einen Schlüssel hinzufügen (empfohlen)

Füge in der WebUI unter **Authorized keys** deinen öffentlichen Schlüssel ein
(`ssh-ed25519 AAAA... you@host`) und drücke **Add key**. Schlüssel sind der Standard und der sicherste
Weg hinein.

So erzeugst du auf deinem Computer einen Schlüssel, falls du keinen hast:

```sh
ssh-keygen -t ed25519 -C "you@host"
cat ~/.ssh/id_ed25519.pub     # paste this into the WebUI
```

## 3. Oder ein Passwort setzen

Die Passwortanmeldung ist standardmäßig aus (eine Anmeldung ist standardmäßig root, daher werden Schlüssel
bevorzugt). Zum Aktivieren schalte in den Einstellungen **Password login** ein und setze dann unter
**Password accounts** ein Passwort für den Anmeldebenutzer. Der Hash wird in deinem Browser mit
PBKDF2 berechnet; das Passwort selbst verlässt die Seite nie.

## 4. Einen Port und das Lauschziel wählen

Setze unter **Settings** den **Port** und wähle die Bindungen. Standardmäßig lauscht VD Dropbear nur
auf **Loopback**; um es aus deinem LAN oder einem VPN zu erreichen, aktiviere die gewünschten
Schnittstellen. Vermeide **Listen on all interfaces**, es sei denn, du verstehst die damit
verbundene Exponierung.

Drücke **Save & restart** zum Anwenden und dann **Start**, falls es nicht bereits läuft.

## 5. Verbinden

```sh
ssh -p 2222 root@<device-ip>
sftp -P 2222 root@<device-ip>
scp -P 2222 file root@<device-ip>:/sdcard/
rsync -e 'ssh -p 2222' -av ./dir/ root@<device-ip>:/sdcard/dir/
```

`sftp-server`, `scp` und `rsync` sind mitgeliefert, sodass SFTP, `sshfs`, GUI-Clients und Backups
alle über dieselbe Verbindung funktionieren.

## 6. Vor der ersten Entsperrung (BFU)

Standardmäßig startet der Daemon erst, **nachdem** du das Gerät einmal entsperrt hast (AFU), weil
seine Geheimnisse auf mit Zugangsdaten verschlüsseltem Speicher liegen. Wenn du SSH **vor** der ersten
Entsperrung brauchst (zum Beispiel, um ein Gerät nach einem Neustart aus der Ferne zu entsperren),
schalte **Start before first unlock (BFU)** ein. Die Geheimnisse wandern dann auf
gerätverschlüsselten Speicher, der vor der Entsperrung lesbar ist: ein bewusster, dokumentierter
Kompromiss. Siehe [Sicherheitsmodell](#) in der README.

## 7. Den Daemon steuern

- **WebUI:** Start / Stopp / Neustart und Live-Status (läuft, PID, Port, Modus, Host-Schlüssel-Fingerprint).
- **Action-Schaltfläche des Managers:** startet den Daemon (neu).
- Er startet außerdem automatisch beim Booten (sofern du ihn nicht deaktivierst).

## Fehlerbehebung

- **Er startet nicht.** Prüfe `/data/adb/vddropbear/state/daemon.log`. Stelle sicher, dass
  **Enabled** an ist und ein Host-Schlüssel erzeugt werden konnte.
- **Schlüssel abgelehnt.** Vergewissere dich, dass die Zeile des öffentlichen Schlüssels genau so
  ist, wie dein Client sie anbietet, und dass der Benutzername, mit dem du dich anmeldest, einer ist, den das System auflöst
  (gewöhnlich `root`).
- **Keine Verbindung von einem anderen Rechner.** Wahrscheinlich bist du noch nur an Loopback
  gebunden: aktiviere die benötigte Schnittstelle und starte neu.
- **SFTP/scp schlägt fehl, aber die Shell funktioniert.** Stelle sicher, dass der mitgelieferte
  `sftp-server` für deine ABI ausgeliefert wurde; der WebUI-Status zeigt die erkannte ABI.


<!-- doc-footer -->

---

> Diese Dokumentation wurde mit Claude (Anthropic) erstellt und wird von VD171 gepflegt. Korrekturen und Verbesserungen sind willkommen; siehe [CONTRIBUTING.md](de-CONTRIBUTING).
