**Languages:** [English](CONTRIBUTING) | [العربية](ar-CONTRIBUTING) | [Čeština](cs-CONTRIBUTING) | [Deutsch](de-CONTRIBUTING) | [Español](es-CONTRIBUTING) | [فارسی](fa-CONTRIBUTING) | [Français](fr-CONTRIBUTING) | [हिन्दी](hi-CONTRIBUTING) | [Bahasa Indonesia](id-CONTRIBUTING) | Italiano | [日本語](ja-CONTRIBUTING) | [한국어](ko-CONTRIBUTING) | [Nederlands](nl-CONTRIBUTING) | [Polski](pl-CONTRIBUTING) | [Português](pt-CONTRIBUTING) | [Русский](ru-CONTRIBUTING) | [Svenska](sv-CONTRIBUTING) | [ไทย](th-CONTRIBUTING) | [Türkçe](tr-CONTRIBUTING) | [Українська](uk-CONTRIBUTING) | [Tiếng Việt](vi-CONTRIBUTING) | [中文](zh-CONTRIBUTING)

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


# Contribuire a VD Dropbear

Grazie per il tuo interesse. Questo è un piccolo progetto sensibile alla sicurezza (distribuisce
root), quindi le modifiche vengono esaminate tenendo conto di questo.

## Struttura del repository

```
module/     the installable KernelSU / APatch / Magisk module (scripts, WebUI, config, installer)
patches/    the patch set applied on top of upstream Dropbear (the only changes to the SSH server)
src/        where CI unpacks upstream Dropbear to build (not committed)
scripts/    build and maintenance helpers
.github/    CI workflows and issue/PR templates
docs/       documentation (mirrored to the wiki)
```

## Build

Il binario è compilato a partire da **upstream [mkj/dropbear](https://github.com/mkj/dropbear)** più
le patch in `patches/`, committato sotto `module/bin/` e ricompilato dalla CI solo per dimostrarne la
riproducibilità. Per compilare in locale ti serve l'Android NDK:

```sh
scripts/build.sh            # fetches the tracked upstream, applies patches, builds all four ABIs
```

L'insieme di patch è volutamente minimo e verificabile: una stringa d'identità neutra/configurabile,
percorsi guidati dalla configurazione per `authorized_keys` e per il file delle password, e una patch
di home di sessione e shell di login. Mantieni le nuove patch piccole, documentate e giustificate
nella PR.

## Pull request

- Una modifica logica per PR, descrivi la motivazione e l'impatto sulla sicurezza.
- Rispetta lo stile shell esistente (POSIX `sh` / `mksh` di Android, niente bashism).
- Ogni file reca un breve header SPDX. Mantienilo.
- Aggiorna [`CHANGELOG.md`](https://github.com/VD171/VD-dropbear/blob/main/CHANGELOG.md) sotto `[Unreleased]` per ogni modifica reale e visibile all'utente.
- Inviando una PR accetti di licenziare il tuo contributo sotto la licenza [Apache-2.0](https://github.com/VD171/VD-dropbear/blob/main/LICENSE) del progetto.

## Traduzioni

Il README e la documentazione sono mantenuti in molte lingue (`README.<lang>.md`). L'inglese è la fonte
di verità, le traduzioni lo seguono. Se migliori una traduzione o aggiungi una lingua, mantieni la
struttura e gli anchor delle sezioni identici alla versione inglese.

## Segnalare bug e problemi di sicurezza

Usa i template delle issue per bug e richieste di funzionalità. Per qualsiasi cosa possa compromettere
un dispositivo, segui [`SECURITY.md`](it-SECURITY) e segnala in privato anziché aprire una issue
pubblica.

<!-- doc-footer -->

---

> _Questa documentazione è stata generata con Claude (Anthropic) ed è gestita da VD171. Correzioni e miglioramenti sono benvenuti, vedi [CONTRIBUTING.md](it-CONTRIBUTING)._
