**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](in-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | Polski | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](pl-SECURITY) · [العربية](pl-SECURITY) · [Čeština](pl-SECURITY) · [Deutsch](pl-SECURITY) · [Español](pl-SECURITY) · [فارسی](pl-SECURITY) · [Français](pl-SECURITY) · [हिन्दी](pl-SECURITY) · [Bahasa Indonesia](pl-SECURITY) · [Italiano](pl-SECURITY) · [日本語](pl-SECURITY) · [한국어](pl-SECURITY) · [Nederlands](pl-SECURITY) · Polski · [Português](pl-SECURITY) · [Русский](pl-SECURITY) · [Svenska](pl-SECURITY) · [ไทย](pl-SECURITY) · [Türkçe](pl-SECURITY) · [Українська](pl-SECURITY) · [Tiếng Việt](pl-SECURITY) · [中文](pl-SECURITY)

---

# Polityka bezpieczeństwa

## Jedna rzecz, którą trzeba zrozumieć

VD Dropbear uruchamia serwer SSH, a **każde połączenie, które pomyślnie się uwierzytelni, otrzymuje
powłokę roota**. Bezpieczeństwo Twojego urządzenia jest więc równe bezpieczeństwu konfiguracji i
poświadczeń tego serwera. Prosimy:

- **Preferuj klucze publiczne zamiast haseł.** Logowanie hasłem jest domyślnie wyłączone.
- Jeśli musisz użyć hasła, użyj silnego. WebUI wymusza minimum i przechowuje wyłącznie hash.
- **Nie wystawiaj portu do publicznego Internetu.** Powiąż się z loopbackiem lub zaufaną siecią LAN,
  albo docieraj do niego przez VPN / tunel.
- Zrozum **kompromis BFU**: włączenie uruchamiania przed odblokowaniem umieszcza klucz hosta i
  poświadczenia w magazynie szyfrowanym na poziomie urządzenia, czytelnym, zanim urządzenie zostanie
  odblokowane. Pozostaw to wyłączone, chyba że potrzebujesz SSH przed odblokowaniem.
- Trzymaj przekierowywanie wyłączone, chyba że go potrzebujesz (domyślnie jest wyłączone).

## Co VD Dropbear robi, aby pomóc

- Neutralny, nic nie mówiący banner wersji, aby skanery sieciowe nie mogły rozpoznać dokładnego serwera
  i wersji.
- Poświadczenia domyślnie w magazynie szyfrowanym poświadczeniami (odszyfrowywane dopiero po odblokowaniu).
- Brak telemetrii, brak własnych połączeń sieciowych, brak analityki. Działa w całości na Twoim urządzeniu.

## Wspierane wersje

Poprawki bezpieczeństwa trafiają do najnowszego wydania. Plik binarny serwera śledzi oryginalnego
Dropbeara; wydania bezpieczeństwa upstreamu są przebudowywane i dostarczane, gdy tylko CI je podchwyci.

## Zgłaszanie podatności

Prosimy zgłaszać problemy bezpieczeństwa prywatnie, a nie w publicznym zgłoszeniu:

- **E-mail:** vd.priv8@pm.me
- **Telegram:** [@VD_Priv8](https://t.me/VD_Priv8)

Podaj wersję, opis oraz (najlepiej) sposób odtworzenia. Otrzymasz potwierdzenie, a my uzgodnimy z Tobą
poprawkę oraz harmonogram ujawnienia. W przypadku podatności w samym Dropbearze prosimy zgłosić je także
do upstreamu pod adresem <https://matt.ucc.asn.au/dropbear/>.


<!-- doc-footer -->

---

> Ta dokumentacja została wygenerowana za pomocą Claude (Anthropic) i jest utrzymywana przez VD171. Poprawki i ulepszenia są mile widziane; zobacz [CONTRIBUTING.md](pl-CONTRIBUTING).
